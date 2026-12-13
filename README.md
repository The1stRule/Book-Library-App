# Book Library App

A React app for finding books and tracking your reading. Search books through the Google Books API, save the ones you like to your library, mark them as read and level up as you read more.

**Live demo:** [my-book-library1.netlify.app](https://my-book-library1.netlify.app)

## Features

- Sign up and sign in; several users can have accounts, each with their own library
- Protected routes: Discover and My Library open only after sign in
- Search books by title, author or topic through the Google Books API
- The last search is saved and loaded again on your next visit
- Add books to your library with the heart icon, remove them the same way
- Mark books as read with a checkbox
- Filter your library: all, read or unread
- Reading progress: each book read fills 20% of the bar, every 5 books give a new level
- Log out

## Tech stack

- React 18
- React Router
- Vite
- Google Books API
- localStorage for users and their libraries

## Getting started

```bash
git clone https://github.com/The1stRule/Book-Library-App.git
cd Book-Library-App
npm install
```

Book search needs a Google Books API key: create one in the [Google Cloud Console](https://console.cloud.google.com) with the Books API enabled. Then create a `.env.local` file in the project root:

```
VITE_GOOGLE_BOOKS_KEY=your_api_key
```

Start the app:

```bash
npm run dev
```

The app opens on `http://localhost:5173`.

## Project structure

```
src/
  App.jsx                  routes and user state
  components/
    Register.jsx           sign up
    Authorization.jsx      sign in
    ProtectedRote.jsx      redirects guests to sign in
    Discover.jsx           book search
    MyLibrary.jsx          saved books, filters, progress and level
    Nav.jsx                sidebar navigation and logout
```

## Notes

Authentication is a client-side simulation for learning purposes: accounts and passwords are stored in the browser's localStorage, so it is not secure. A real version would need a backend with hashed passwords and token-based auth.