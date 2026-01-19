**Welcome to your Base44 project** 

**About**

View and Edit  your app on [Base44.com](http://Base44.com) 

This project contains everything you need to run your app locally.

**Edit the code in your local development environment**

Any change pushed to the repo will also be reflected in the Base44 Builder.

**Prerequisites:** 

1. Clone the repository using the project's Git URL 
2. Navigate to the project directory
3. Install dependencies: `npm install`
4. Create an `.env.local` file and set the right environment variables

```
VITE_BASE44_APP_ID=your_app_id
VITE_BASE44_APP_BASE_URL=your_backend_url

e.g.
VITE_BASE44_APP_ID=cbef744a8545c389ef439ea6
VITE_BASE44_APP_BASE_URL=https://my-to-do-list-81bfaad7.base44.app
```

Run the app: `npm run dev`

**Publish your changes**

Open [Base44.com](http://Base44.com) and click on Publish.

**Docs & Support**

Documentation: [https://docs.base44.com/Integrations/Using-GitHub](https://docs.base44.com/Integrations/Using-GitHub)

Support: [https://app.base44.com/support](https://app.base44.com/support)

---

## Self-hosting (your own domain) while keeping Base44 as backend

You can deploy this frontend on your own domain (e.g., app.yourdomain.com) and still use Base44 for authentication and data.

### 1) Configure env vars

Copy `.env.example` to `.env.local` and update if needed:

- `VITE_BASE44_APP_ID` (your Base44 app ID)
- `VITE_BASE44_APP_BASE_URL` (your Base44-hosted app URL)

### 2) Run locally

```bash
npm install
npm run dev
```

### 3) Deploy

This is a single-page application (SPA). Ensure your host rewrites all routes to `index.html`.

- **Netlify**: `public/_redirects` is included.
- **Vercel**: `vercel.json` is included.

Build output folder is `dist`.

```bash
npm run build
```
