# FSD-25 — Data Access Control Management System (frontend)

React + Vite interface for the Express/MongoDB backend. Regular users register, sign in and view their assigned datasets; administrators create datasets, grant/revoke access and inspect assignments. The backend enforces authorization independently of this UI.

## Local setup

1. Start the standalone backend on port 5000 and provision an administrator using its documented bootstrap script.
2. Run `npm ci` and `npm run dev` in this repository.
3. Open http://localhost:5173. Vite proxies `/api` to `http://localhost:5000` by default.
4. Sign in as an administrator, create a dataset, register a regular user, assign the dataset and verify the user can view it. Revoke access and verify the user can no longer retrieve it.

## Deployment

In Vercel import this repository as a Vite project, build command `npm ci && npm run build`, output directory `dist`. Set `VITE_API_BASE_URL` to the deployed backend HTTPS URL followed by `/api` before building. Configure the backend's `FRONTEND_URL` with the deployed frontend origin (no `/api`). Vite variables are public at build time: never put secrets in them.

Backend source and API documentation: https://github.com/Karthekeshav/backend-MDSA

Frontend URL previously provided by the student: https://frontend-mdsa.vercel.app/ (verify against the deployed backend).

## Verification

The original extracted frontend passed `npm run build` on 15 December 2026. Re-run the build and end-to-end tests after the deployment and user-filter changes.

The archive branches reference real earlier frontend commits extracted from the original full-stack repository. New feature branches record later changes.
