# Media Web Application

A small movie website where users can create an account, browse movies, watch trailers, and keep a watchlist.

This was a university project to practice building a server-rendered web app with Node.js and Express.

## Features

- Create an account and log in
- Browse movies by category: action, drama, and horror
- A page for each movie, with its description and trailer
- Search for movies by name
- Add movies to a personal watchlist

## Tech

Node.js, Express, EJS, HTML, CSS

User accounts and watchlists are saved in `users.json`, so no database is needed.

## Run it

You need Node.js.

```bash
npm install
node app.js
```

Open `http://localhost:3000`.

## Note

This is a learning project. Passwords are saved as plain text, so do not use a real password.
