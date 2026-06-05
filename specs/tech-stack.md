# Tech Stack Configuration: Confluence

## Design & Theme (Soft Material UI)
* **Primary Canvas Background:** `#F5F7F8` (Soft, cool gray-white)
* **Cards & Surface Elements:** `#FFFFFF` (Pure white with subtle depth shadows)
* **Primary Brand / Icon / Headers:** `#2C4A52` (Deep River Teal)
* **Accent Highlights (Markets / Tabs):** `#D4A359` (Silty Gold / Ochre)

## Frontend
* **Framework:** React + Vite + TypeScript
* **Styling:** Tailwind CSS
* **State Management:** TanStack Query (React Query) for rapid client-side caching and ultra-smooth feed switching.

## Backend
* **Framework:** Python with FastAPI (Asynchronous request routing for external parallel streams).
* **Scraping & Parsing:** * `feedparser`: Programmatic ingestion of validated open RSS streams (Midi Madagasikara, Newsmada, and predictable global news wires).
    * `newspaper3k`: Clean, structural article body extraction to bypass sidebars, advertisements, and web layout boilerplates.
* **Text Condensing Engine:**
    * `sumy` (Python library): Implements the **LexRank** or **Luhn** algorithms to isolate the top 2-3 most valuable sentences from an article body locally without cloud AI overhead. (Designed modularly to allow future swap-outs for AI text summaries or local LLMs).
* **Database:** SQLite (To securely cache text streams, weather conditions, and market rates for instant client retrieval).

## Third-Party APIs
* **Finance & Markets:** Frankfurter API (Open-source, registration-free currency metrics tracking USD, EUR, and local MGA rates).
* **Weather Context:** `wttr.in` tracking endpoint (Text-based, zero-tracking, lightweight meteorological stream).