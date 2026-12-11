# React Platform (WSEI)

A multi-page dashboard for a corporate knowledge and contracts platform, built in React + TypeScript against public mock APIs.

Course project at WSEI Kraków, March–July 2021.

## What it does

- **Home**: profile tile, a slider of workspaces, "Latest publications" and a "Resume your work" feed with text filter, "All / Followed" dropdown and pagination.
- **Entities**: a grid of entities with mosaic / list toggle, alphabetical sort, text search, category filter and a full-screen mode.
- **Profile**: a profile card with an edit mode, plus a longer form (fees, proposals, internal reviews).
- **Workspace**: workspace header, three "start here" tiles and a filterable feed of updates.
- Top bar with search and an expandable navigation menu; left menu; 404 page.

All content (users, posts, comments, photos) comes from [JSONPlaceholder](https://jsonplaceholder.typicode.com/), so the texts are placeholders by design.

## How it works

- **Redux + redux-thunk** store with four slices: `users`, `posts`, `comments`, `photos` (`src/reducers`, `src/actions`). Data is fetched once in `MainPage` and shared across pages.
- **React Router 5** for the pages (`src/entities/routes.ts`, `src/Pages`).
- **styled-components** for all styling, with a shared colour palette in `src/styledHelpers`.
- Components grouped by **atomic design** (`atoms`, `molecules`, `organisms`) inside each page.
- Filtering, sorting and pagination are done client-side on the fetched lists.
- Material UI for a few controls (pagination, icon buttons), `keen-slider` for the workspace carousel, `react-full-screen` for the full-screen view.

## Tech stack

React 17, TypeScript 4, Redux, redux-thunk, React Router 5, styled-components, Material UI 4, keen-slider.

## Run it locally

The project uses `react-scripts` 4, which expects Node 14 or 16.

```bash
yarn install
yarn start      # http://localhost:3000
```

`npm install && npm start` works as well (a `package-lock.json` is included).

## Project structure

```
src/
  Pages/          Home, Entities, Profile, Workspace, NotFound, ...
    <Page>/atoms, molecules, organisms, styles
  components/     TopBar, LeftMenu
  actions/        thunks fetching users, posts, comments, photos
  reducers/       Redux slices and the root state type
  entities/       TypeScript types and route list
  media/          icons and reference mockups (page1.png, workspace.png, ...)
```

## Status

Archived student project, not maintained. The filter modal on the Entities page was left unfinished.

---

More of my work: [madejski.ai](https://madejski.ai)
