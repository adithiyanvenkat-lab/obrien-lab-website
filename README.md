# The O’Brien Lab website

Static website for The O’Brien Lab (Dr Marie Yang O’Brien), Institute for Infection & Immunity, City St George’s, University of London.

- **Hosting:** Netlify, deploying automatically from this GitHub repository.
- **Editing:** Pages CMS (app.pagescms.org). Editors are invited by email and edit through forms.
- **Contact form:** Netlify Forms. Submissions appear in Netlify under **Forms**.

## What is where

| File / folder | What it holds | Who edits it |
|---|---|---|
| `content/*.json` | All text, news, team, publications and links | Editors, through Pages CMS |
| `images/` | Photos and logos | Editors, through Pages CMS |
| `index.html` | Layout, design and the contact form | Website manager only |
| `.pages.yml` | The editing forms in Pages CMS | Website manager only |

Empty fields appear on the site as `[bracketed placeholders]`. The **Highlight Placeholders** button at the top of the site shows how many are left.

---

## One-time setup (website manager)

### 1. GitHub
1. Create a free GitHub account at github.com with the **shared lab email address**. Turn on two-factor authentication (Settings → Password and authentication).
2. Create a **New repository** named `obrien-lab-website`. Set it to **Private**.
3. On the new repository page, click **uploading an existing file**. Drag in `index.html`, `README.md`, the `content` folder and the `images` folder, then click **Commit changes**.
4. Add `.pages.yml`. It's a hidden file, so it may not upload by dragging. Click **Add file → Create new file**, name it `.pages.yml`, paste in its full contents, and click **Commit changes**.

### 2. Netlify (keeps your current site, address and form submissions)
1. In Netlify, open the existing site and go to **Project configuration → Build & deploy → Continuous deployment**.
2. Choose **Link repository**, pick GitHub, authorise it, and select `obrien-lab-website`.
3. Leave **Build command** empty and set **Publish directory** to `.` (a single full stop). Save.
4. Netlify deploys within about a minute. Check the live site looks right.

From now on, don't use drag-and-drop deploys. Every change saved in GitHub or Pages CMS publishes automatically.

### 3. Pages CMS
1. Go to app.pagescms.org and **Sign in with GitHub** (the lab account).
2. When asked, install the Pages CMS GitHub App and give it access to `obrien-lab-website` only.
3. Open the project. The left menu should show News, Team, Publications, Research, Home page, Know More page, Funding and Contact details.
4. Go to **Collaborators → Invite collaborator** and enter lab members’ email addresses. Invite yourself at a second address first and make a test edit to see what editors see.

### 4. Make it outlast any one person
- Add Dr O’Brien as a second owner of the GitHub repository (Settings → Collaborators) and of the Netlify team.
- Keep the account logins in the lab password manager or another secure shared place.

---

## Editing guide (lab members)

1. Open the invitation email and sign in to Pages CMS.
2. Choose a section in the left menu, for example **News**.
3. **To add an item**, click **Add an entry** at the bottom of a list, such as a news post or team member. Drag items to reorder them. Use the bin icon to remove one.
4. **For photos**, click the image field and upload. Photos should be JPG or PNG, under 2 MB, about 1600 px wide, with location data removed. Only use photos where everyone pictured has agreed. Always fill in the photo description.
5. Click **Save**. The live site updates in about a minute.

Each save publishes the site and uses Netlify credits, so make all your changes to a section before saving.

**Rules for the public website**
- No room numbers, containment details, unpublished data or patient information.
- No photos of whiteboards, screens or sample labels.
- Logos must be official files from the funder’s brand pages.

---

## Previewing on your own computer (website manager)

Open this folder in VS Code and use **Live Preview → Show Preview**. Double-clicking `index.html` won’t load the content, because browsers block it. Instead the page shows a “content could not be loaded” notice.
