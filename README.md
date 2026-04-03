Express.js CRUD API

A simple RESTful API built with Node.js and Express.js for performing CRUD (Create, Read, Update, Delete) operations using an in-memory array.

Features
Create, Read, Update, Delete users
JSON-based requests and responses
No database required
Installation
Clone the repository:
git clone <repository-url>
Navigate to the project folder:
cd <project-folder>
Install dependencies:
npm install
Running the Server
node index.js

Or for development:

npx nodemon index.js

Server runs at: http://localhost:3000

API Endpoints
GET /users → Get all users
GET /users/:id → Get a user by ID
POST /users → Create a new user
PUT /users/:id → Update a user
DELETE /users/:id → Delete a user


