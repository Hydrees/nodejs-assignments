# Difference between MySQL and MongoDB (with Express.js Examples)

**MySQL**
MySQL is a relational database (SQL-based).
Data is stored in tables with rows and columns.
You must define a schema before inserting data.

## Example (using mysql2)

const express = require("express");
const mysql = require("mysql2");

const app = express();
app.use(express.json());

// Connect to MySQL
const db = mysql.createConnection({
host: "localhost",
user: "root",
password: "password",
database: "testdb"
});

// Insert user into MySQL
app.post("/mysql-user", (req, res) => {
const { name, email } = req.body;
db.query("INSERT INTO users (name, email) VALUES (?, ?)", [name, email], (err, result) => {
if (err) return res.status(500).send(err);
res.send("User added to MySQL!");
});
});

app.listen(3000, () => console.log("Server running on port 3000"));

**MongoDB**

MongoDB is a NoSQL database.
Data is stored in collections as JSON-like documents.
Flexible schema (no need to define columns strictly).

## Example (using mongoose)

const express = require("express");
const mongoose = require("mongoose");

const app = express();
app.use(express.json());

// Connect to MongoDB
mongoose.connect("mongodb://localhost:27017/testdb");

// Define schema & model
const UserSchema = new mongoose.Schema({
name: String,
email: String
});
const User = mongoose.model("User", UserSchema);

// Insert user into MongoDB

app.post("/mongo-user", async (req, res) => {
try {
const { name, email } = req.body;
const user = new User({ name, email });
await user.save();
res.send("User added to MongoDB!");
} catch (err) {
res.status(500).send(err);
}
});

app.listen(3000, () => console.log("MongoDB server running on port 3000"));
