# Sunayana Patro: personal research website

A one-page academic website for GitHub Pages. Once it's set up, it will be live at
`https://YOUR-USERNAME.github.io`, free.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The page: about me, publications, talks, education, teaching, work, skills, service |
| `style.css` | Colours, fonts and layout |
| `images/profile.jpg` | Placeholder photo. Replace it with yours |
| `cv.pdf` | Your CV, opened by the "CV" link |
| `README.md` | These instructions (not shown on the site) |

---

## Part 1: Put the site online (about 10 minutes)

**1. Create a GitHub account** at github.com, if you don't have one.
Your username becomes your web address. For example, `sunayana-patro` gives you `sunayana-patro.github.io`.

**2. Create the repository.**
Click **+** (top right), then **New repository**.
- Repository name: exactly `YOUR-USERNAME.github.io` (all lowercase, with your real username)
- Visibility: **Public** (required on a free account)
- Click **Create repository**

**3. Upload the files.**
On the new repository page, click **uploading an existing file** (or **Add file**, then **Upload files**).
Drag in `index.html`, `style.css`, `cv.pdf`, `README.md` and the whole `images` folder.
Click **Commit changes**.

**4. Turn on GitHub Pages.**
Go to **Settings**, then **Pages** in the left sidebar.
Under **Build and deployment**:
- Source: **Deploy from a branch**
- Branch: **main**, folder **/ (root)**, then **Save**

**5. Open your site** at `https://YOUR-USERNAME.github.io`.
The first publish can take up to 10 minutes. Later changes usually appear within a minute or two.

---

## Part 2: Updating it later

You can edit everything in your browser on github.com. Nothing needs to be installed.

**Edit the text:** open `index.html` in your repository, click the pencil icon (**Edit this file**),
make your changes, then click **Commit changes**. Places you're likely to change are marked with `EDIT:` or `OPTIONAL:` comments.

**Add your photo:** in the `images` folder, click **Add file**, then **Upload files**,
and upload your photo named exactly `profile.jpg`. A portrait (taller than wide) works best.

**Update your CV:** upload the new version named exactly `cv.pdf` to the main folder.

**Add a publication:** in the Publications section, copy a whole block from `<li>` to its matching `</li>`,
paste it above the existing one (newest first) and change the details.

**Add Google Scholar, dblp or GitHub links:** there's a ready-made commented-out line next to the "Links:" row.
Remove the `<!--` and `-->` around the link you want and put in your own address.

---

## Before you send the link to anyone

- [ ] Every link works, including the CV
- [ ] The "Last updated" date at the bottom is current
- [ ] You've checked it on your phone

**Keeping private details off the site:** everything in this repository is public, including old versions of files.
Only ever upload the public version of your CV (without phone number or referees).
If a private file is uploaded by mistake, replacing it doesn't remove the old version from the repository's history:
the simplest fix is to delete the repository (**Settings**, then **Delete this repository** at the bottom) and create it again.
