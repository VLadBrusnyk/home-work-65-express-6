<div align="center">

# 🚀 Express + PUG + EJS + Cookies + Passport Sessions

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Passport](https://img.shields.io/badge/Passport-Local-34E27A?style=flat-square&logo=passport&logoColor=white)](http://www.passportjs.org/)

**Сервер на Node.js + Express** зі змішаними шаблонізаторами (PUG/EJS), статичними файлами, підтримкою cookies для теми та авторизацією через **Passport (Local)** з **сесіями** (express-session).

</div>

---

## 📋 Зміст

- [🛠 Встановлення та запуск](#-встановлення-та-запуск)
- [⚙️ Конфігурація](#️-конфігурація)
- [🌐 HTML-сторінки (SSR)](#-html-сторінки-ssr)
- [📡 JSON API](#-json-api)
- [🍪 Cookies: збереження теми](#-cookies-збереження-теми)
- [🔐 Авторизація через Passport + Session](#-авторизація-через-passport--session)
- [📁 Статичні файли](#-статичні-файли)
- [📝 Логування та помилки](#-логування-та-помилки)
- [🗂 Структура проєкту](#-структура-проєкту)

---

## 🛠 Встановлення та запуск

```bash
# Встановлення залежностей
npm install

# Запуск сервера
npm start

# Або з автоперезавантаженням (nodemon)
npm run start-local
```

> 💡 **Tip:** Для інтеграції з MongoDB Atlas створіть файл `.env` (або використайте приклад `.env.example`).

---

## ⚙️ Конфігурація

### Основні змінні середовища

| Змінна               | Опис                             | За замовчуванням    |
| -------------------- | -------------------------------- | ------------------- |
| `PORT`               | Порт сервера                     | `3000`              |
| `SESSION_SECRET`     | Секрет для сесій express-session | dev-значення        |
| `SESSION_MAX_AGE_MS` | Тривалість сесійної cookie       | 7 днів              |
| `COOKIE_SAMESITE`    | Політика SameSite для cookies    | `lax`               |
| `COOKIE_SECURE`      | Cookies лише по HTTPS            | `true` у production |

### 🍃 MongoDB Atlas

Проєкт підтримує читання статей з MongoDB Atlas через **Mongoose**.

| Змінна        | Опис                                          |
| ------------- | --------------------------------------------- |
| `MONGODB_URI` | Рядок підключення Atlas (`mongodb+srv://...`) |
| `MONGODB_DB`  | Назва бази (опційно)                          |

<details>
<summary>📖 <b>Підготовка Atlas (розгорнути)</b></summary>

1. Створіть кластер у [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Створіть DB User (username/password)
3. У **Network Access** дозвольте вашу IP адресу (або `0.0.0.0/0` для навчальних цілей)
4. Візьміть connection string (MongoDB Driver) і вставте в `MONGODB_URI`

**Мінімальна структура даних:**

| Параметр       | Значення                                             |
| -------------- | ---------------------------------------------------- |
| Collection     | `articles`                                           |
| Поля документу | `title` (string), `author` (string), `body` (string) |

</details>

### 📧 Email (SMTP)

| Змінна         | Опис                                      |
| -------------- | ----------------------------------------- |
| `APP_BASE_URL` | Базовий URL для генерації лінків у листах |
| `SMTP_HOST`    | SMTP хост                                 |
| `SMTP_PORT`    | SMTP порт                                 |
| `SMTP_SECURE`  | Захищене з'єднання                        |
| `SMTP_USER`    | SMTP користувач                           |
| `SMTP_PASS`    | SMTP пароль                               |
| `MAIL_FROM`    | Email відправника                         |

---

## 🌐 HTML-сторінки (SSR)

| Метод | Маршрут                | Опис                       | Шаблонізатор |
| ----- | ---------------------- | -------------------------- | ------------ |
| `GET` | `/`                    | Лічильник переглядів сесії | —            |
| `GET` | `/users`               | Список користувачів        | PUG          |
| `GET` | `/users/:userId`       | Деталі користувача         | PUG          |
| `GET` | `/articles`            | Список статей              | EJS          |
| `GET` | `/articles/:articleId` | Деталі статті              | EJS          |

### 🗄 SSR зі статтями з MongoDB

| Метод | Маршрут                   | Опис                                         |
| ----- | ------------------------- | -------------------------------------------- |
| `GET` | `/db/articles`            | Читає статті з MongoDB (колекція `articles`) |
| `GET` | `/db/articles/:articleId` | Читає одну статтю з MongoDB по `_id`         |

> 🔒 **Захищено:** Обидва маршрути вимагають авторизації (як і `/articles`)

📎 Усі сторінки використовують стилі `public/styles.css` та фавікон `public/favicon.ico`

---

## 📡 JSON API

> 🔐 **Всі API маршрути вимагають активну сесію** (cookie `connect.sid` після логіну)

### 👥 Users API

**Базовий шлях:** `/api/users`

| Метод    | Маршрут              | Опис                 | Body                  |
| -------- | -------------------- | -------------------- | --------------------- |
| `GET`    | `/api/users`         | Список користувачів  | —                     |
| `GET`    | `/api/users/:userId` | Деталі користувача   | —                     |
| `POST`   | `/api/users`         | Створити користувача | `username`_, `email`_ |
| `PUT`    | `/api/users/:userId` | Замінити користувача | повний об'єкт         |
| `PATCH`  | `/api/users/:userId` | Частково оновити     | часткові дані         |
| `DELETE` | `/api/users/:userId` | Видалити користувача | —                     |

### 📰 Articles API

**Базовий шлях:** `/api/articles`

| Метод    | Маршрут                    | Опис               |
| -------- | -------------------------- | ------------------ |
| `GET`    | `/api/articles`            | Список статей      |
| `GET`    | `/api/articles/:articleId` | Деталі статті      |
| `POST`   | `/api/articles`            | Створити статтю    |
| `PUT`    | `/api/articles/:articleId` | Замінити статтю    |
| `PATCH`  | `/api/articles/:articleId` | Часткове оновлення |
| `DELETE` | `/api/articles/:articleId` | Видалити статтю    |

---

## 🍪 Cookies: збереження теми

Cookie-parser підключений глобально. Маршрути для налаштувань теми:

| Метод  | Маршрут              | Опис                                                      |
| ------ | -------------------- | --------------------------------------------------------- |
| `GET`  | `/preferences/theme` | Повертає поточну тему з cookie (за замовчуванням `light`) |
| `POST` | `/preferences/theme` | Зберігає тему у cookie на **30 днів**                     |

---

## 🔐 Авторизація через Passport + Session

Стан авторизації зберігається у сесії (cookie `connect.sid` з `httpOnly` + `secure` у production).

> 🛡 **Middleware:** `ensureAuthenticated` — повертає `401` якщо користувач не залогінений

### 🔑 Базові маршрути (LocalStrategy)

| Метод  | Маршрут              | Body                             | Опис                   |
| ------ | -------------------- | -------------------------------- | ---------------------- |
| `POST` | `/api/auth/register` | `email`, `password`, `username`? | Реєстрація + автологін |
| `POST` | `/api/auth/login`    | `email`, `password`              | Логін у сесію          |
| `GET`  | `/api/auth/me`       | —                                | Поточний користувач    |
| `POST` | `/api/auth/logout`   | —                                | Вихід + знищення сесії |

### 🛡 Захищені маршрути

- `GET /protected` — доступний лише залогіненим користувачам
- `/users`, `/articles`, `/api/users`, `/api/articles` — захищені через `ensureAuthenticated`

### 🔄 Відновлення пароля

| Метод  | Маршрут                     | Body                | Опис                    |
| ------ | --------------------------- | ------------------- | ----------------------- |
| `POST` | `/api/auth/forgot-password` | `email`             | Надсилає лист із лінком |
| `POST` | `/api/auth/reset-password`  | `token`, `password` | Встановлює новий пароль |

> 💡 У dev режимі (без SMTP) лінк відновлення друкується в консоль

---

## 📁 Статичні файли

- 📂 Вся статика віддається з `public/` через `express.static`
- 🖼 `public/favicon.ico` підключений на `/favicon.ico` у всі шаблони

---

## 📝 Логування та помилки

| Компонент  | Development  | Production        |
| ---------- | ------------ | ----------------- |
| **Morgan** | формат `dev` | формат `combined` |

### Обробка помилок

| Тип запиту | Формат відповіді         |
| ---------- | ------------------------ |
| `/api/*`   | JSON: `{ error: "..." }` |
| HTML       | Текст помилки            |

---

## 🗂 Структура проєкту

```
📦 project/
├── 📄 server.js              # Точка входу Express
├── 📄 package.json
│
├── 📁 public/                # Статичні файли
│   ├── 🖼 favicon.ico
│   └── 🎨 styles.css
│
├── 📁 views/                 # Шаблони
│   ├── 📁 articles/
│   │   ├── 📄 list.ejs       # Список статей (EJS)
│   │   └── 📄 detail.ejs     # Деталі статті (EJS)
│   └── 📁 users/
│       ├── 📄 list.pug       # Список користувачів (PUG)
│       └── 📄 detail.pug     # Деталі користувача (PUG)
│
└── 📁 src/
    ├── 📁 routes/            # Маршрути
    │   ├── homeRoutes.js
    │   ├── userRoutes.js
    │   ├── articleRoutes.js
    │   ├── apiUserRoutes.js
    │   ├── apiArticleRoutes.js
    │   ├── preferencesRoutes.js
    │   └── authRoutes.js
    │
    ├── 📁 controllers/       # Бізнес-логіка
    │   ├── homeController.js
    │   ├── usersController.js
    │   ├── articlesController.js
    │   ├── apiUsersController.js
    │   ├── apiArticlesController.js
    │   └── preferencesController.js
    │
    ├── 📁 middlewares/       # Middleware
    │   ├── ensureAuthenticated.js
    │   ├── validateUserData.js
    │   └── errorHandler.js
    │
    ├── 📁 passport/          # Passport конфігурація
    │   └── index.js          # LocalStrategy (email + password)
    │
    ├── 📁 db/                # База даних
    │   └── mongoose.js       # Підключення MongoDB Atlas
    │
    ├── 📁 models/            # Mongoose моделі
    │   └── Article.js
    │
    ├── 📁 services/          # Сервіси
    │   └── mailer.js         # Nodemailer transport
    │
    └── 📁 data/              # In-memory сховища
        ├── usersStore.js     # Користувачі + хешування
        └── articlesStore.js  # Статті
```

---
