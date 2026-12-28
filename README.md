# The Interesting Numbers — personal blog

A static, browser-editable blog for sports analytics, travel, and movie analytics. It uses plain HTML, CSS, and JavaScript. There is no build step, package manager, Quarto, Node, or local software installation.

## Publish on GitHub Pages
1. Upload the contents of this folder to the root of `carsonp4.github.io`.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then Save.
5. Wait a few minutes. The site should appear at https://carsonp4.github.io/.

## Edit in your browser
Open the repository and press `.` (period) or change `github.com` to `github.dev` in the URL. Use the file explorer to edit HTML, CSS, JavaScript, JSON, and Markdown files. Commit your changes to `main`.

## Add a post
1. Create a new Markdown file in `posts/`, e.g. `posts/my-new-post.md`.
2. Add a new object to `posts/posts.json`:
   {
     "slug": "my-new-post",
     "category": "Sports",
     "date": "2026-12-28",
     "title": "My new post",
     "excerpt": "A short description.",
     "file": "posts/my-new-post.md"
   }
3. Commit the changes. The new post appears on the matching category page and homepage.

Categories must be exactly `Sports`, `Travel`, or `Movies` to appear on those category pages. `Notes` appears in All Writing and on the homepage.

## Customize
- Change your bio and links in `about.html`.
- Change colors and layout in `styles.css`.
- Change site title/nav text in the HTML files.
- Theme preference is stored in your browser only.
- Replace `hello@example.com` with your preferred contact email.

## Notes
This is a static site. Do not publish confidential employer information, private data, or material you do not have permission to share.
