# TuneTable Frontend

[![build](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/build.yml/badge.svg)](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/build.yml)
[![tests](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/tests.yml/badge.svg)](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/tests.yml)
[![release](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/release.yml/badge.svg)](https://github.com/mrdcvlsc/TuneTableFrontend/actions/workflows/release.yml)

Web interface for **TuneTable**, a subject scheduling system using genetic algorithms.
Built with React 19, MUI and Vite.

> [!IMPORTANT]
> This app needs the **[TuneTableBackend](https://github.com/mrdcvlsc/TuneTableBackend)** to be running.
> Setup instructions for the whole system (backend, frontend and sample data) are in the
> **[backend README](https://github.com/mrdcvlsc/TuneTableBackend#readme)**.

## Development

```bash
npm install
npm run dev      # http://localhost:5173
```

Before the first run, open [`src/js/basics.js`](src/js/basics.js) and point `base_url` at your backend:

```js
const DEV = true
const base_url = 'http://localhost:3000'
```

- Keep the dev server on port **5173**. The backend only accepts development requests from that port.
- If pages load but every list is empty, `base_url` is wrong or the backend isn't running.

## Production build

```bash
npm run build    # output goes to ./dist
```

For a production build, set `const DEV = false` in `src/js/basics.js` first. The app then calls the API on the same
origin it was loaded from, so `dist/` must be served **by the backend** (copied to `TuneTableBackend/dist/`).
From the backend folder, `make frontend_local_release` does all of this for you.

Each push to `main` also publishes a prebuilt `dist.zip` on the [Releases](https://github.com/mrdcvlsc/TuneTableFrontend/releases) page.

## Project layout

This is a multi-page app: each folder in `src/` with an `index.html` is its own page (they are listed in [`vite.config.js`](vite.config.js)).

| Folder | Page |
|---|---|
| `src/` | Home |
| `src/login/` | Department login |
| `src/schedule/` | Generate, view and edit class schedules |
| `src/instructors/` | Manage instructors and their available hours |
| `src/rooms/` | Manage rooms and view room schedules |
| `src/subjects/` | Manage subjects |
| `src/curriculums/` | Manage curricula, sections and instructor assignments |
| `src/departments/` | Manage departments |
| `src/view_schedule/`, `src/view_instructors/` | Read-only views |
| `src/js/` | API calls to the backend (`basics.js` holds the backend URL and `DEV` flag) |
| `src/components/` | Shared components (header, theme, loading, context menu) |

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build into `dist/` |
| `npm run preview` | Serve the built `dist/` locally (API calls still need the backend) |
| `npm run lint` | Run ESLint |
