# Nginx

Nginx templates for routing public traffic to the frontend and API services.

## Responsibilities

- Redirect HTTP traffic to HTTPS.
- Serve Let's Encrypt challenge files.
- Proxy `/api/` requests to the Node.js backend.
- Proxy all other requests to the React frontend.

The active domain is injected through the `DOMAIN` environment variable.
