# Solink Backend Wiki

This is the backend service of the **Solink** project.  
It is built with **Express.js** and uses **JavaScript** to handle business logic, routing, and API requests.

The database used is **PostgreSQL**.

---
## 🏁 Getting Started
Before running the backend, make sure you have all the dependencies installed as listed in the `package.json` file.
```bash
npm install
```
Once the installation is complete, you can start the server with:
```bash
node index.js
```
After starting, the backend will be available at:

👉 http://localhost:3000/

❗Note: You might encounter errors in the terminal or browser DevTools if the required .env file is missing or incomplete.

## ⚙️ Environment Variables (.env)

Create a `.env` file in the project root with the following structure:

```bash
DOMAIN=http://localhost:5173

DB_HOST=your_database_host
DB_PORT=your_database_port
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_DATABASE=your_database_name

GOOGLE_SAFE_BROWSING_URL=your_google_api_url
GOOGLE_SAFE_CLIENT_ID=your_google_api_client_id
```
🔍 Explanation of variables:
- `DOMAIN`: The URL of the frontend application.
- `DB_HOST`: The host address of your PostgreSQL server.
- `DB_PORT`: The port on which PostgreSQL is running (default: 5432).
- `DB_USER`: The username for accessing the database.
- `DB_PASSWORD`: The password for the database user.
- `DB_DATABASE`: The name of your PostgreSQL database.
- `GOOGLE_SAFE_BROWSING_URL`: API URL for Google's Safe Browsing service.
- `GOOGLE_SAFE_CLIENT_ID`: Client ID for the Safe Browsing API.
