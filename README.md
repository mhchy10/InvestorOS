# InvestorOS

Stock market research and investment simulation platform.

[Live application](https://investoros.onrender.com)

---

## Overview

InvestorOS is a full-stack web application that combines stock market research, portfolio management, and paper trading in one platform. Users can explore stocks, research companies, manage portfolios, simulate trades, and keep an investment journal.

It is built with HTML, CSS, JavaScript, Node.js, Express.js, and MySQL, and covers frontend development, backend programming, database management, API communication, and user authentication.

## Features

| Feature | Description |
|---|---|
| Market Dashboard | Explore stocks, market prices, and price movements |
| Market Research | Examine company fundamentals and valuation metrics |
| Stock Comparison | Compare companies using financial indicators |
| Price Charts | View illustrative historical price movements |
| Watchlists | Save and monitor selected stocks |
| Portfolio Management | Track holdings, available cash, and transactions |
| Paper Trading | Simulate buying and selling with virtual capital |
| Investment Journal | Record ideas, notes, and research observations |
| User Authentication | Register, log in, and manage sessions |
| Feedback System | Submit ratings, suggestions, and feedback |
| Settings and About | Application preferences and project information |

## Technology Stack

| Category | Technologies | Purpose |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | Interface, styling, and client-side logic |
| Runtime | Node.js | Server-side JavaScript execution |
| Backend | Express.js | Server and API handling |
| Database | MySQL | Relational data storage |
| DB Connectivity | mysql2 | Connects Node.js to MySQL |
| Authentication | bcryptjs, express-session | Password hashing and session management |
| Configuration | dotenv | Environment variable management |

## Architecture

InvestorOS follows a client-server architecture with three layers.

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | HTML, CSS, JavaScript | Interface, user interaction, and HTTP requests to the backend |
| Application | Node.js, Express.js | API routes, business logic, authentication, sessions, and database operations |
| Data | MySQL | Users, watchlists, portfolios, transactions, and feedback |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- [MySQL](https://www.mysql.com/)
- [Git](https://git-scm.com/) (recommended)

### Installation

1. Clone the repository.

   ```bash
   git clone https://github.com/mhchy10/InvestorOS.git
   cd InvestorOS
   ```

2. Install dependencies.

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root with your database credentials and a session secret. The variable names must match what `server.js` reads. For example:

   ```env
   DB_HOST=localhost
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_NAME=your_database
   SESSION_SECRET=your_secret
   ```

   Never commit the `.env` file.

4. Create the MySQL database and set up the tables using the project's schema. Make sure the settings match your local MySQL setup.

5. Start the server.

   ```bash
   node server.js
   ```

6. Open `http://localhost:3000` in your browser.

## Data and Limitations

InvestorOS is an educational project.

| Area | Note |
|---|---|
| Market data | Prices are illustrative, not verified live quotes |
| Historical data | Price movements are simulated for demonstration |
| Fundamentals | Sample metrics are illustrative, not verified financial statements |
| Paper trading | Uses virtual capital; no real orders are executed |
| Disclaimer | Not financial advice; no real investments are made |

## Security

| Mechanism | Implementation |
|---|---|
| Password hashing | bcryptjs |
| Authentication | Session-based, using express-session |
| Configuration | Credentials kept in environment variables |
| Backend logic | Application operations handled server-side |

For production use, add HTTPS, secure cookie settings, persistent session storage, and appropriate database access controls.

## Project Objective

InvestorOS was built as a collaborative university project to explore full-stack web development in the financial technology domain. It combines frontend engineering, backend development, relational database integration, authentication, and interactive financial tools in one platform.

## Contributors

| Name | GitHub |
|---|---|
| mhchy10 | [@mhchy10](https://github.com/mhchy10) |

## License

Licensed under the MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026 InvestorOS contributors.
