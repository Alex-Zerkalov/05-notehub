# NoteHub

Застосунок для нотаток: перегляд, пошук, створення, видалення та пагінація.

**Виконав:** Зеркалов Олексій Олегович

## Запуск

```bash
npm install
cp .env.example .env   # вписати токен
npm run dev
```

Застосунок відкриється на http://localhost:5173.

## Змінна оточення

| Змінна | Опис |
|---|---|
| `VITE_NOTEHUB_TOKEN` | персональний токен з https://notehub-public.goit.study/api/docs (маршрут `/auth`) |

Файл із токеном не потрапляє в репозиторій. На Vercel змінну треба додати в Settings → Environment Variables.

## Технології

React, TypeScript, Vite, TanStack Query, Formik, Yup, React Paginate, use-debounce, axios, CSS Modules.
