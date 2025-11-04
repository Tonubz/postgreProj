# Node.js API with PostgreSQL

A RESTful API built with Node.js, Express, and PostgreSQL.

## Features

- User CRUD operations (Create, Read, Update, Delete)
- PostgreSQL database integration
- Express.js server
- CORS enabled
- Error handling middleware

## Prerequisites

- Node.js (v14 or higher)
- PostgreSQL database
- npm or yarn

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd node-api-postgres
```

2. Install dependencies:
```bash
npm install
```

3. Set up your PostgreSQL database:
   - Create a database named `api`
   - Update the database credentials in `queries.js`

4. Run the application:
```bash
node index.js
```

The API will be available at `http://localhost:3000`

## API Endpoints

- `GET /` - API information
- `GET /users` - Get all users
- `GET /users/:id` - Get user by ID
- `POST /users` - Create a new user
- `PUT /users/:id` - Update a user
- `DELETE /users/:id` - Delete a user

## Database Setup

Make sure you have a PostgreSQL database running with a `users` table. The table should have at least:
- `id` (integer, primary key)
- `name` (string)
- `email` (string)

## License

ISC

