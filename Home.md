# 🧠 BuiltInPublic

### 🤝 Click [[Here|Contributors]] to Learn How to Contribute! 

---

## 📦 Tech Stack

 Category                  | Technologies                                                                                                                                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**              | [Next.js](https://nextjs.org/), [TypeScript](https://www.typescriptlang.org/), [Tailwind CSS](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [ShadCN](https://ui.shadcn.com/), [TanStack Query](https://tanstack.com/query/v5/docs/framework/react/overview)     |
| **Backend**               | [Supabase](https://supabase.com/)                                                                                                                                                                    |
| **Auth**                  | [Supabase Auth](https://supabase.com/auth)                                                                                                                                                           |
| **Database**              | [PostgreSQL](https://www.postgresql.org/) (via [Supabase](https://supabase.com/database))                                                                                                            |
| **Deployment**            | [Vercel](https://vercel.com/)                                                                                                                                                                        |
| **Linting & Formatting:** | [ESLint](https://eslint.org/), [Prettier](https://prettier.io/)                                                                                                                                      |
| **Testing**               | [Vitest](https://vitest.dev/), [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [TanStack Query](https://tanstack.com/query/v5/docs/framework/react/overview)

---

## Run checks locally
1. Make sure dependencies are installed/up to date
```
   npm i
```
2. Install husky
```
   npm run prepare
```
The following checks are performed: 

### pre-commit
1. Runs gitleaks on the commit

### pre-push
1. Runs prettier
3. Runs full gitleaks scan on every commit
4. Runs semgrep
5. Commits changes by prettier
6. Continues the push

Note - pre-push will **not** go through if **any** checks fail


## ✅ Features So Far

- 🔐 Google OAuth login using Supabase Auth
- 🚪 Logout functionality with redirect to landing page
- 🧠 Supabase client/server utility setup
- 🧭 Smart Navbar for login/logout states
- 🔄 Middleware to handle session syncing
- 🧩 Modular dashboard layout with multiple components

---

## What's Next

- Dashboard logic for each section (profile page, friends' projects, user's projects, streak counter...)
- User avatars in the navbar (from Google)
- Sign-in without Google option
- Help/FAQ section