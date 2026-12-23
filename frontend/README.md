# Frontend

React and Vite, hosted on Firebase.

```bash
npm install
npm run dev
```

Build and deploy:

```bash
npm run build
firebase deploy --only hosting
```

The pages call the hosted API at https://minicrypto.onrender.com. To use a local backend, change `API_URL` in `src/pages/GeneratorDashboard.jsx`, `PasswordVault.jsx` and `AdminRequests.jsx`.
