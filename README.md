# School API

A small REST API for managing schools. Add a school with its location, then fetch the list **sorted by distance from any point** (nearest first).

Built with Node.js, Express and MySQL.

## Features

- `POST /addSchool` adds a school with name, address and coordinates, with input validation.
- `GET /listSchools` returns all schools sorted by distance from the user's coordinates, with a `distance` field in kilometres.
- Distance is calculated with the Haversine formula (great-circle distance).
- Parameterised SQL queries, which protect against SQL injection.

## Tech stack

Node.js, Express 5, MySQL (`mysql2`), dotenv, CORS

## Project structure

```
app.js                          Express server setup
routes/schoolRoutes.js          Route definitions
controllers/schoolController.js Request handling and validation
config/db.js                    MySQL connection
utils/distance.js               Haversine distance helper
MYSQL                           Database and table SQL
```

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Create the database** by running the SQL in the [`MYSQL`](MYSQL) file:
   ```sql
   CREATE DATABASE schoolDB;
   USE schoolDB;
   CREATE TABLE schools (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(255) NOT NULL,
       address VARCHAR(255) NOT NULL,
       latitude FLOAT NOT NULL,
       longitude FLOAT NOT NULL
   );
   ```

3. **Create a `.env` file** in the project root:
   ```
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=schoolDB
   PORT=5000
   ```

4. **Start the server**
   ```bash
   node app.js
   # or, with auto-reload: npx nodemon app.js
   ```

The API runs at http://localhost:5000.

## API reference

### Add a school

`POST /addSchool`

```json
{
  "name": "Delhi Public School",
  "address": "Mathura Road, New Delhi",
  "latitude": 28.5672,
  "longitude": 77.2100
}
```

Response `201`:

```json
{ "message": "School added successfully", "id": 1 }
```

Errors: `400` if a field is missing or the coordinates are not numbers.

### List schools by proximity

`GET /listSchools?latitude=28.6139&longitude=77.2090`

Response `200` (nearest first):

```json
[
  {
    "id": 1,
    "name": "Delhi Public School",
    "address": "Mathura Road, New Delhi",
    "latitude": 28.5672,
    "longitude": 77.21,
    "distance": 5.1
  }
]
```

Errors: `400` if `latitude` or `longitude` is missing.

## Possible improvements

- Filter by radius and paginate results
- Use a connection pool and move sorting into SQL
- Add tests and a Postman collection
