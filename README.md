# shelfie

Shelfie is a personal catalog for keeping track of books, movies, and TV series. Its FastAPI backend stores collection data in PostgreSQL and can search Open Library and TMDB for titles.

## Tech Stack
- React 19, TypeScript, and Vite
- FastAPI, SQLAlchemy, and Alembic
- PostgreSQL
- TMDB API and Open Library

## Set up

### Requirements
- Python 3.11+
- PostgreSQL
- Node.js 20.19+ or 22.12+, and npm

### Backend

From the repository root, create and activate a virtual environment, then install the backend dependencies:

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env.local` with a PostgreSQL connection string and a TMDB API key:

```dotenv
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/<database>
TMDB_API_KEY=<your-tmdb-api-key>
```

Create the PostgreSQL database named in `DATABASE_URL`, then run the migrations and start the API:

```bash
alembic upgrade head
uvicorn app.main:app --reload --port 8001
```

The API documentation is available at [http://localhost:8001/docs](http://localhost:8001/docs).

### Frontend

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Vite prints the local frontend URL when the development server starts. The frontend API client currently targets `http://localhost:8001`. The backend does not currently configure CORS, so browser requests from the separate Vite origin may require CORS configuration.

## Usage

The frontend has navigation for Home, Books, Movies, and Series. The API supports collection operations and title searches; for example:

```bash
curl http://localhost:8001/api/books
curl "http://localhost:8001/api/books/search?query=Dune"
curl "http://localhost:8001/api/movies/search?query=Arrival"
```

Book searches use Open Library and do not require an API key. Movie and TV searches use TMDB and require `TMDB_API_KEY`.

## API Endpoints

- `/api/books` — manage saved books; `/search` searches Open Library and `/openlibrary/{book_id}` fetches a book.
- `/api/movies` — manage saved movies; `/search` searches TMDB.
- `/api/series` — manage saved series; `/search` searches TMDB and `/{serie_id}/seasons` lists seasons.
- `/api/items` — manage general collection items; listing supports `type`, `status`, `is_favorite`, and `genre` filters.
- `/api/genres` — list and retrieve genres.
- `/api/sagas` — manage sagas.
- `/api/items/{item_id}/comments` — list, add, and delete comments for an item.

Collection endpoints provide the operations implemented by each router; see `/docs` for request and response schemas.

## Useful Commands

Run these from `frontend/`:

```bash
npm run dev      # start the Vite development server
npm run build    # type-check and create a production build
npm run lint     # lint the frontend
npm run preview  # preview the production build
```

## Project Structure

- `backend/app/routers/` — API routes
- `backend/app/models/` and `backend/app/schemas/` — database models and API schemas
- `backend/app/services/` — TMDB and Open Library integrations
- `backend/migrations/` — Alembic database migrations
- `frontend/src/pages/` — Home, Books, Movies, and Series pages
- `frontend/src/services/` — frontend API clients
