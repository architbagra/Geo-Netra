# Contributing to GeoNetra

Thank you for contributing to GeoNetra!

## Workflow
1. Fork the repository and create a branch off `main` (e.g., `fix/bbox-validation` or `feat/shelter-filter`).
2. Read [DEVELOPMENT.md](DEVELOPMENT.md) to set up the Node.js backend and static frontend locally.
3. Keep changes focused and ensure the integration test suite passes:
   ```bash
   cd backend
   npm ci
   npm test
   ```
4. Never commit `.env` files, real `JWT_SECRET` values, or API keys.
5. Open a pull request using the PR template with a clear summary and verification steps.
