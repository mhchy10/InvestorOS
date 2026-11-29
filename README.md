InvestorOS

Stock Market Research and Investment Simulation Platform

<p align="center">
  <a href="https://investoros.onrender.com"><strong>View Live Application</strong></a>
</p>

---

Overview

InvestorOS is a full-stack web application developed to bring essential stock market research, portfolio management, and investment simulation tools together in a unified platform.

Built using HTML, CSS, JavaScript, Node.js, Express.js, and MySQL, the application provides an interactive environment for exploring stocks, researching companies, managing portfolios, simulating trades, and maintaining investment journals.

The project demonstrates the practical application of frontend development, backend programming, database management, API communication, and user authentication.

Features

Feature| Description
Market Dashboard| Explore stocks, market prices, and price movements.
Market Research| Examine company fundamentals and valuation metrics.
Stock Comparison| Compare companies using financial indicators.
Price Charts| Visualize illustrative historical stock price movements.
Watchlists| Save and monitor selected stocks.
Portfolio Management| Track holdings, available cash, and transactions.
Paper Trading| Simulate stock purchases and sales using virtual capital.
Investment Journal| Record investment ideas, notes, and research observations.
User Authentication| Register, log in, and manage authenticated sessions.
Feedback System| Submit ratings, suggestions, and feedback.
Settings and About| Access application preferences and project information.

Technology Stack

Category| Technologies| Purpose
Frontend| HTML5, CSS3, JavaScript| Interface, styling, and client-side functionality
Runtime| Node.js| Server-side JavaScript execution
Backend| Express.js| Server development and API handling
Database| MySQL| Relational data storage and management
Database Connectivity| mysql2| Communication between Node.js and MySQL
Authentication| bcryptjs, express-session| Password hashing and session management
Configuration| dotenv| Environment variable management

System Architecture

InvestorOS uses a client-server architecture consisting of three primary layers.

1. Presentation Layer — Frontend

Built with HTML, CSS, and JavaScript. It provides the application interface, handles user interactions, and communicates with the backend through HTTP requests.

2. Application Layer — Backend

Powered by Node.js and Express.js. It handles API requests, application logic, authentication, session management, and database operations.

3. Data Layer — Database

MySQL manages persistent application records, including user accounts, watchlists, portfolio information, transactions, and feedback.

These layers work together to provide the application's research, portfolio management, and paper trading functionality.

Getting Started

Prerequisites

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

Create a ".env" file in the project root and configure the required database connection credentials and session secret according to the application's server configuration.

Keep sensitive credentials private and never commit the ".env" file.

4. Configure the database

- Create the required MySQL database.
- Set up the necessary tables using the project's database schema.
- Verify that the database configuration matches your local MySQL setup.

5. Start the application

node server.js

6. Access the application

Open the following address in your browser:

http://localhost:3000

The application should now be accessible locally, provided the database and environment variables are configured correctly.

Data and Limitations

InvestorOS is an educational investment research and simulation project.

- Market Data: Stock prices are illustrative and are not verified live market quotes.
- Historical Data: Price movements are simulated for demonstration purposes.
- Financial Fundamentals: Sample financial metrics are illustrative and should not be treated as verified financial statements.
- Paper Trading: Transactions use virtual capital and do not execute real stock market orders.
- Investment Disclaimer: The platform does not provide financial advice or execute real investments.

Security

The application incorporates the following security-related mechanisms:

- Password hashing using bcryptjs.
- Session-based authentication using express-session.
- Environment-based configuration for sensitive credentials.
- Backend handling of application operations.

Additional production security measures include HTTPS, secure cookie configuration, persistent session storage, and appropriate database access controls.

Project Objective

InvestorOS was developed as a collaborative university project to explore the practical application of full-stack web development in the financial technology domain.

It brings together frontend engineering, backend development, relational database integration, authentication, and interactive financial tools into a unified investment platform.

The project represents an early exploration of building technology-driven investment research and simulation systems.

Contributors

Developed as a collaborative university project.

Add contributor names and their GitHub profiles here.

License

This project is licensed under the "MIT License" (LICENSE).

Copyright (c) 2026 InvestorOS contributors.
