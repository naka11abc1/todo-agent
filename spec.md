# TODO Agent 仕様書

> 作成日：2026年5月11日

## コンセプト

毎日のやるべきことと、いつまでに何が達成されているかが常に明確になるアプリ。カレンダー上でいつでも確認できる。

---

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| Frontend | React（TypeScript）+ MUI + react-big-calendar |
| Backend | FastAPI（Python） |
| AI | Claude API + LangChain |
| DB | PostgreSQL |
| インフラ | Docker + AWS |

---

## レイアウト共通仕様

```
┌─────────┬──────────────────────────┬──────────┐
│         │                          │          │
│ サイド   │       メインコンテンツ     │  AI      │
│ メニュー │                          │ サイドバー│
│         │                          │（開閉式） │
└─────────┴──────────────────────────┴──────────┘
```

- **左：サイドメニュー**（全画面共通）
  - ホーム
  - TODO管理（TODO一覧）
- **右端：AIサイドバー**（全画面共通・ボタンで開閉）

---

## 画面一覧

| 画面 | 主な要素 |
|------|---------|
| ログイン | ユーザーID・パスワード入力（サイドメニュー・AIサイドバーなし） |
| ホーム | 左：本日のTODO　右：カレンダー |
| TODO一覧 | 親TODO一覧、右上に新規作成ボタン |
| TODO詳細 | 親TODOのインライン編集、子TODO一覧・作成 |
| 子TODO編集 | タイトル・開始日・完了日・ステータス編集 |

---

## 各画面の詳細仕様

### ホーム画面
- 左エリア：本日のTODO（開始日≦今日≦完了日の子TODO一覧）
- 右エリア：カレンダー（月表示）

### TODO一覧画面
- 親TODOの一覧表示
- 右上に「新規作成」ボタン → TODO新規作成フォーム（モーダルまたは別画面）
- 親TODOの行をクリック → TODO詳細画面へ遷移

### TODO詳細画面
- **親TODOのインライン編集**
  - タイトル・説明をダブルクリックで編集モードに切り替え
  - 開始日・完了日・ステータスはフォームコンポーネントで直接変更
- **子TODO一覧**
  - 詳細画面内に子TODOを一覧表示
  - 「子TODO追加」ボタンで子TODO作成フォームを表示
  - 子TODOのタイトルリンクをクリック → 子TODO編集画面へ遷移

### 子TODO編集画面
- タイトル・開始日・完了日・ステータスを編集

---

## データモデル

```
users
  id, name(unique), hashed_password, created_at, updated_at

todos
  id, user_id, parent_id(nullable), title, description(nullable), start_date(nullable), end_date(nullable), status, created_at, updated_at
  ※ parent_id = NULL → 親TODO / parent_id = {id} → 子TODO
```

---

## ステータス

`未着手` → `作業中` → `完了`

---

## 認証

- ユーザー名（name・一意） + パスワード（bcryptハッシュで保存）
- JWTによるセッション管理
- ログイン画面以外は認証必須

---

## カレンダー仕様

- 開始日〜完了日をバー表示（Googleカレンダー形式）
- 表示切替：親TODOのみ / 子TODOのみ / 両方
- バークリック：ポップアップで詳細表示（画面遷移なし）
- 色分け：未着手=青　作業中=緑　完了=グレー
- 完了TODOは打ち消し線で残す（削除しない）

---

## AIサイドバー仕様

- 全画面共通・右端にボタンで開閉
- 複数ターン対話・会話履歴保持
- 作成指示 → 親TODO・子TODO・期限のプレビュー表示 → ユーザー確認後に保存

### LangChain構成

| 機能 | 使用コンポーネント |
|------|-----------------|
| 会話履歴管理 | `ChatMessageHistory` |
| Claude連携 | `ChatAnthropic` |
| 構造化出力 | Pydanticモデル + `with_structured_output()` |

### 構造化出力スキーマ（TODO生成時）

```python
class ChildTodo(BaseModel):
    title: str
    start_date: str  # YYYY-MM-DD
    end_date: str    # YYYY-MM-DD

class TodoCreate(BaseModel):
    title: str
    description: str
    start_date: str  # YYYY-MM-DD
    end_date: str    # YYYY-MM-DD
    child_todos: list[ChildTodo]
```

---

## 入力モード

### AIモード
AIサイドバーで複数ターン対話 → 作成指示 → プレビュー確認 → 保存

### 直接入力モード
TODO一覧の新規作成ボタン、またはTODO詳細画面から入力

---

## MVP完了条件

以下3機能が動く状態：
1. AIとの壁打ちチャット
2. TODO化・期限設定（プレビュー確認付き）
3. アプリ内カレンダー表示
