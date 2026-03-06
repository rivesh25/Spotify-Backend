# Spotify Backend Clone

A short backend practice project inspired by Spotify. It is built with Node.js, Express, and MongoDB to practise authentication, role-based access, file upload handling, and REST API design.

## What it does

- user registration, login, and logout
- cookie-based JWT authentication
- role-based access for `user` and `artist`
- music upload for artists
- album creation for artists
- fetch all songs, albums, and album details

## Tech stack

- Node.js
- Express
- MongoDB with Mongoose
- JWT
- Multer
- ImageKit

## Main routes

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`

### Music

- `POST /api/music/upload` - artist only
- `POST /api/music/album` - artist only
- `GET /api/music` - user only
- `GET /api/music/albums` - user only
- `GET /api/music/albums/:albumId` - user only

## Environment variables

Create a `.env` file and add:

- `MONGO_URI`
- `JWT_SECRET`
- `IMAGEKIT_PRIVATE_KEY`

## Run locally

1. Install dependencies with `npm install`
2. Start development server with `npm run dev`
3. Server runs on `http://localhost:3000`

## Note

This is a learning project made to practise backend development concepts, not a production-ready Spotify replacement.