# 🍿 usePopcorn — Movie Discovery & Watchlist App

A movie discovery and watchlist application built with **React**, featuring a reusable and customizable **Star Rating component**.

The project started as a React component-design exercise focused on building a reusable `StarRating` component. It has since evolved into a complete interactive movie application powered by the **OMDb API**, allowing users to search for movies, explore detailed movie information, rate movies, add them to a watched list, and manage their personal movie ratings.

**Live:** https://mibrahim-movies.vercel.app


---

## 📸 Project Overview

**usePopcorn** combines two main parts:

### ⭐ Reusable Star Rating Component

A flexible React component that allows users to:

- Select a rating by clicking on a star
- Preview a rating by hovering over the stars
- Display custom messages for each rating
- Customize the number of stars
- Customize the star color
- Customize the star size
- Set an initial default rating
- Send the selected rating to a parent component
- Validate props using PropTypes

### 🎬 Movie Application

The movie application uses the **OMDb API** to provide a complete movie-search and watchlist experience.

Users can:

- Search for movies dynamically
- View search results
- Select a movie
- View detailed movie information
- Rate selected movies
- Add movies to a watched list
- See watched movie statistics
- Remove movies from the watched list
- Your watched list is saved in the browser, so it survives a page reload
- Close movie details using the Escape key

---

# ✨ Features

## ⭐ Star Rating Component

The `StarRating` component is designed to be reusable and customizable.

### Customizable Properties

```jsx
<StarRating
  maxRating={5}
  color="#fcc419"
  size={48}
  messages={["Terrible", "Bad", "Okay", "Good", "Amazing"]}
/>
```

Supported options include:

| Prop            | Purpose                                 |
| --------------- | --------------------------------------- |
| `maxRating`     | Controls the number of stars            |
| `defaultRating` | Sets the initial rating                 |
| `color`         | Controls the star color                 |
| `size`          | Controls the star size                  |
| `messages`      | Displays custom messages for ratings    |
| `className`     | Allows custom styling                   |
| `onSetRating`   | Sends the selected rating to the parent |

---

## 🎬 Dynamic Movie Search

Movies are no longer stored only as temporary hard-coded data.

The application communicates with the **OMDb API** and searches for movies based on the user's query.

```text
User types a movie name
        ↓
query state updates
        ↓
useEffect detects the change
        ↓
OMDb API request
        ↓
Movies are received
        ↓
Movie list is rendered
```

Search requests are only made when the query contains at least **3 characters**.

```js
if (query.length < 3) {
  setMovies([]);
  setErrorMsg("");
  return;
}
```

---

## 🔎 Movie Details

Selecting a movie opens a dedicated details view.

The application fetches additional information using the movie's IMDb ID.

Movie details include:

- Title
- Release date
- Runtime
- Genre
- IMDb rating
- Plot
- Actors
- Director
- Poster

The details request is triggered whenever the selected movie changes.

```js
useEffect(
  function () {
    async function getMovieDetails() {
      const res = await fetch(
        `http://www.omdbapi.com/?apikey=${KEY}&i=${selectedId}`,
      );

      const data = await res.json();

      setMovie(data);
    }

    getMovieDetails();
  },
  [selectedId],
);
```

---

# ⭐ Rating Movies

The reusable `StarRating` component is integrated directly into the movie details page.

```jsx
<StarRating maxRating={10} size={24} onSetRating={setUserRating} />
```

The selected rating is stored in the movie details component:

```js
const [userRating, setUserRating] = useState("");
```

Once the user selects a rating, the **Add to list** button becomes available.

---

# ❤️ Watched Movies

After rating a movie, the user can add it to the watched list.

A watched movie is stored with information such as:

```js
const newWatchedMovie = {
  imdbID: selectedId,
  title,
  year,
  poster,
  imdbRating: Number(imdbRating),
  runtime: Number(runtime.split(" ").at(0)),
  userRating,
};
```

This allows the application to keep both the movie's IMDb information and the user's personal rating.

---

# 🗑️ Remove Watched Movies

Users can remove movies from their watched list.

The application uses `filter()` to create a new array without the selected movie:

```js
function handleDeleteWatched(id) {
  setWatched((watched) => watched.filter((movie) => movie.imdbID !== id));
}
```

This demonstrates immutable state updates in React.

---

# 🚫 Preventing Duplicate Movies

The application checks whether a movie has already been watched before displaying the rating interface.

```js
const isWatched = watched.map((movie) => movie.imdbID).includes(selectedId);
```

If the movie has already been added, the user sees their previous rating instead of another rating form.

```text
You rated this movie 9 ⭐
```

---

# 📊 Watched Movies Summary

The application automatically calculates statistics for watched movies.

The summary displays:

- Number of watched movies
- Average IMDb rating
- Average user rating
- Average runtime

The averages are calculated using a reusable helper function:

```js
const average = (arr) =>
  arr.reduce((acc, cur, i, arr) => acc + cur / arr.length, 0);
