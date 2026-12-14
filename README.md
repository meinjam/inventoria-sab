![Inventoria — Product Inventory App](./src/assets/img/banner.jpg)

<h1 align="center">Inventoria — Product Inventory App</h1>

<p align="center">
  <a href="https://inventoria-s-ab.vercel.app"><img src="https://img.shields.io/badge/Live-Demo-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
</p>

## Table of Contents

- [About](#about)
- [Prerequisites](#prerequisites)
- [Installing](#installing)
- [Third Party Dependencies](#third-party-dependencies)
- [Files And Directories Tree](#files-and-directories-tree)

## About

**Inventoria** is a fast, clean product inventory management web application built with **Next.js 15 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**.

**Live Preview:** [inventoria-s-ab.vercel.app](https://inventoria-s-ab.vercel.app)

### Features

- **Product Listing Page** – View a list of all products with server-backed pagination, debounced search, and category filters.
- **Product Details Page** – Inspect full product specifications and pricing on dedicated detail routes.
- **Server-Side Data Fetching** – Powered by Next.js App Router Server Components and Server Actions for strong performance and SEO.

### Tech Stack

- **Next.js 15** – App Router, Server Components, and Server Actions.
- **React 19** – Modern React features with Concurrent rendering.
- **Tailwind CSS v4** – Utility-first styling with Prettier class sorting.
- **TypeScript** – End-to-end static type safety.

## Prerequisites

- [Node : ^18.18.0](https://nodejs.org/en/download/)
- [npm : ^9.6.7](https://nodejs.org/en/download/)
- [Yarn : ^1.22.19](https://classic.yarnpkg.com/en/docs/install)
- [Git](https://git-scm.com/downloads)

## Installing

- Open terminal or command prompt

- Clone the project

  ```bash
  git clone https://github.com/meinjam/inventoria-sab.git
  cd inventoria-sab
  ```

- Install required libraries for project

  ```bash
  npm install
  # or
  yarn
  ```

- Create a `.env` file in the root of the project and add the following:

  ```bash
  BASE_URL="https://api.escuelajs.co/api/v1"
  ```

- Run the development server:

  ```bash
  npm run dev
  # or
  yarn dev
  ```

_Open [http://localhost:3000](http://localhost:3000) to view it in your browser._

- Build for production:

  ```bash
  npm run build
  # or
  yarn build
  ```

## Third Party Dependencies

- **_clsx >= 2.1.1:_**
  _A utility for conditionally joining classNames together. A lightweight alternative to the `classnames` package._

- **_dayjs >= 1.11.13:_**
  _A lightweight JavaScript date library for parsing, validating, manipulating, and formatting dates._

- **_rc-pagination >= 5.1.0:_**
  _React pagination component inspired by Ant Design._

- **_react-hot-toast >= 2.5.2:_**
  _A lightweight, customizable toast notification library for React._

- **_react-icons >= 5.5.0:_**
  _Popular icon sets (like FontAwesome, Feather, etc.) wrapped as React components._

- **_tailwind-merge >= 3.2.0:_**
  _Utility to intelligently merge Tailwind CSS classes in JS without style conflicts._

- **_use-debounce >= 10.0.4:_**
  _A React hook for debouncing input values or function calls._

### Dev Dependencies

- **_husky >= 9.1.7:_**
  _Git hooks manager for pre-commit/pre-push checks._

- **_prettier >= 3.5.3:_**
  _An opinionated code formatter that enforces consistent style._

- **_prettier-plugin-tailwindcss >= 0.6.11:_**
  _Prettier plugin for automatically sorting Tailwind CSS class names._

- **_@tailwindcss/postcss >= 4:_**
  _PostCSS plugin wrapper provided by Tailwind CSS._

- **_tailwindcss >= 4:_**
  _A utility-first CSS framework for building modern UIs._

- **_typescript >= 5:_**
  _A strongly typed programming language that builds on JavaScript._

- **_@types/react, @types/node, @types/react-dom:_**
  _TypeScript definitions for React, Node.js, and ReactDOM._

## Files And Directories Tree

- **_.husky:_** Git hooks configuration
- **_public:_** Public static assets
- **_src:_** Application source code
  - **_actions:_** Server-side actions (`GET`/`POST` requests)
  - **_app:_** Layouts, pages, and route-level logic (App Router)
  - **_assets:_** Styles (`css/`) and images (`img/`)
  - **_components:_** Reusable UI components
  - **_lib:_** Shared libraries and utility functions
  - **_types:_** TypeScript definitions
  - **_utils:_** Helper functions and constants
- **_next.config.ts / tsconfig.json / postcss.config.mjs:_** Core project configuration
