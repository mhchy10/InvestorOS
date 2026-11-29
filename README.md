InvestorOS

Stock Market Research & Investment Simulation Platform

InvestorOS is a full-stack web application developed to bring essential investment research and portfolio management tools together in one platform.

Built using HTML, CSS, vanilla JavaScript, Node.js, Express.js, and MySQL, the platform combines stock market exploration, financial research, portfolio tracking, paper trading, and investment journaling through an interactive dashboard.

The project demonstrates practical implementation of full-stack web development, REST-style API communication, relational database management, authentication, and financial application workflows.

---

Key Features

Module| Description
Market Dashboard| Explore listed stocks, market prices, and price movements through an interactive dashboard.
Market Research| Examine company fundamentals, financial indicators, and valuation metrics.
Stock Comparison| Compare selected companies using financial metrics.
Price Charts| Explore illustrative historical stock price movements through interactive charts.
Watchlist Management| Save and monitor stocks of interest.
Portfolio Management| Track holdings, available cash, transactions, and portfolio performance.
Paper Trading| Simulate stock purchases and sales using virtual capital without executing real market orders.
Investment Journal| Maintain investment notes and research observations.
User Authentication| Register, log in, and manage authenticated sessions.
Feedback System| Submit ratings, suggestions, and application feedback.
Settings & About| Access application preferences and project information.

Technology Stack

Technology| Purpose
HTML5| Application structure
CSS3| Styling and responsive layouts
JavaScript| Frontend functionality and application interactions
Node.js| Backend runtime environment
Express.js| Server-side application and API development
MySQL| Relational database management
mysql2| MySQL connectivity and database queries
bcryptjs| Password hashing
express-session| Session-based authentication
dotenv| Environment variable management

System Architecture

InvestorOS follows a client-server architecture with a relational database.

              USER
                |
                v
       FRONTEND APPLICATION
         HTML / CSS / JS
                |
          HTTP Requests
                |
                v
        NODE.JS + EXPRESS
         Backend Server
                |
          MySQL Queries
                |
                v
          MYSQL DATABASE
                |
        Application Data

Frontend

- Renders the application interface and dashboard.
- Handles user interactions and client-side functionality.
- Communicates with backend API endpoints.

Backend

- Processes HTTP requests and application logic.
- Handles authentication and session management.
- Validates paper trading operations.
- Communicates with the MySQL database.

Database

- Stores user accounts and application records.
- Maintains stock, watchlist, portfolio, and transaction data.
- Supports database-backed application functionality.

Getting Started

Follow these instructions to run InvestorOS locally.

Prerequisites

Install the following:

- "Node.js" (https://nodejs.org/)
- "MySQL" (https://www.mysql.com/)
- Git (recommended)

Installation

1. Clone the repository

git clone https://github.com/mhchy10/InvestorOS.git
cd InvestorOS

2. Install dependencies

npm install

3. Configure environment variables

Create a ".env" file in the project root.

Configure the database connection credentials and session secret according to the application's server configuration.

Never commit ".env" files or expose database credentials and session secrets.

4. Configure the database

- Create the MySQL database.
- Set up the required tables and relationships using the project's database schema.
- Ensure the database configuration matches your local MySQL setup.

5. Start the server

node server.js

6. Open the application

Visit:

http://localhost:3000

The application should now be accessible locally.

Backend API

The Express backend exposes API endpoints for application functionality.

Endpoint| Purpose
"/api/health"| Check server availability
"/api/stocks"| Retrieve stock information
"/api/portfolio"| Access portfolio information
"/api/trades"| Access paper trading records

Data & Project Limitations

InvestorOS is an educational investment simulation project.

- Simulated Market Data: Stock prices are illustrative and are not verified live market quotes.
- Historical Data: Historical price movements are simulated for demonstration purposes.
- Sample Fundamentals: Financial research and valuation metrics are illustrative and should not be treated as verified financial statements.
- Paper Trading: Transactions use virtual capital and do not interact with real stock exchanges.
- Investment Disclaimer: InvestorOS does not provide financial advice or execute real investments.

The platform is designed to demonstrate investment-related application workflows rather than provide production-grade financial market data.

Security

Security-related implementation includes:

- Password hashing using "bcryptjs".
- Session-based authentication using "express-session".
- Environment-based configuration for sensitive credentials.
- Server-side validation for application operations.

For production deployment, additional measures such as persistent session storage, secure cookie configuration, HTTPS, and appropriate database access controls should be implemented.

Project Objective

InvestorOS was developed as a university project to explore the practical application of full-stack web development in the financial technology domain.

The project brings together frontend development, backend programming, database integration, authentication, and interactive financial tools into a single application.

It represents an early exploration of building technology-driven investment research and simulation systems.

Contributors

Developed as a collaborative university project.

Add the project contributors and their GitHub profiles here.

License

This project is licensed under the "MIT License" (LICENSE).

Copyright © 2026 InvestorOS contributors.