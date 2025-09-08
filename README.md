1. Create a React app (CRA) project and replace the src and public contents with the files above.
2. npm install to install dependencies (@mui/material, @mui/icons-material, react-router-dom, etc.).
3. npm start — ensure the dev server runs on http://localhost:3000.

Notes & Considerations:
- *Logging middleware*: All logging in the app uses src/middleware/loggingMiddleware.js. You must not use console.log anywhere.
- *Shortcode uniqueness*: The client ensures uniqueness within stored entries by checking existingMap and generated codes. Collisions are handled by increasing code length.
- *Default validity*: If user does not specify validity, 30 minutes is used.
- *Redirection*: Client-side route /:code is used to resolve and redirect to the original URL.
- *Analytics*: Clicks are recorded with timestamp, referrer, userAgent, and timeZone as coarse geo. You can replace timezone with a geolocation API if authorized and available.

Limitations:
- This is a client-only implementation — links are only persisted in the browser's localStorage and will not be globally available across machines.
- "Coarse-grained geographical location" is implemented using time zone as a best-effort proxy (no external API). Replace with a server/API call if required.

