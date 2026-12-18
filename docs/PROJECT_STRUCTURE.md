\# Project Structure



\## Overview



The Student Management System is a full-stack application designed to manage student information and academic results.



The project is organized into separate frontend and backend applications using a workspace-based structure.



\## Main Directories



\### apps/client



Contains the frontend application.



Main technologies:

\- React

\- TypeScript

\- Vite

\- Tailwind CSS



\### apps/server



Contains the backend application.



Main technologies:

\- Node.js

\- Express.js

\- TypeScript

\- Sequelize ORM

\- MariaDB



\## Backend Organization



The server source code is divided into the following directories:



\- `config`: Application configuration.

\- `controllers`: Handles application requests and responses.

\- `db`: Database connection setup.

\- `models`: Defines database models.

\- `routes`: Defines API endpoints.



\## Frontend Organization



The client application contains:



\- `src`: Main application source code.

\- `components`: Reusable UI components.

\- `public`: Static assets and images.



\## Root Files



\- `package.json`: Defines project workspaces and root package configuration.

\- `package-lock.json`: Stores npm dependency information.

\- `.gitignore`: Specifies files excluded from Git tracking.

\- `README.md`: Contains the main project documentation.