```

The values are then calculated from the watched movie data:

```js
const avgImdbRating = average(watched.map((movie) => movie.imdbRating));

const avgUserRating = average(watched.map((movie) => movie.userRating));

const avgRuntime = average(watched.map((movie) => movie.runtime));
```

---

# ⏳ Loading & Error Handling

The application handles different states while communicating with the API.

### Loading State

```js
const [isLoading, setIsLoading] = useState(false);
```

While movies are being fetched:

```jsx
{
  isLoading && <Loader />;
}
```

### Error State

```js
const [errorMsg, setErrorMsg] = useState("");
```

The application handles API errors and displays an appropriate error message.

For example:

```js
if (data.Response === "False") {
  throw new Error("Movie not found");
}
```

The error is then displayed using the `ErrorMessage` component.

---

# 🛑 AbortController

The movie search uses `AbortController` to cancel outdated requests.

```js
const controller = new AbortController();
```

The controller's signal is passed to `fetch()`:

```js
fetch(url, {
  signal: controller.signal,
});
```

When the effect is cleaned up:

```js
return function () {
  controller.abort();
};
```

This is especially useful when users type quickly and multiple search requests could otherwise remain active.

The application also ignores `AbortError` when handling failed requests:

```js
if (err.name !== "AbortError") {
  setErrorMsg(err.message);
}
```

---

# ⌨️ Keyboard Interaction

The movie details view can be closed using the `Escape` key.

```js
function callback(e) {
  if (e.code === "Escape") {
    onCloseMovie();
  }
}
```

The event listener is removed when the component is cleaned up:

```js
return function () {
  document.removeEventListener("keydown", callback);
};
```

This demonstrates both browser event handling and `useEffect` cleanup.

---

# 🏷️ Dynamic Browser Title

When a movie is selected, the browser tab title changes dynamically:

```js
document.title = `Movie | ${title}`;
```

When the movie details are closed, it returns to:

```text
usePopcorn
```

This is handled as a React side effect using `useEffect`.

---

# 🧠 React Concepts Practiced

This project demonstrates a wide range of React concepts.

## Functional Components

The application is divided into reusable components:

```text
App
├── NavBar
│   ├── Logo
│   ├── Search
│   └── NumResults
│
├── Main
│   ├── Box
│   │   ├── Loader
│   │   ├── ErrorMessage
│   │   └── MovieList
│   │       └── Movie
│   │
│   └── Box
│       ├── MovieDetails
│       │   └── StarRating
│       │
│       └── WatchedSummary
│           └── WatchedMoviesList
│               └── WatchedMovie
```

---

# 📦 Props

Props are used extensively to pass data and functions between components.

For example:

```jsx
<MovieList movies={movies} onSelectMovie={handleSelectedMovie} />
```

The `MovieList` then passes the movie and callback to each `Movie`:

```jsx
<Movie movie={movie} onSelectMovie={onSelectMovie} />
```

This allows child components to communicate user actions back to their parent through callback functions.

---

# 🔼 Lifting State Up

Important application state is maintained in the `App` component and passed down to child components.

For example:

```js
const [query, setQuery] = useState("");
```

The `Search` component receives:

```jsx
<Search query={query} setQuery={setQuery} />
```

The child component can therefore update state that belongs to the parent component.

The same pattern is used for:

- Selected movie
- Watched movies
- Movie selection
- Movie deletion
- Movie ratings

---

# 🧩 Component Composition

The application uses the `children` prop to make components reusable.

For example:

```jsx
<Box>
  <MovieList movies={movies} onSelectMovie={handleSelectedMovie} />
