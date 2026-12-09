# Pulse — Vanilla JavaScript Dashboard

A responsive, interactive analytics dashboard built with **HTML, CSS, and plain JavaScript**. It uses no libraries, frameworks, package managers, or build tools.

## Features

- Real-time search by customer name or category
- Category dropdown filter
- Sort by newest, oldest, name, and amount
- Dynamic summary cards (record count, revenue, average order, categories)
- Empty state when no records match
- Responsive layout for desktop and mobile
- Sample data stored in a JavaScript array

## How to run

1. Download or clone this repository.
2. Open the project folder.
3. Double-click `index.html` to open it in your browser.

That's it — no installation or server is required.

You can also use the **Live Server** extension in Visual Studio Code, but it is optional.

## Customize the data

Open `index.html` and find the `records` array inside the `<script>` tag. Add, edit, or remove objects using this structure:

```js
{
  id: 11,
  name: "Your Name",
  category: "Books",
  date: "2026-12-09",
  amount: 1200,
  status: "Completed"
}
```

The category dropdown and dashboard statistics update automatically based on the data.

## GitHub upload

1. Create a new repository on GitHub, for example `day-1-vanilla-js-dashboard`.
2. Add `index.html` and `README.md` to the repository.
3. Commit the files with a message such as `Build interactive Vanilla JS dashboard`.
4. Open the repository on GitHub and check that the README explains how to run the project.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript (DOM, arrays, `filter`, `sort`, `reduce`, and event listeners)
