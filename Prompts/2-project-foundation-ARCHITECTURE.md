Now implement the project foundation based strictly on ARCHITECTURE.md.

Create:

frontend/
backend/
infrastructure/
docs/
prompts/
scripts/

Frontend:
- Next.js
- TypeScript
- Tailwind
- ESLint
- strict TypeScript
- reusable component architecture

Backend:
- Python
- FastAPI
- Pydantic settings
- structured logging
- health endpoint
- readiness endpoint
- API versioning
- dependency injection
- exception handling
- request IDs

Create:

GET /api/v1/health
GET /api/v1/ready
GET /api/v1/version

Do not implement AI functionality yet.

Do not hardcode secrets.

Create .env.example with placeholders only.

Add unit tests.

Add Dockerfiles for frontend and backend.

Add docker-compose for local development.

Run linting, type checking and tests.

Fix all errors before finishing.