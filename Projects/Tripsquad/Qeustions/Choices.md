### Why Raw SQL Instead of an ORM?

"I prefer raw SQL because it gives me **more control over database queries**, better visibility into what's actually executed, and flexibility to write optimized queries.

It also avoids the additional abstraction and overhead of an ORM.

For my project, the queries are manageable, so raw SQL keeps the data access layer simple, predictable, and efficient.

However, I'm not against ORMs. I'd choose one if the project benefits from its features, such as automatic relationship handling and reduced boilerplate."

## How Do You Handle SQL Injection?

"I prevent SQL injection by using **parameterized queries (prepared statements)** instead of directly concatenating user input into SQL queries.

For example, in Go, I use `$1`, `$2` placeholders and pass values separately as arguments.

This ensures user input is treated as data, not executable SQL.

I also validate user inputs and avoid dynamically building SQL queries using untrusted input."