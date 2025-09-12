# URL Shortener with Authentication (SESSION BASED)

# This is stateful authentication

A simple URL shortener web application built with Node.js, Express, MongoDB, and EJS.  

Users can **sign up, log in, and create short URLs**. 
**Each user can only view and manage their own URLs.**

## Features

- User authentication (signup, login, session management)
- Shorten long URLs
- View analytics for each short URL (click history)
- Only logged-in users can create and view their URLs
- Secure password handling

## Tech Stack

- Node.js
- Express.js
- MongoDB (Mongoose)
- EJS (templating)
- shortid (for generating short URLs)

## Getting Started

1. **Clone the repository:**
   ```sh
   git clone https://github.com/yourusername/url-shortener-auth.git
   cd url-shortener-auth
   ```

2. **Install dependencies:**
   ```sh
   npm install
   ```

3. **Set up MongoDB:**
   - Make sure MongoDB is running locally or update the connection string in `connect.js`.

4. **Start the server:**
   ```sh
   node index.js
   ```

5. **Open in browser:**
   - Visit [http://localhost:3000](http://localhost:3000)

## Folder Structure

- `controllers/` — Route handlers for user and URL logic
- `middlewares/` — Authentication middleware
- `models/` — Mongoose models for User and URL
- `routes/` — Route definitions
- `service/` — Auth service logic
- `views/` — EJS templates for frontend

## Usage

- Sign up for a new account
- Log in
- Create new short URLs
- View your URLs and their analytics

## License

MIT
