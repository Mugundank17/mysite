# Personal portfolio

A one-page portfolio and résumé site. It's plain HTML, CSS and JavaScript, so there is nothing to install or build.

## Files

| File | What it holds |
|---|---|
| `index.html` | All the content. Search for `EDIT` to find every part to fill in. |
| `styles.css` | Colors, fonts and layout. The colors are at the top under `:root`. |
| `main.js` | Highlights the current section in the menu and runs the print button. |
| `favicon.svg` | The browser tab icon. Change `YN` to your initials. |
| `resume.pdf` | Not included yet. Add your own PDF with this name. |

## Fill in your details

1. Open `index.html` and replace every placeholder: `Your Name`, `you@example.com`, `your-handle`, the job entries, projects, skills and education.
2. Update the `<title>`, `description` and the structured data block in `<head>`. Search engines and LinkedIn link previews read these.
3. Change the `YN` initials in `index.html` and `favicon.svg`.
4. Put your résumé in this folder as `resume.pdf` (visitors download it as K-Mugundan-Resume.pdf).

To preview, open `index.html` in a browser.

## Publish free on GitHub Pages

1. Merge this branch into `main`.
2. In the repository on GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
4. After a minute or two, the site is live at `https://<your-github-username>.github.io/mysite/`.

Once it's live, set that address in `og:url` in `index.html`. You can also connect a custom domain such as `yourname.dev` under **Settings → Pages**.

## Tips for job hunting

- Put the site link in your LinkedIn profile, your résumé header and your email signature.
- Write experience bullets as results with numbers ("reduced build time by 40%"), not lists of duties.
- Keep the availability line near the top accurate. Delete it if you aren't looking.
- The "Print this page as a résumé" link at the bottom gives a clean one-column printout.
