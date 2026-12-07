# BriefReady

BriefReady converts project ideas into structured, actionable briefs through guided clarification.

## Run locally

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env`
3. Configure MongoDB and OpenAI credentials if available
4. Run both services: `npm run dev`
5. Open `http://localhost:5173`

Without `MONGODB_URI`, the API uses session-memory storage. Without `OPENAI_API_KEY`, it uses validated local fallback generation.

## Environment

- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: long random signing secret
- `OPENAI_API_KEY`: OpenAI API key
- `OPENAI_MODEL`: defaults to `gpt-4o-mini`
- `CLIENT_URL`: allowed browser origin
- `PORT`: API and production web port

## Test

`npm test`

`npm run build`

## Docker

`docker compose up --build`

The application will be available at `http://localhost:5000`.
