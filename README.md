InvestorOS

Stock Market Research & Investment Simulation Platform

<p align="center">
  A web-based platform for stock research, portfolio management, and investment simulation.
</p><p align="center">
  <a href="https://investoros.onrender.com"><strong> Live Application</strong></a>
  &nbsp; • &nbsp;
  <a href="https://github.com/mhchy10/InvestorOS"><strong>GitHub Repository</strong></a>
</p>---

Overview

InvestorOS is a full-stack web application developed to bring essential investment research and portfolio management tools together in one platform.

Built using HTML, CSS, JavaScript, Node.js, Express.js, and MySQL, it combines stock market exploration, financial research, portfolio tracking, paper trading, and investment journaling through an interactive interface.

The project demonstrates practical implementation of frontend development, backend programming, REST-style API communication, relational database management, and user authentication.

Features

Market & Research

- Market Dashboard — Explore stocks, market prices, and price movements.
- Market Research — Examine company fundamentals and valuation metrics.
- Stock Comparison — Compare selected companies using financial indicators.
- Price Charts — Visualize illustrative historical stock price movements.

Portfolio & Investment

- Watchlists — Save and monitor stocks of interest.
- Portfolio Management — Track holdings, available cash, and transactions.
- Paper Trading — Simulate stock purchases and sales using virtual capital.
- Investment Journal — Record investment ideas, notes, and research observations.

Account & Application

- User Authentication — Register, log in, and manage authenticated sessions.
- Feedback System — Submit ratings, suggestions, and feedback.
- Settings & About — Access application preferences and project information.

Technology Stack

Frontend

- HTML5 — Application structure
- CSS3 — Styling and responsive layouts
- JavaScript — Application functionality and interactions

Backend

- Node.js — JavaScript runtime environment
- Express.js — Server-side application and API development

Database

- MySQL — Relational database management
- mysql2 — Database connectivity

Authentication & Configuration

- bcryptjs — Password hashing
- express-session — Session-based authentication
- dotenv — Environment variable management

System Architecture

InvestorOS follows a client-server architecture supported by a relational database.

       USER
         |
         v
  FRONTEND APPLICATION
     HTML / CSS / JS
         |
    HTTP Requests
         |
         v
   EXPRESS.JS SERVER
       Node.js
         |
    Database Queries
         |
         v
    MYSQL DATABASE

Frontend

- Renders the user interface and application dashboard.
- Handles user interactions and client-side functionality.
- Communicates with backend API endpoints.

Backend

- Processes HTTP requests and application logic.
- Handles authentication and session management.
- Processes application operations and database requests.

Database

- Stores user accounts and application records.
- Maintains relevant watchlist, portfolio, transaction, and feedback data.

Getting Started

Run InvestorOS locally using the following instructions.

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

Create a ".env" file in the project root.

Configure the required database connection credentials and session secret according to the application's server configuration.

Do not commit ".env" files or expose sensitive credentials.

4. Configure the database

- Create the required MySQL database.
- Set up the necessary tables using the project's database schema.
- Ensure the database configuration matches your local MySQL setup.

5. Start the server

node server.js

6. Access the application

Open your browser and visit:

http://localhost:3000

The application should now be accessible locally, provided the database and environment variables are configured correctly.

Data & Limitations

InvestorOS is an educational investment research and simulation project.

- Market Data: Stock prices are illustrative and are not verified live market quotes.
- Historical Data: Price movements are simulated for demonstration purposes.
- Financial Fundamentals: Sample financial metrics are illustrative and should not be treated as verified financial statements.
- Paper Trading: Transactions use virtual capital and do not execute real stock market orders.
- Investment Disclaimer: The platform does not provide financial advice or execute real investments.

Security

Security-related implementation includes:

- Password hashing using "bcryptjs".
- Session-based authentication using "express-session".
- Environment variables for sensitive configuration.
- Backend handling of application operations.

Production deployments should also consider HTTPS, secure cookie configuration, persistent session storage, and appropriate database access controls.

Project Objective

InvestorOS was developed as a collaborative university project to explore the practical application of full-stack web development in the financial technology domain.

The project brings together frontend engineering, backend development, database integration, authentication, and interactive financial tools into a unified investment platform.

It represents an early exploration of building technology-driven investment research and simulation systems.

Contributors

Developed as a collaborative university project.

Add contributor names and their GitHub profiles here.

License

This project is licensed under the "MIT License" (LICENSE).

Copyright © 2026 InvestorOS contributors.