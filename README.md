# Rising Little Angels Pre-Primary School

## Local setup

```bash
# 1) Start database
docker compose up -d db

# 2) Install deps
npm install

# 3) Apply migrations
npx prisma migrate dev

# 4) Seed sample data
npm run db:seed

# 5) Start website (frontend + backend API)
npm run dev
```

Admin login
- email: `admin@rla-school.com`
- password: `changeme123`

## Helpful scripts
- `npm run db:up` / `db:down` – start/stop Postgres docker service
- `npm run db:migrate` – apply Prisma migrations
- `npm run db:seed` – seed sample data
- `npm run db:reset` – reset DB then seed
