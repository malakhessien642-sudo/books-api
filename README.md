# Books API

A small ASP.NET Core Web API for books. It uses controllers and an in-memory list (no database).

## Run

```
dotnet --version
dotnet run
```

Open the URL printed in the terminal and add `/swagger` (for example `http://localhost:5xxx/swagger`).

## Endpoints

| Method | Route | Result |
| --- | --- | --- |
| GET | /api/books | 200, list of all books |
| GET | /api/books/{id} | 200 with the book, 404 if missing |
| POST | /api/books | 201 with the new book (id starts at 3) |
| PUT | /api/books/{id} | 204, 404 if missing |
| DELETE | /api/books/{id} | 204, 404 if missing |
| GET | /api/books/search?title=clean | 200, books whose title contains the text, `[]` if none |

Example body for POST and PUT:

```json
{ "title": "Clean Code", "author": "Robert C. Martin", "year": 2008 }
```

## Project layout

- `Program.cs`: app setup (controllers, Swagger)
- `Models/Book.cs`: the Book model
- `Controllers/BooksController.cs`: the five endpoints plus search
