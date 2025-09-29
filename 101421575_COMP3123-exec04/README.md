# 101421575_COMP3123-exec04

> Replace **101421575** with your actual student number before zipping/pushing.

## Setup

```bash
npm install
```

## Run (development with auto-reload)

```bash
npm run dev
```

## Run (start)

```bash
npm start
```

## Endpoints

- `GET /hello` → **"Hello Express JS"** (text/plain)
- `GET /user?firstname=John&lastname=Doe` → `{ "firstname": "John", "lastname": "Doe" }` (defaults: Pritesh/Patel)
- `POST /user/:firstname/:lastname` → `{ "firstname": "...", "lastname": "..." }`
- `POST /users` body JSON array → echoes the array back

## Static file

Place `instruction.html` in `public/`. It will be available at:

```
http://localhost:3000/instruction.html
```

## Example cURL

```bash
curl http://localhost:3000/hello
curl "http://localhost:3000/user?firstname=John&lastname=Doe"
curl -X POST http://localhost:3000/user/John/Doe
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '[{"firstname":"Pritesh","lastname":"Patel"},{"firstname":"John","lastname":"Doe"}]'
```

## GitHub quick start

```bash
# inside this folder:
git init
git add .
git commit -m "exec04 initial commit"

# create a new empty repo on GitHub named 101421575_COMP3123-exec04 (replace 101421575)
git branch -M main
git remote add origin https://github.com/<your-username>/101421575_COMP3123-exec04.git
git push -u origin main
```
