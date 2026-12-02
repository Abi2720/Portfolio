# Setup (about 15 minutes, all free)

## 1. Create the database
1. Go to supabase.com, sign up and click **New project** (any name and region, set a database password).
2. Open **SQL Editor > New query**, paste everything from `setup.sql`, press **Run**.

## 2. Create your admin login
1. Go to **Authentication > Users > Add user > Create new user**.
2. Use the email `indiramurugann@gmail.com` and choose a strong password. Tick **Auto Confirm User**.
3. Go to **Authentication > Sign In / Providers** and turn **off** "Allow new users to sign up" so nobody else can register.

## 3. Connect the site
1. Go to **Project Settings > API**.
2. Copy the **Project URL** and the **anon public** key.
3. Paste them into `config.js` (replace the two PASTE_ values). Never use the `service_role` key.

## 4. Put the site online (GitHub Pages)
1. On github.com create a new public repository, for example `portfolio`.
2. Upload every file in this folder (`index.html`, `dashboard.html`, `config.js`, `photo.jpg`, `resume.pdf`).
3. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. After a minute your site is live at `https://<your-github-username>.github.io/portfolio/`.

## Using admin
- Scroll to the footer and click **Admin login**.
- A bar appears at the bottom: **Edit page**, **Save**, **Revert**, **Full dashboard**, **Log out**.
- In edit mode click any text to type. Click a link (email, LinkedIn, GitHub, Naukri, project button) to change its address.
- **+ Add** on a section adds a new item at the top. **✕** deletes one. Click the green badge to turn "Open to work" on or off.
- The **Experience** section stays hidden until you add your first job.
- To change the photo or résumé, replace `photo.jpg` or `resume.pdf` in your GitHub repository.
