# BiriApp API

REST backend for [BiriApp](https://github.com/furkanozelge/biriapp).

![Node](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-47A248?style=flat-square&logo=mongodb&logoColor=white)

## Stack

- **Express** with `helmet` and `cors`
- **MongoDB** through Mongoose
- **Auth** dependencies in place (`jsonwebtoken`, `bcryptjs`); routes are being built out
- Configuration through `.env` (`dotenv`)

## Getting started

```bash
npm install
cp .env.example .env    # then fill in the values
npm run dev             # nodemon + ts-node
```

```bash
npm run build && npm start   # production build
```

## Environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | `mongodb://localhost:27017/biriapp` | Database connection |
| `PORT` | `3000` | HTTP port |
| `JWT_SECRET` | – | Secret for signing tokens |

Health check: `GET /` returns `{ "message": "BiriApp API is running" }`.
