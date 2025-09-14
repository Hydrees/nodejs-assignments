## Best Practices when Setting up Express.js

1. **Use Middleware for Parsing**
   const express = require("express");
   const app = express();

app.use(express.json()); // Parse JSON requests

2. **Organize Routes**

Instead of putting everything in app.js, split routes into files:

routes/user.js

const express = require("express");
const router = express.Router();

router.get("/", (req, res) => res.send("Get all users"));
router.post("/", (req, res) => res.send("Create user"));

module.exports = router;

server.js

const express = require("express");
const userRoutes = require("./routes/user");

const app = express();
app.use("/users", userRoutes);

app.listen(3000, () => console.log("Server running..."));

3. **Handle Errors with Middleware**
   // Error handling middleware
   app.use((err, req, res, next) => {
   console.error(err.stack);
   res.status(500).send({ error: "Something went wrong!" });
   });
