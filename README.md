# node-df-single

Single-stage **`node:20`** (Debian, glibc) Dockerfile — install, then run.

## Expected on deploy
**Kaniko builds the provided single-stage Dockerfile on glibc → build + run
succeed.** `npm ci` installs deps, `node server.js` serves on `EXPOSE 3000`.
Pure-JS Express, no native modules. Should deploy and serve.

## Run
```bash
npm install
npm start
```
