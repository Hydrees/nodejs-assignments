# What is Error Handling

**Error handling** is the process of detecting and managing errors in a program so that it does not crash unexpectedly. Instead of letting the program fail, error handling catches the problem and provides a way to respond gracefully.

# Example

app.use((err, req, res, next) => {
console.error(err.stack);
res.status(500).json({ error: "Something went wrong!" });
});
