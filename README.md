# SuDu Notes

A simple notes web app where you can add, view, edit and delete notes. The frontend is built with Vue 3 and the backend is a Spring Boot REST API.

## Live demo

- **Frontend:** https://sudunotes.vercel.app
- **API:** https://sudunotes.onrender.com/notes

The API runs on Render's free tier, which sleeps when idle. The first request after a while can take up to a minute while it wakes up.

## Tech stack

| Part | Technology |
|------|------------|
| Frontend | Vue 3 (Composition API), Vite, plain JavaScript |
| Backend | Spring Boot 4, Java 17, Gradle |
| Database | H2 (in-memory) via Spring Data JPA |
| Deployment | Frontend on Vercel, backend on Render using Docker |


## API endpoints

Base URL: `/notes`. A note has `id`, `title` and `content`. The title is optional.

| Method | Path | What it does | Success |
|--------|------|--------------|---------|
| GET | `/notes` | List all notes | 200 |
| GET | `/notes/{id}` | Get one note | 200, or 404 if not found |
| POST | `/notes` | Create a note | 201 with the created note |
| PUT | `/notes/{id}` | Update a note | 200, or 404 if not found |
| DELETE | `/notes/{id}` | Delete a note | 204, or 404 if not found |

Example request body for POST and PUT:

```json
{
  "title": "Shopping",
  "content": "Milk, eggs, bread"
}
```

## Running locally

### Backend

Requires Java 17.

```bash
cd notes-api
./gradlew bootRun        # on Windows: gradlew.bat bootRun
```

The API starts on port 8080 by default. The frontend expects it on port **8081** when running locally, so either start the backend with `SERVER_PORT=8081`, or set `VITE_API_URL` for the frontend (see below).


### Frontend

Requires Node.js.

```bash
cd frontend
npm install
npm run dev
```

Then open http://localhost:5173.

The API URL comes from the `VITE_API_URL` environment variable, and falls back to `http://localhost:8081/notes` when it isn't set. For example, to point the local frontend at another URL, create `frontend/.env.local` containing:

```
VITE_API_URL=http://localhost:8080/notes
```

## Notes and limitations

- **Data resets:** H2 keeps data in memory, so all notes are lost when the backend restarts or Render puts it to sleep. A real deployment would use a persistent database such as MySQL or PostgreSQL.
- **Optional title:** a note can be saved without a title. The list shows it as "Untitled".
- **CORS:** the API only accepts browser requests from `http://localhost:5173` and `https://sudunotes.vercel.app`.
- **No login:** all notes are shared, since authentication was outside the task's scope.

## Development process

used Claude for setup work and for the Vue frontend, since Vue was new to me. I wrote most of the backend myself, with Claude helping fix errors and giving me the update (PUT) method.
### 1. Dockerfile

- **Prompt:** List out deploy steps
- **AI output:** a multi-stage Dockerfile that builds the jar with Gradle in a JDK image, then runs it in a smaller JRE image.
- **How I verified it:** I asked what each line does, for example why `chmod +x` is needed when the project comes from Windows, then deployed it on Render and checked that `/notes` responded.
- **Why:** I kept it as generated. The two stages keep the final image small, since it only holds the Java runtime and the jar.

### 2. Vue frontend 

- **Prompt:** Create the frontend vue file
- **AI output:** A full `App.vue` with a note form, a responsive card list, a delete confirmation, and API calls using `fetch` with async/await- 
- **How I verified it:** I allowed the frontend's address in the backend's CORS settings, tested add, edit and delete locally and on the live site.
- **Why:** Generating the first version let me focus on learning how Vue works instead of starting from a blank file.


### 3. Title validation (a suggestion I rejected)

- **Prompt:** Claude suggested making the note title required. I asked why it can't be blank
- **AI output:** It said empty titles would show as blank rows, and that the server should reject bad input itself.
- **What I did:** I kept titles optional. Untitled notes save normally and show as "Untitled" in the list.
- **Why:** A note can be just content, like a quick memo, so requiring a title would block a normal use case.