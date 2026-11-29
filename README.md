# Cloud Service Catalog

## Project Description
A Node.js web application built using Express.js that provides a Cloud Service Catalog interface and two JSON API endpoints.

## Developer Details
- **Name:** Vaishnavi G
- **Roll Number:** 2648066

## Technologies Used
- Node.js
- Express.js
- HTML and CSS
- Git and GitHub
- Vercel

## API Endpoints
1. `/api/services` – Returns details of four cloud services.
2. `/api/status` – Returns system health information.

## Port Configuration: Local vs Production

The application uses port 8080 when it runs locally because the server defines 8080 as its fallback port. This makes the project easy to start and test on a developer's computer using npm start and http://localhost:8080. When the application is deployed on Vercel, the platform provides a port through the PORT environment variable. The server reads that value first, so it listens on the port assigned by Vercel instead of forcing port 8080. This allows the same Express application to work in both environments. The expression process.env.PORT || 8080 uses the cloud-provided port when available and 8080 otherwise, as needed.

## Deployment
- **GitHub Repository:** https://github.com/Vaish-naviG/cloud-catalog
-  **Live Website (Vercel):** https://cloud-catalog-git-main-vaishnavi-86d8.vercel.app/
- **Platform:** Vercel
