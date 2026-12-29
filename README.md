# spring-next-blog

> [한국어 문서 (Korean)](README.kr.md)

Korean personal blog built with a Next.js frontend and a Spring Boot backend. It ran kimjunyoung.com until December 2026.

## Origin

This repository started from the public repository [remote-in-japan](https://github.com/remote-jp/remote-in-japan) in February 2026 and was rebuilt with Next.js in May 2026. Its commit history is kept, so GitHub also lists the original authors as contributors.

## Repository Structure

```
client/    # Next.js 15 frontend
server/    # Spring Boot backend (Gradle)
supabase/  # Database migrations
```

## Tech Stack

### client

- **Framework**: Next.js 15 (App Router) + React 19 + TypeScript
- **Styling**: TailwindCSS v4 (`@theme` CSS variables)
- **Markdown**: `gray-matter` + `unified` pipeline (`rehype-starry-night` code highlighting)
- **Data**: Spring Boot API (reads Supabase directly when `USE_SUPABASE=true`)
- **Search**: `⌘K` / `/` search palette over `public/search-ko.json` (generated at prebuild)
- **Deployment**: Vercel

### server

- Spring Boot 4.0.9, Java 17, Gradle
- Spring Web MVC, Data JPA, Validation, PostgreSQL
- springdoc OpenAPI (`/swagger-ui.html`)
- **Deployment**: Docker Compose

## Install & Run

### client

1. Clone this repository
2. Create `client/.env.local` from `client/.env.example`
3. Install dependencies and run:
   ```bash
   cd client
   npm install
   npm run dev
   ```

4. Build for production:
   ```bash
   npm run build
   ```
   The prebuild step automatically generates `public/search-ko.json`.

5. Regenerate search index only:
   ```bash
   node scripts/build-search.mjs
   ```

### server

```bash
cd server
./gradlew build
./gradlew bootRun
```

Before `bootRun`, create `server/.env` from `server/.env.example` with the database connection and the write API key (`API_KEY`). Tables are not created automatically, so they must already exist in the database.

## Deploy to Vercel

Connect the GitHub repository to Vercel and set **Root Directory** to `client`. Without it, Vercel cannot find the Next.js project in the repository root.

## Posts

Posts are read, created, updated, and deleted through the Spring Boot API (`/api/posts`). Creating, updating, and deleting require an API key.

## License

The theme is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
