# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.


Overview

The Blog Web App is a fully functional blogging platform built with React for the frontend and Appwrite for backend services. Users can create, read, update, and delete blogs, with authentication, database storage, file uploads, and serverless functions handled by Appwrite.

This project demonstrates modern web development concepts and full-stack integration in a React ecosystem.

Features

User Authentication

Sign-up and login using email & password.

Session management with Appwrite’s authentication.

CRUD Operations for Blogs

Create, edit, delete, and view blog posts.

Real-time updates using Appwrite database subscriptions.

File Uploads

Upload and attach images to blogs using Appwrite Storage.

Routing

Multi-page app using React Router DOM.

Protected routes for authenticated users.

Responsive Design

Mobile-first UI using Tailwind CSS.

Search & Filtering

Search blogs by title or content.

Filter blogs by author or category.

Notifications

Feedback messages for success or errors (toasts).

Concepts Learned
1. React Fundamentals

Component-based architecture.

Functional components with hooks (useState, useEffect, useContext).

Forms and controlled components.

2. State Management

Local state with useState.

Global state with Redux Toolkit (optional).

Context API (optional) for theme or auth state.

3. React Router

Client-side routing with <BrowserRouter>.

<Route> and <Routes> for page navigation.

Nested routes and route parameters.

Protected routes for authenticated access.

4. Appwrite Backend

Authentication: createAccount, createSession, getCurrentUser.

Database: Collections for blogs, users; CRUD operations.

Storage: File uploads for images.

Functions: Serverless functions for additional backend logic.

Realtime Subscriptions: Automatically update UI on database changes.

5. Full Stack Integration

Fetching data from Appwrite using its JS SDK.

Error handling and loading states.

Synchronizing frontend and backend data in real-time.

6. UI/UX

Tailwind CSS for styling.

Responsive layouts for mobile, tablet, and desktop.

Forms, buttons, cards, and modals.
