# noahtfrei.org

My blog. Everything visitors see is in the `public` folder.

## How to write a new post

1. Open the `public/posts` folder on GitHub.
2. Open `hello-world.html`, click the copy icon to copy all of its text.
3. Go back to `public/posts`, click **Add file → Create new file**.
4. Name it something like `my-second-post.html` (lowercase, dashes, no spaces).
5. Paste, then change the title, the date, and the paragraphs.
6. Click **Commit changes**.
7. Open `public/index.html`, click the pencil icon, and copy the `<li>...</li>` line
   to the top of the list. Change the link to `/posts/my-second-post.html`,
   the title, and the date. Click **Commit changes**.

The site updates by itself about a minute later.

## Files

- `public/index.html` – home page (list of posts)
- `public/about.html` – about page
- `public/posts/` – one file per post
- `public/style.css` – colors, fonts, sizes
- `wrangler.jsonc` – settings for Cloudflare (don't need to touch)
