# ⭐ React Star Rating Component

A reusable and customizable star rating component built with React.

This project was created while practicing React component design, props, state management, event handling, reusable UI components, and PropTypes validation.

The repository also contains an early version of the **usePopcorn** movie application, which displays available movies and previously watched movies.

---

## 📸 Project Overview

The main feature of this project is a reusable `StarRating` component that allows users to:

- Select a rating by clicking on a star
- Preview a rating by hovering over the stars
- Display custom messages for each rating
- Customize the number of stars
- Customize the star color
- Customize the star size
- Set an initial default rating
- Send the selected rating to a parent component

Example:

```jsx
<StarRating
  maxRating={5}
  color="#fcc419"
  size={48}
  messages={["Terrible", "Bad", "Okay", "Good", "Amazing"]}
/>
```

---

## 🚀 Features

### Star Rating Component

- Reusable React component
- Dynamic number of stars
- Click-based rating selection
- Hover preview
- Custom rating messages
- Custom colors and sizes
- Default rating support
- Callback function for sending the selected rating to a parent component
- Prop validation using PropTypes

### Movie Application

The project also includes an early version of a movie application with:

- Navigation bar
- Movie search input
- Movies result counter
- Movie list
- Watched movies list
- Watched movies summary
- Average IMDb rating
- Average user rating
- Average movie runtime
- Collapsible content boxes

---

## 🛠️ Technologies Used

- React
- JavaScript
- JSX
- React Hooks
- CSS
- PropTypes
- Create React App

---

## 🧠 React Concepts Practiced

This project demonstrates several important React concepts.

### Functional Components

The interface is divided into reusable components such as:

```text
StarRating
Star
App
NavBar
Logo
Search
NumResults
Main
Box
MovieList
Movie
WatchedSummary
WatchedMoviesList
WatchedMovie
```

### Props

Props are used to pass data and functions between components.

```jsx
<StarRating
  maxRating={10}
  color="blue"
  onSetRating={setMovieRating}
/>
```

### State Management

The `useState` hook stores data that changes over time.

Inside the star rating component:

```jsx
const [rating, setRating] = useState(defaultRating);
const [tempRating, setTempRating] = useState(0);
```

- `rating` stores the final rating selected by the user.
- `tempRating` stores the temporary rating while hovering.

Inside the parent test component:

```jsx
const [movieRating, setMovieRating] = useState(0);
```

This stores the selected rating in the parent component.

### Event Handling

The component responds to mouse events:

```jsx
onClick={onRate}
onMouseEnter={onHoverIn}
onMouseLeave={onLeaveOut}
```

These events allow users to select and preview ratings.

### Lifting State Up

The selected rating can be sent from `StarRating` to its parent component using a callback prop.

```jsx
<StarRating onSetRating={setMovieRating} />
```

Inside `StarRating`:

```jsx
function handleRating(newRating) {
  setRating(newRating);
  onSetRating?.(newRating);
}
```

The optional chaining operator prevents an error when no callback is provided:

```jsx
onSetRating?.(newRating);
```

### Component Composition

The application uses component composition through `children` and JSX props.

```jsx
<NavBar>
  <Search />
  <NumResults movies={movies} />
</NavBar>
```

The `Box` component receives JSX through the `element` prop:

```jsx
<Box element={<MovieList movies={movies} />} />
```

### Rendering Lists

Movies and stars are created dynamically using `.map()` and `Array.from()`.

Creating stars:

```jsx
Array.from({ length: maxRating }, (_, index) => (
  <Star key={index} />
));
```

Rendering movies:

```jsx
movies.map((movie) => (
  <Movie key={movie.imdbID} movie={movie} />
));
```

### Conditional Rendering

Stars are displayed as full or empty depending on the selected rating:

```jsx
full={
  tempRating
    ? tempRating >= index + 1
    : rating >= index + 1
}
```

Custom messages are displayed conditionally:

```jsx
messages.length === maxRating
  ? messages[tempRating ? tempRating - 1 : rating - 1]
  : tempRating || rating || ""
```

### PropTypes

PropTypes validate the props passed to `StarRating`.

```jsx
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

---

## ⚙️ Star Rating Logic

The component creates stars dynamically based on `maxRating`:

```jsx
Array.from({ length: maxRating }, (_, index) => ...)
```

JavaScript indexes start from `0`, so `index + 1` represents the real star number.

```text
index 0 → star 1
index 1 → star 2
index 2 → star 3
index 3 → star 4
index 4 → star 5
```

When the user clicks a star:

```jsx
onRate={() => handleRating(index + 1)}
```

The selected rating is saved:

```jsx
function handleRating(newRating) {
  setRating(newRating);
  onSetRating?.(newRating);
}
```

When the user hovers over a star:

```jsx
onHoverIn={() => setTempRating(index + 1)}
```

When the mouse leaves:

```jsx
onLeaveOut={() => setTempRating(0)}
```

The component decides whether each star should be full or empty:

```jsx
full={
  tempRating
    ? tempRating >= index + 1
    : rating >= index + 1
}
```

If a temporary hover rating exists, it is displayed. Otherwise, the selected rating is displayed.

---

## 📁 Project Structure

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
- PropTypes validation

### `App.js`

Contains the early movie application components and temporary movie data.

### `index.js`

Renders examples of the reusable star rating component and demonstrates how to read the selected rating from a parent component.

---

## ▶️ Running the Project

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Move into the project folder:

```bash
cd your-repository-name
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

---

## 📦 Required Dependency

Install PropTypes if it is not already installed:

```bash
npm install prop-types
```

---

## 💻 Usage Examples

### Basic Rating

```jsx
<StarRating />
```

### Custom Number of Stars

```jsx
<StarRating maxRating={10} />
```

### Custom Color and Size

```jsx
<StarRating
  maxRating={5}
  color="blue"
  size={40}
/>
```

### Custom Messages

```jsx
<StarRating
  maxRating={5}
  messages={[
    "Terrible",
    "Bad",
    "Okay",
    "Good",
    "Amazing",
  ]}
/>
```

### Default Rating

```jsx
<StarRating defaultRating={3} />
```

### Reading the Rating in a Parent Component

```jsx
import { useState } from "react";
import StarRating from "./StarRating";

function Test() {
  const [movieRating, setMovieRating] = useState(0);

  return (
    <div>
      <StarRating
        maxRating={10}
        color="blue"
        onSetRating={setMovieRating}
      />

      <p>This movie was rated {movieRating} stars.</p>
    </div>
  );
}
```

---

## 🔮 Future Improvements

- Fetch movies from the OMDb API
- Search movies dynamically
- Select a movie and display its details
- Rate selected movies
- Add movies to a watched list
- Remove movies from the watched list
- Save watched movies to local storage
- Improve accessibility
- Add keyboard navigation
- Add automated tests
- Make the application fully responsive

---

## 📚 Learning Purpose

This project was created for educational purposes while learning React.

It focuses on understanding how reusable components communicate, how state controls the interface, and how callback functions send information from child components to parent components.

---

## 👤 Author

Created as part of my React learning journey.

---

## 📄 License

This project is available for educational and personal use.