</Box>
```

The `Box` component receives the JSX through `children`:

```js
function Box({ children }) {
  return <div className="box">{children}</div>;
}
```

This makes the `Box` component independent of the specific content placed inside it.

---

# 🔄 State Management

React's `useState` hook manages dynamic application data.

The main application state includes:

```js
const [query, setQuery] = useState("");
const [movies, setMovies] = useState([]);
const [watched, setWatched] = useState([]);
const [isLoading, setIsLoading] = useState(false);
const [errorMsg, setErrorMsg] = useState("");
const [selectedId, setSelectedId] = useState(null);
```

Each piece of state has a specific responsibility:

| State        | Purpose                             |
| ------------ | ----------------------------------- |
| `query`      | Current search input                |
| `movies`     | Movies returned from the API        |
| `watched`    | Movies added to the watched list    |
| `isLoading`  | Tracks API loading state            |
| `errorMsg`   | Stores API errors                   |
| `selectedId` | Stores the currently selected movie |

---

# ⚡ useEffect & Side Effects

`useEffect` is used for several different purposes.

### Fetching Movies

```js
useEffect(() => {
  fetchMovies();
}, [query]);
```

### Fetching Movie Details

```js
useEffect(() => {
  getMovieDetails();
}, [selectedId]);
```

### Keyboard Event Listener

```js
useEffect(() => {
  document.addEventListener("keydown", callback);

  return function () {
    document.removeEventListener("keydown", callback);
  };
}, [onCloseMovie]);
```

### Updating Browser Title

```js
useEffect(() => {
  document.title = `Movie | ${title}`;

  return function () {
    document.title = "usePopcorn";
  };
}, [title]);
```

---

# ⭐ Star Rating Logic

The `StarRating` component creates stars dynamically using `Array.from()`.

```jsx
Array.from({ length: maxRating }, (_, index) => <Star key={index} />);
```

Because JavaScript arrays start at index `0`, the actual star number is:

```text
index 0 → Star 1
index 1 → Star 2
index 2 → Star 3
index 3 → Star 4
index 4 → Star 5
```

When the user clicks a star:

```jsx
onRate={() => handleRating(index + 1)}
```

The selected rating is stored:

```js
function handleRating(newRating) {
  setRating(newRating);
  onSetRating?.(newRating);
}
```

---

# 🖱️ Hover Rating

The component maintains a temporary rating:

```js
const [tempRating, setTempRating] = useState(0);
```

When the mouse enters a star:

```jsx
onHoverIn={() =>
  setTempRating(index + 1)
}
```

When the mouse leaves:

```jsx
onLeaveOut={() =>
  setTempRating(0)
}
```

The component decides which rating to display:

```jsx
full={
  tempRating
    ? tempRating >= index + 1
    : rating >= index + 1
}
```

If a temporary hover rating exists, it takes priority.

Otherwise, the component displays the user's selected rating.

---

# 💬 Custom Rating Messages

The component can display custom messages for every rating.

```jsx
<StarRating
  maxRating={5}
  messages={["Terrible", "Bad", "Okay", "Good", "Amazing"]}
/>
```

The message is selected according to the current rating.

If the number of messages matches `maxRating`, each rating can have its own message.

---

# 🔗 Sending Rating Data to the Parent

The reusable rating component can communicate with its parent using a callback prop.

Parent:

```jsx
<StarRating maxRating={10} onSetRating={setMovieRating} />
```

Inside `StarRating`:

```js
function handleRating(newRating) {
  setRating(newRating);
  onSetRating?.(newRating);
}
```

The optional chaining operator:

```js
onSetRating?.(newRating);
```

allows the component to work even when no callback is provided.

---

# 🎨 Customization

The rating component supports different configurations.

### Basic Rating

```jsx
<StarRating />
```

### Ten-Star Rating

```jsx
<StarRating maxRating={10} />
```

### Custom Color and Size

```jsx
<StarRating maxRating={5} color="blue" size={40} />
```

### Custom Messages

```jsx
<StarRating
  maxRating={5}
  messages={["Terrible", "Bad", "Okay", "Good", "Amazing"]}
/>
```

### Default Rating

```jsx
<StarRating defaultRating={3} />
```

### Parent Component Integration

```jsx
import { useState } from "react";
import StarRating from "./StarRating";

