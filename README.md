# The O’Brien Lab website

Maternal Immunity Group, Institute for Infection & Immunity, City St George’s, University of London.

| Where | What it holds | Who changes it |
|---|---|---|
| `site/content/` | All text, news, team, publications, links | Editors, through Pages CMS |
| `site/images/` | Photos and logos | Editors, through Pages CMS |
| `site/index.html` | Layout, design, contact form | Website manager |
| `.pages.yml` | The editing forms shown in Pages CMS | Website manager |
| `netlify.toml` | Hosting settings; publishes only the `site` folder | Website manager |

Every save in Pages CMS is recorded here and published by Netlify. Empty fields show on the site as `[bracketed placeholders]`.

## Setup (once)

1. **GitHub:** put these files in a **public** repository. On Netlify’s free plan, a private one can have its updates blocked. Do not store anything here that should not be public: earlier versions of files, including deleted photos, stay in the history.
2. **Netlify:** open the existing project → Project configuration → Developer settings → Continuous deployment → Repository → **Link repository**. The settings are read from `netlify.toml`. Afterwards, stop using drag-and-drop.
3. **Pages CMS:** sign in at app.pagescms.org with GitHub, give it access to this repository only, then invite editors under **Collaborators**. They need only an email address.
4. **Handover:** add a second person with write access on GitHub (Settings → Collaborators). Netlify’s free plan has one owner, so register it to a shared lab email address.

## Editing

1. Sign in to Pages CMS and choose a section, such as News or Team.
2. Add or change entries. Photos: JPG or PNG, under 2 MB, about 1600 px wide, location data removed.
3. Save. Each save publishes the site and uses Netlify credits, so finish all changes to a section first.

**Never publish:** room numbers, containment details, unpublished data, patient or donor information, photos showing screens, whiteboards or sample labels, or photos of anyone who has not agreed.

## Previewing on a computer

Open the `site` folder in VS Code and use Live Preview. Double-clicking `index.html` does not load the text.
