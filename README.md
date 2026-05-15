# 📚 Library Manager

A lightweight JavaScript utility for managing and querying a book catalog. Provides simple functions to retrieve book information, filter by author, generate summaries, and compute reading statistics.

---

## Features

- List all books with their authors
- Retrieve summaries for every book in the catalog
- Filter books by a specific author
- Calculate the total page count across the entire library

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher recommended)

### Installation

```bash
git clone https://github.com/your-username/library-manager.git
cd library-manager
```

### Usage

```bash
node library.js
```

---

## API Reference

### `getBookInformation(catalog)`

Returns a formatted string listing each book's title and author.

```js
getBookInformation(library);
// "Your Next Five Moves: Master the Art of Business Strategy by Patrick Bet-David and Greg Dinkin"
// "Atomic Habits by James Clear"
// ...
```

| Parameter | Type  | Description                  |
|-----------|-------|------------------------------|
| `catalog` | Array | Array of book objects        |

---

### `getBookSummaries(catalog)`

Returns a newline-separated string of all book descriptions.

```js
getBookSummaries(library);
// "A book on how to plan ahead"
// "A practical book about discarding bad habits and building good ones"
// ...
```

| Parameter | Type  | Description           |
|-----------|-------|-----------------------|
| `catalog` | Array | Array of book objects |

---

### `getBooksByAuthor(catalog, author)`

Returns an array of books written by the specified author. The match is case-sensitive and exact.

```js
getBooksByAuthor(library, "Arvid Kahl");
// [
//   { title: "The Embedded Entrepreneur", author: "Arvid Kahl", ... },
//   { title: "Zero to Sold", author: "Arvid Kahl", ... }
// ]
```

| Parameter | Type   | Description                        |
|-----------|--------|------------------------------------|
| `catalog` | Array  | Array of book objects              |
| `author`  | String | Full name of the author to filter  |

---

### `getTotalPages(catalog)`

Returns the total number of pages across all books in the catalog.

```js
getTotalPages(library);
// 2512
```

| Parameter | Type  | Description           |
|-----------|-------|-----------------------|
| `catalog` | Array | Array of book objects |

---

## Book Schema

Each book in the catalog follows this structure:

```js
{
  title: String,   // Full title of the book
  author: String,  // Author(s) name
  about: String,   // Short description of the book
  pages: Number,   // Total page count
}
```

---

## Current Library

| Title | Author | Pages |
|-------|--------|-------|
| Your Next Five Moves | Patrick Bet-David and Greg Dinkin | 320 |
| Atomic Habits | James Clear | 320 |
| Choose Your Enemies Wisely | Patrick Bet-David | 304 |
| The Embedded Entrepreneur | Arvid Kahl | 308 |
| How to Be a Coffee Bean | Jon Gordon | 256 |
| The Creative Mindset | Jeff DeGraff and Staney DeGraff | 168 |
| Rich Dad Poor Dad | Robert Kiyosaki and Sharon Lechter | 336 |
| Zero to Sold | Arvid Kahl | 500 |

**Total pages:** 2,512

---

## Contributing

Contributions are welcome! To add a book to the library or extend the utility functions:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---
