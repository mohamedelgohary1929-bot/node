#  Library Book Reservation System

A library book reservation management system - a Node.js/Express application that provides an API for reserving and deleting books from a database.

---

## 🔧 **Fixes Applied**

###  1. **Fixed Delete Function - `findByIdAndRemove` → `findByIdAndDelete`**
**Problem:** 
- The old `findByIdAndRemove()` method doesn't work in modern Mongoose versions (9.x+)
- Was throwing error: `Book.findByIdAndRemove is not a function`

**Solution:**
- Replaced `findByIdAndRemove()` with `findByIdAndDelete()` 
- The new function is compatible with Mongoose 9.2.1

**Applied File:** [controllers/bookController.js](controllers/bookController.js#L46)

```javascript
//  Old (doesn't work)
const deletedBook = await Book.findByIdAndRemove(id);

//  New (works correctly)
const deletedBook = await Book.findByIdAndDelete(id);
```

---

##  **Core Features**

###  **Routes (Endpoints)**

#### 1️ **Reserve Books** `POST /api/books/reserve`
Reserve multiple books in a single operation

**Request:**
```json
{
  "bookIds": ["book_id_1", "book_id_2", "book_id_3"]
}
```

**Response (Success - 200):**
```json
{
  "success": true,
  "msg": "Books reserved successfully",
  "count": 3
}
```

**Response (Error - 400):**
```json
{
  "success": false,
  "msg": "No book IDs provided"
}
```

#### 2️ **Delete Book** `DELETE /api/books/:id`
Delete a specific book from the database

**Request:**
```
DELETE /api/books/699f4e72d9728c988b96dac2
```

**Response (Success - 200):**
```json
{
  "success": true,
  "msg": "Book deleted"
}
```

**Response (Error - 404):**
```json
{
  "success": false,
  "msg": "Book not found"
}
```

---

##  **Data Model (Schema)**

### Book Model
```javascript
{
  _id: ObjectId,
  title: String (required),
  author: String (required),
  isAvailable: Boolean (default: true),
  addedAt: Date (date added)
}
```

**Example of a book in the database:**
```json
{
  "_id": "699f4e72d9728c988b96dac2",
  "title": "Harry Potter",
  "author": "J.K. Rowling",
  "isAvailable": false,
  "addedAt": "2026-02-25T10:30:00.000Z"
}
```

---

##  **Project Structure**

```
Library-Book-Reservation---debugging/
│
├── app.js                 # Main application file
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── README.md              # This file
│
├── models/
│   └── Book.js           # Database model
│
├── controllers/
│   └── bookController.js # Business logic
│
├── routes/
│   └── bookRoutes.js     # Route definitions
│
└── tests/
    └── test-endpoints.js # Comprehensive tests
```

---

##  **Installation & Setup**

### Requirements
- Node.js >= 14.x
- MongoDB (local or remote)

### Installation Steps

1. **Clone the project directory**
```bash
cd Library-Book-Reservation---debugging
```

2. **Install dependencies**
```bash
npm install
```

3. **Create .env file**
```env
PORT=8000
DB_URL=mongodb://localhost:27017/myapp
```

4. **Run the server**
```bash
node app.js
```

Server will run on: `http://localhost:8000`

---

##  **Testing**

### Run Full Test Suite
```bash
node test-endpoints.js
```

**What the test file covers:**
-  Create 3 books
-  Reserve 2 books
-  Verify status update
-  Delete a book
-  Verify deletion
-  Test 404 error (delete non-existent book)

### Testing with Postman

#### Test 1: Reserve Books
```
POST http://localhost:8000/api/books/reserve
Content-Type: application/json

{
  "bookIds": ["id1", "id2"]
}
```

#### Test 2: Delete Book
```
DELETE http://localhost:8000/api/books/{book_id}
```

---

##  **Dependencies**

| Package | Version | Description |
|---------|----------|-------------|
| express | ^5.2.1 | Web framework |
| mongoose | ^9.2.1 | MongoDB ORM |
| dotenv | ^17.3.1 | Environment variables |
| axios | ^1.13.5 | HTTP request library (for testing) |

---

##  **Improvements & Features**

###  Enhancements
1. **Comprehensive Error Handling** - Clear and informative error messages
2. **Input Validation (Validation)** - Validates user inputs
3. **Uniform JSON Responses** - All responses formatted with `success` and `msg` fields
4. **Complete Documentation** - Full README with examples

###  Current Status
-  All routes working correctly
-  Database connected
-  Error handling is robust
-  All tests passing

---

##  **Development Notes**

### Recommended Future Additions
- [ ] Add `GET /api/books` endpoint - Get all books list
- [ ] Add `GET /api/books/:id` endpoint - Get specific book
- [ ] Add `PUT /api/books/:id` endpoint - Update book information
- [ ] Implement Authentication system
- [ ] Implement Authorization/Permissions system
- [ ] Add Logging system
- [ ] Add Mocha/Chai tests

### File Updates
- Mongoose database driver `^9.2.1` compatible with modern versions
- Update project name in package.json from `task-manager-api` to `library-book-reservation`

---

##  **Common Error Handling**

### Error: "Database connection failed"
```
Solution: Ensure MongoDB is running on port 27017
or update DB_URL in .env file
```

### Error: "Book.findByIdAndRemove is not a function"
```
Solution: Fixed - using findByIdAndDelete instead
Current Version:  Fixed
```

### Error: "No book IDs provided"
```
Solution: Ensure bookIds is sent as a non-empty array
Correct example: { "bookIds": ["id1", "id2"] }
```

---

##  **Support & Help**

### For more information:
1. Check the `.env` file - verify all variables
2. Run the test file: `node test-endpoints.js`
3. Check console logs for detailed error messages

---

##  **License**

This project is open source and available for free use.

---

**Last Updated:** February 25, 2026 ✓
**Status:**  Production Ready
