# Blog CMS

A Next.js blog that loads posts, categories, authors and comments from GraphCMS (now Hygraph) over GraphQL.

## Features

- Home page with a post list and a carousel of featured posts
- Post pages with formatted content, author details, and related posts
- Category pages
- Sidebar with recent or related posts and the category list
- Comment form, which sends comments to GraphCMS through a Next.js API route
- Option to remember the commenter's name and email in the browser

## Built with

- Next.js and React
- graphql-request
- Tailwind CSS and Sass
- react-multi-carousel, Moment.js and html-react-parser

The project started from the Next.js `with-tailwindcss` example.

## Project structure

```
pages/        home, post and category pages, and the comments API route
components/   post cards, post detail, comments, header and layout
sections/     featured posts carousel
services/     GraphQL queries
styles/       global styles
```

## Getting started

Requires Node.js and a GraphCMS project with post, author, category and comment models that match the queries in `services/index.js`.

```bash
npm install
npm run dev
```

The development server runs at http://localhost:3000. `npm run build` followed by `npm start` runs a production build.

## Environment variables

Set these in a `.env` file in the project root. `.env.example` lists the names.

| Name | Purpose |
| --- | --- |
| `NEXT_PUBLIC_GRAPHCMS_ENDPOINT` | GraphCMS content API URL, visible in the browser |
| `GRAPH_CMS_TOKEN` | GraphCMS token used on the server to create comments |

## Status and limitations

- Learning project from 2021. Most of its libraries are older versions, while `next` is set to `latest` in `package.json`, which may not match them.
- `sections/AdjacentPosts.jsx` is unfinished. It is not used on any page, and the `getAdjacentPosts` query it imports does not exist.
- New posts need a rebuild to appear, because pages are generated at build time.
