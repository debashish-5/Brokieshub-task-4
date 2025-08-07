#  Flask REST API - User Management

This project is a simple REST API built using **Flask**. It lets you perform **CRUD operations** (Create, Read, Update, Delete) on in-memory user data.

---

##  Features

-  `GET /` → Welcome route
-  `GET /users` → Get all users
-  `GET /users/<id>` → Get specific user by ID
-  `POST /users` → Add a new user
-  `PUT /users/<id>` → Update existing user
-  `DELETE /users/<id>` → Delete a user

---

## Getting Started

###  Requirements

- Python 3.x
- Flask

###  Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/debashish-5/Brokieshub-task-4.git
   cd your-repo-name
   ```

2. Install Flask:
   ```bash
   pip install flask
   ```

3. Run the app:
   ```bash
   python app.py
   ```

4. Visit:
   ```
   http://localhost:5000
   ```

---

## Sample API Usage (via Postman)

### Add a user
- **POST** `/users`
- **Body (JSON):**
```json
{
  "id": "1",
  "name": "Debashish"
}
```

###  Get all users
- **GET** `/users`

###  Get a user by ID
- **GET** `/users/1`

### Update a user
- **PUT** `/users/1`
- **Body (JSON):**
```json
{
  "name": "Debashish Parida"
}
```

### Delete a user
- **DELETE** `/users/1`

---

## Concepts Used

- Flask routing (`@app.route`)
- REST API (GET, POST, PUT, DELETE)
- JSON request handling (`request.get_json`)
- JSON response (`jsonify`)

---

## Author

Made with ❤️ by **Debashish Parida**

---

## 📄 License

This project is open source and free to use.
