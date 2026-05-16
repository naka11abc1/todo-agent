# ディレクトリ構成

> 参考：fast-api-react-auth をベースに拡張

```
todo-agent/
├── .env
├── .gitignore
├── docker-compose.yml
├── docker-compose.prod.yml
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── main.py
│   │
│   ├── alembic/
│   │   ├── env.py
│   │   └── versions/
│   │
│   └── app/
│       ├── database.py
│       ├── deps.py
│       │
│       ├── models/
│       │   ├── user.py
│       │   └── todo.py
│       │
│       ├── routers/
│       │   ├── auth.py
│       │   ├── users.py
│       │   ├── todos.py
│       │   └── ai.py
│       │
│       ├── services/
│       │   ├── auth.py
│       │   ├── user.py
│       │   ├── todo.py
│       │   └── ai.py
│       │
│       └── schemas/
│           ├── auth.py
│           ├── user.py
│           └── todo.py
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   │
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       │
│       ├── lib/
│       │   └── axios.ts
│       │
│       ├── hooks/
│       │   └── useAuth.ts
│       │
│       ├── components/
│       │   ├── PrivateRoute.tsx
│       │   ├── Layout.tsx          # サイドメニュー + AIサイドバーの共通レイアウト
│       │   ├── SideMenu.tsx        # ホーム / TODO管理
│       │   └── AiSidebar.tsx       # 全画面共通AIサイドバー
│       │
│       ├── features/
│       │   ├── auth/
│       │   │   ├── api.ts
│       │   │   ├── types.ts
│       │   │   └── LoginForm.tsx
│       │   │
│       │   ├── todos/
│       │   │   ├── api.ts
│       │   │   ├── types.ts
│       │   │   ├── TodoList.tsx
│       │   │   ├── TodoDetail.tsx
│       │   │   ├── TodoForm.tsx        # 新規作成・編集フォーム
│       │   │   ├── ChildTodoForm.tsx
│       │   │   └── TodoCalendar.tsx    # react-big-calendar ラッパー
│       │   │
│       │   └── ai/
│       │       ├── api.ts
│       │       ├── types.ts
│       │       └── AiChat.tsx          # チャットUI
│       │
│       └── pages/
│           ├── LoginPage.tsx
│           ├── HomePage.tsx
│           ├── TodoListPage.tsx
│           ├── TodoDetailPage.tsx
│           └── ChildTodoEditPage.tsx
│
└── nginx/
    └── nginx.conf
```

---

## 環境変数（.env）

```
# DB
DATABASE_URL=postgresql://postgres:password@db:5432/tododb
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=tododb

# Auth
SECRET_KEY=your-secret-key

# CORS
CORS_ORIGINS=http://localhost:5173

# AI
ANTHROPIC_API_KEY=your-anthropic-api-key
```

---

## APIエンドポイント設計

### 認証
| メソッド | パス | 説明 | 認証 |
|---------|------|------|------|
| POST | `/auth/login` | ログイン・JWT発行 | 不要 |
| GET | `/auth/user` | 認証ユーザー取得 | 必須 |
| POST | `/auth/logout` | ログアウト | 不要 |
| POST | `/users` | ユーザー登録 | 不要 |

### TODO
| メソッド | パス | 説明 | 認証 |
|---------|------|------|------|
| GET | `/todos` | 親TODO一覧取得 | 必須 |
| POST | `/todos` | 親TODO作成 | 必須 |
| GET | `/todos/{id}` | TODO詳細取得（子TODO含む） | 必須 |
| PATCH | `/todos/{id}` | TODO更新 | 必須 |
| DELETE | `/todos/{id}` | TODO削除 | 必須 |
| GET | `/calendar` | カレンダー表示用（全TODO+子TODO） | 必須 |
| POST | `/todos/{id}/children` | 子TODO作成 | 必須 |
| PATCH | `/todos/children/{id}` | 子TODO更新 | 必須 |
| DELETE | `/todos/children/{id}` | 子TODO削除 | 必須 |

### AI
| メソッド | パス | 説明 | 認証 |
|---------|------|------|------|
| POST | `/ai/chat` | AIとの対話（会話履歴をbodyで送受信） | 必須 |
| POST | `/ai/create-todos` | AIが生成したTODOをDBに保存 | 必須 |
