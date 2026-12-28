# Adal Online website

Static site with Decap CMS at `/admin` (git-gateway with Netlify Identity).

## Content
Each entry is its own file inside a folder: `content/subjects/`, `content/courses/`, `content/updates/`, `content/past-papers/`.
On every deploy `node build.js` turns them into `data/*.json`. In `/admin`, click the small + next to a section to add an entry.

## Forms (Netlify Forms)
The contact form is sent with Netlify Forms.
1. Netlify > Project configuration > Forms > make sure form detection is enabled, then redeploy.
2. Project configuration > Notifications > Form submission notifications > Add notification > Email.
   Choose the `contact` form and an email address. Suggested: hubscience542@gmail.com.

## Admin access (Netlify Identity)
Keep Identity set to invite only. Give yourself the role `admin`, then allow that role under Git Gateway.
