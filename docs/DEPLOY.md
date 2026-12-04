# Deploying the Hackathon Team-Finder Portal (free)

| Part | Free host | What you get |
|---|---|---|
| MySQL database | **Aiven** (free MySQL plan) | a MySQL 8 server on the internet |
| Spring Boot backend | **Render** (free web service, Docker) | `https://<name>.onrender.com` |
| React frontend | **Vercel** (free Hobby plan) | `https://<name>.vercel.app` |

All three can sign in with your GitHub account. Do the steps in this order, because each one
needs an address from the step before.

---

## Step 0: Push the code to GitHub

Render and Vercel build straight from your repository
(`github.com/KrishnaGautam3007/Hackathon_Team_Portal`), so commit and push first.
Your MySQL password is in `backend/local.properties`, which git ignores, so it is never uploaded.

## Step 1: Database on Aiven

1. Go to <https://aiven.io>, sign up, and create a new service: **MySQL**, plan **Free**.
2. Wait until it says **Running**, then open it and copy from **Connection information**:
   Host, Port, User (`avnadmin`), Password, Database (`defaultdb`).
3. Build your database URL from them (one line, no spaces):

   ```
   jdbc:mysql://HOST:PORT/defaultdb?sslMode=REQUIRED
   ```

   Aiven only accepts encrypted connections; `sslMode=REQUIRED` handles that.

## Step 2: Backend on Render

1. Go to <https://render.com> → **New** → **Web Service** → connect the GitHub repository.
2. Settings:
   - **Root Directory:** `backend`
   - **Language / Runtime:** `Docker` (Render finds `backend/Dockerfile`)
   - **Instance Type:** `Free`
3. **Environment Variables:**

   | Key | Value |
   |---|---|
   | `DB_URL` | the URL from Step 1 |
   | `DB_USERNAME` | `avnadmin` |
   | `DB_PASSWORD` | the Aiven password |
   | `JWT_SECRET` | a long random text (see below) |
   | `PORTAL_CORS_ALLOWED_ORIGIN` | `http://localhost:5173` for now; you change it in Step 4 |
   | `SPRING_PROFILES_ACTIVE` | `reset` (**first deploy only**, see below) |

   To make a random `JWT_SECRET`, run this in PowerShell and paste the result:

   ```powershell
   -join ((48..57)+(65..90)+(97..122) | Get-Random -Count 48 | ForEach-Object {[char]$_})
   ```

4. Click **Create Web Service**. The first build takes about 5 minutes.
   Wait until the log shows `Backend ready`.
5. **Important:** now delete the `SPRING_PROFILES_ACTIVE` variable and save.
   The `reset` profile empties the database and loads the demo data. You want that once, to fill the
   new empty database. If you leave it on, every restart deletes everything users have added.
6. Copy your backend address from the top of the page, e.g. `https://htf-portal.onrender.com`.

## Step 3: Frontend on Vercel

1. Go to <https://vercel.com> → **Add New** → **Project** → import the same repository.
2. Settings:
   - **Root Directory:** `frontend`
   - **Framework Preset:** `Vite` (found automatically)
3. **Environment Variables:**

   | Key | Value |
   |---|---|
   | `VITE_API_BASE` | your Render address + `/api`, e.g. `https://htf-portal.onrender.com/api` |

4. Click **Deploy**. Copy your frontend address, e.g. `https://hackathon-team-portal.vercel.app`.

`frontend/vercel.json` sends every page address to the React app, so reloading a page like
`/hackathons/1` works.

## Step 4: Let the frontend talk to the backend

On Render, open **Environment**, set `PORTAL_CORS_ALLOWED_ORIGIN` to your Vercel address
(for example `https://hackathon-team-portal.vercel.app`, **no slash at the end**), and save.
Render restarts the backend with the new value.

## Step 5: Test it

Open your Vercel address and log in with one of the demo accounts from `README.md`.

---

## Good to know about the free plans

- **The backend sleeps.** After about 15 minutes with no visitors, Render stops it. The next visit
  wakes it up, which takes 30–60 seconds. Before a demo or viva, open the site a minute early.
- **Uploaded files do not last.** Profile pictures and approval snapshots are saved in the backend's
  `data/` folder. On the free plan that folder is emptied whenever the backend restarts or redeploys.
  Everything in MySQL (users, teams, registrations) stays.
- **Free plans change.** If one of these hosts has changed its free plan, TiDB Cloud (MySQL-compatible)
  can replace Aiven, and Netlify can replace Vercel. The steps are the same.
- **Demo passwords are public.** If your GitHub repository is public, anyone can read the demo logins
  in `README.md` and log in to your deployed site, including as admin. Keep the repository private,
  or change the admin password after deploying.
- **Updating the site.** Push to GitHub, and Render and Vercel rebuild by themselves. If you change
  an environment variable on Vercel, click **Redeploy** so the frontend is rebuilt with it.
