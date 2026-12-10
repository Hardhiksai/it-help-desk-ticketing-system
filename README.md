# ResolveIT — A multi-page IT service desk application for logging, prioritising, assigning and resolving support requests.

## Technology
- Frontend: HTML5, Tailwind CSS CDN, custom responsive CSS, vanilla JavaScript
- Backend: Node.js and Express REST API
- Data persistence: JSON file store (`backend/data.json`)

## Run locally
1. Open this project folder in VS Code.
2. In the integrated terminal run:
   ```bash
   npm install
   npm start
   ```
3. Open http://localhost:3001

## Pages
- Dashboard
- Ticket Queue
- Create Ticket
- Support Centre
- Reports

## API
- `GET /api/health`
- `GET /api/tickets`
- `POST /api/tickets`
- `PATCH /api/tickets/:id`

## Academic project note
This is a functional local academic prototype. It does not yet include user authentication, role-based access control, a production database, audit logging, automated tests or cloud deployment. Do not use real confidential data. These should be added before production use.
