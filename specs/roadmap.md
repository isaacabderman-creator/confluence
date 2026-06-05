# High-Level Implementation Roadmap: Confluence

## Phase 1: Local & International Data Pipelines
* [ ] Initialize FastAPI backend project structure and configure SQLite schema.
* [ ] Hardcode the validated list of open Madagascar and International news RSS endpoints into backend dictionary mappings.
* [ ] Integrate `feedparser` to cleanly ingest daily feed matrices.
* [ ] Write database routers to tag incoming data streams strictly as `local` or `international`.
* [ ] Implement global timestamp normalization to guarantee precise chronological sorting.

## Phase 2: Algorithmic Sentence Extraction & Core Services
* [ ] Install `sumy` and build a modular text-condensing service.
* [ ] Set up background workers to periodically pull articles, run LexRank sentence extractions, and populate the local SQLite cache.
* [ ] Create weather parsing client to stream text-based context from `wttr.in`.
* [ ] Build foundational API endpoints: `GET /api/news/local`, `GET /api/news/international`, and `GET /api/weather`.

## Phase 3: Financial Pipelines & Calculation Engine
* [ ] Connect the backend financial service layer to the Frankfurter API to track USD, EUR, and MGA currency conversions.
* [ ] Implement an on-demand public JSON scraper to cache raw global gold spot values directly into SQLite.
* [ ] Write a calculations endpoint (`GET /api/markets/metrics`) that serves current rates along with calculated 7-day trend arrays.

## Phase 4: Tabbed Interface & Material UI Componentry
* [ ] Scaffold React + TypeScript + Vite app shell.
* [ ] Apply the official design system palette colors (Teal `#2C4A52`, Ochre `#D4A359`) inside `tailwind.config.js`.
* [ ] Construct a clean layout incorporating the 2-column workspace layout:
    * **Left Stream Component:** News Feed (Sub-tabs: Local / International).
    * **Right Stream Component:** Markets Panel (Gold Spot, Currency Exchange, and the Interactive Purchasing Power Calculator).
* [ ] Connect frontend data hooks to the FastAPI server using TanStack Query.