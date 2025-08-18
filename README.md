# Go JWT Authentication Example

This project demonstrates a simple **JWT (JSON Web Token)** authentication setup in **Go** using two components:

- **Server** → validates JWT and protects a route.
- **Client** → generates a JWT, sends it to the server, and fetches protected data.

---

##

First run server : go run main.go, which is running on port 9000,
then run client : go run main.go ,which is running on port 9001,
open localhost:9001 in browser