function Test() {
  const [movieRating, setMovieRating] = useState(0);

  return (
    <div>
      <StarRating maxRating={10} color="blue" onSetRating={setMovieRating} />

      <p>This movie was rated {movieRating} stars.</p>
    </div>
  );
}
```

---

# 🔁 Rendering Lists

Movies are rendered dynamically using `.map()`.

```jsx
movies.map((movie) => <Movie key={movie.imdbID} movie={movie} />);
```

Watched movies follow the same pattern:

```jsx
watched.map((movie) => <WatchedMovie key={movie.imdbID} movie={movie} />);
```

Stars are generated dynamically using `Array.from()`.

---

# 🎯 Conditional Rendering

The application uses conditional rendering throughout the interface.

For example, while movies are loading:

```jsx
{
  isLoading && <Loader />;
}
```

Movie details are displayed only when a movie is selected:

```jsx
{
  selectedId ? (
    <MovieDetails
      selectedId={selectedId}
      onCloseMovie={handleCloseMovie}
      onAddWatched={handleAddWatched}
      watched={watched}
    />
  ) : (
    <>
      <WatchedSummary watched={watched} />

      <WatchedMoviesList
        watched={watched}
        onDeleteMovie={handleDeleteWatched}
      />
    </>
  );
}
```

The rating UI also changes depending on whether the movie has already been watched.

---

# 🛡️ PropTypes

The reusable `StarRating` component uses PropTypes to validate incoming props.

```js
StarRating.propTypes = {
  maxRating: PropTypes.number,
  defaultRating: PropTypes.number,
  color: PropTypes.string,
  size: PropTypes.number,
  messages: PropTypes.array,
  className: PropTypes.string,
  onSetRating: PropTypes.func,
};
```

This helps detect incorrect prop types during development.

---

# 🌐 OMDb API Integration

The application uses the **OMDb API** for movie data.

### Search Request

```text
http://www.omdbapi.com/?apikey=API_KEY&s=SEARCH_QUERY
```

### Movie Details Request

```text
http://www.omdbapi.com/?apikey=API_KEY&i=IMDB_ID
```

The first request retrieves search results.

The second request retrieves detailed information for the selected movie.

---

# 🔄 Complete Application Flow

The complete user flow is:

```text
┌─────────────────────┐
│   User searches     │
│      for movie      │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   query state       │
│      updates        │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│     useEffect       │
│   starts API call   │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   Loading / Error   │
│     handling        │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   Movie results     │
│     displayed       │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  User selects movie │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   selectedId state  │
│      updates        │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Fetch movie details │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   Movie Details     │
│      displayed      │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   User rates movie  │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Add to watched list │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Watched summary     │
│     updates         │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Delete movie if     │
│       needed        │
└─────────────────────┘
```

---

# 📁 Project Structure

```text
src/
├── App.js
├── StarRating.js
├── index.js
└── index.css
```

### `StarRating.js`

Contains:

- `StarRating` component
- `Star` component
- Rating state
- Hover state
- Star SVG icons
- Customization props
- Callback handling
- PropTypes validation

### `App.js`

Contains the main movie application:

- API integration
- Search
- Movie results
- Movie selection
- Movie details
- Watched movies
- Rating integration
- Watched summary
- Delete functionality
- Loading and error states
- Keyboard interaction
- Browser title management

### `index.js`

Provides the React application entry point.

---

# 🛠️ Technologies Used

- **React**
- **JavaScript (ES6+)**
- **JSX**
- **React Hooks**
- **OMDb API**
- **CSS**
- **PropTypes**
- **Create React App**

---

# 🚀 Getting Started

## 1. Clone the repository

```bash
git clone https://github.com/Sabbagh96/usePopcorn.git
```

## 2. Move into the project

```bash
cd usePopcorn
```

## 3. Install dependencies

```bash
npm install
```

## 4. Install PropTypes

If it is not already installed:

```bash
npm install prop-types
```

## 5. Start the development server

```bash
npm start
```

Open the application at:

```text
http://localhost:3000
```

---

# 🔐 API Key

The application requires an **OMDb API key**.

The current implementation uses an API key in the application configuration:

```js
const KEY = "YOUR_API_KEY";
```

For production applications, API keys should be stored securely using environment variables rather than committed directly to the repository.

---

# 🆕 Project Evolution

This project has evolved significantly from its original React learning version.

### Original Version

The project initially focused on:

- Reusable Star Rating component
- Props
- State
- Event handling
- Hover interactions
- PropTypes
- Component composition
- Temporary movie data
- Watched movie UI

### Current Version

The application now includes:

- Real OMDb API integration
- Dynamic movie search
- Search query state
- API loading states
- API error handling
- `AbortController`
- Movie selection
- Movie details fetching
- Dynamic movie details
- Integrated Star Rating
- User movie ratings
- Watched movie management
- Duplicate watched movie detection
- Delete watched movies
- Watched movie statistics
- Escape-key interaction
- Dynamic browser title
- `children`-based component composition

---

# 🔮 Future Improvements

The following features are not currently implemented and could be added in future versions:

- [ ] Persist watched movies using `localStorage`
- [ ] Move the API key to environment variables
- [ ] Improve accessibility
- [ ] Add more complete keyboard navigation
- [ ] Add automated tests
- [ ] Improve responsive behavior
- [ ] Add favorites
- [ ] Add movie sorting and filtering
- [ ] Add pagination for search results
- [ ] Improve API error messages
- [ ] Add persistent user preferences

---

# 📚 Learning Purpose

This project was created as part of my React learning journey.

It started with a focus on understanding **reusable component design** through the `StarRating` component and gradually evolved into a practical application using real-world React patterns.

The project focuses on understanding:

- How components communicate
- How props pass data and functions
- How state controls the interface
- How to lift state up
- How callback functions communicate from child to parent
- How to use `useEffect` for side effects
- How to fetch and manage asynchronous data
- How to handle loading and error states
- How to clean up effects
- How to build reusable UI components
- How multiple React concepts work together inside a real application

---

# 👨‍💻 Author

**Mohamed Ibrahim**

Junior Front-End Developer focused on building modern and interactive web applications with React and JavaScript.

---

# 📄 License

This project is available for educational and personal use.
