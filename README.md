# 🛒 Orders Platform GraphQL REST Backend

A backend application built with Node.js, Express, GraphQL, and PostgreSQL for managing products, orders, and customer interactions through a flexible API architecture.

---

## 🚀 Features

✅ GraphQL API

✅ REST API Support

✅ PostgreSQL Database Integration

✅ Product Management

✅ Order Processing

✅ Customer Management

✅ Query & Mutation Operations

✅ Relational Data Modeling

✅ Input Validation

✅ API Playground (GraphiQL)

✅ Error Handling

✅ Scalable Express Architecture

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|--------|
| Node.js | Runtime Environment |
| Express.js | Backend Framework |
| GraphQL | API Layer |
| PostgreSQL | Database |
| pg | PostgreSQL Driver |
| Join Monster | Query Optimization |
| JavaScript | Application Logic |

---

## 📂 Project Structure

```text
Orders-Platform-GraphQL-REST-Backend
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/pushpakrai/Orders-Platform-GraphQL-REST-Backend.git

cd Orders-Platform-GraphQL-REST-Backend
```

Install dependencies:

```bash
npm install
```

---

## 🗄️ Database Configuration

Update PostgreSQL credentials inside `server.js`:

```javascript
const client = new Client({
  host: "localhost",
  user: "postgres",
  password: "your_password",
  database: "your_database"
});
```

---

## ▶️ Run the Application

```bash
node server.js
```

Server starts at:

```text
http://localhost:4000/api
```

---

## 🔍 Sample GraphQL Query

```graphql
{
  players {
    id
    first_name
    last_name
  }
}
```

---

## ✏️ Sample Mutation

```graphql
mutation {
  player(
    first_name: "John"
    last_name: "Doe"
    team_id: 1
  ) {
    id
    first_name
    last_name
  }
}
```

---

## 🌟 Highlights

- Built using GraphQL and Express.js
- Connected with PostgreSQL database
- Supports queries and mutations
- Handles relational data efficiently
- Includes GraphiQL for API testing
- Designed for scalable backend development

---

## 👨‍💻 Author

**Pushpak Rai**

🔗 GitHub: https://github.com/pushpakrai

---

## 📄 License

MIT License
