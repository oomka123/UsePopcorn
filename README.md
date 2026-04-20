# 🍿 usePopcorn

A React movie search and watchlist app built with hooks and the OMDB API.

## Features

- 🔍 Search movies in real-time using the OMDB API
- 🎬 View detailed info for each movie (plot, cast, director, runtime, IMDB rating)
- ⭐ Rate movies with an interactive star rating component
- 📋 Add movies to your personal watched list
- 📊 See average IMDB rating, your average rating, and average runtime across your watched list
- 💾 Watched list persists across sessions via localStorage
- ⌨️ Press **Enter** to focus the search bar from anywhere, **Escape** to close a movie

## Tech Stack

- React (hooks: `useState`, `useEffect`, `useRef`, custom hooks)
- Custom hooks: `useMovies`, `useLocalStorageState`, `useKey`
- [OMDB API](https://www.omdbapi.com/)

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/usepopcorn.git
cd usepopcorn
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up your API key

Create a `.env` file in the root of the project:

```
REACT_APP_OMDB_KEY=your_api_key_here
```

You can get a free API key at [omdbapi.com](https://www.omdbapi.com/apikey.aspx).

Then update `App.js`:

```js
const KEY = process.env.REACT_APP_OMDB_KEY;
```

### 4. Run the app

```bash
npm start
```

## Project Structure

```
src/
├── App.js                  # Main component and UI
├── StarRating.js           # Reusable star rating component
├── useMovies.js            # Custom hook for fetching movies
├── useLocalStorageState.js # Custom hook for persisted state
└── useKey.js               # Custom hook for keyboard events
```
