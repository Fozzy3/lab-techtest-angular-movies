<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Angular Movies: Movie CRUD and a sidebar layout in Angular 15"></p>

Two small Angular 15 apps written for a technical test in January 2023: `movies`, a CRUD for a movie list backed by a fake REST API, and `maquetar`, a page layout with a collapsible side menu. Made by Carlos Mora.

> **Status:** finished in 2023. Kept as an archive; not maintained.

## What it does

- `movies` lists movies (name, rating, country) in an Angular Material table with sorting, paging and a text filter.
- A dialog form adds a movie or edits the selected one; each row also has a delete button.
- The data comes from `json-server` reading `db.json`, through an `ApiService` that sends GET, POST, PUT and DELETE to `localhost:3000/movieList`.
- `maquetar` has a side menu that collapses and expands, with ten routed sections (Consultas, Radicación, Verificaciones, Trámites, Certificados, Visor Geográfico and others). The sections are empty placeholder pages.

```mermaid
flowchart LR
  M[movies app :4200] -->|HttpClient| J[json-server :3000]
  J --> D[(db.json)]
```

## Stack

Angular 15 · TypeScript · Angular Material · Reactive Forms · json-server

## Run it

Untested since 2023. `json-server` is not in `package.json`; it was run as a global tool.

```bash
cd movies
npm install
json-server --watch db.json    # fake API on http://localhost:3000
npm start                      # ng serve, on http://localhost:4200
```

```bash
cd maquetar
npm install
npm start
```

## Structure

```
movies/
  db.json             sample data for json-server
  src/app/            table page, dialog form, ApiService
maquetar/
  src/app/sidenav/    collapsible menu and its entries
  src/app/body/       area where routed pages render
  src/app/<section>/  one placeholder component per menu entry
```

## Credits

Carlos Mora.
