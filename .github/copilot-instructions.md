# Workspace Instructions

This repository is a minimal Express.js blog tutorial. The only current file is `README.md`, which defines the project goal:
- Create a basic Express app with a `/` route returning simple text
- Create an in-memory array of at least 5 posts; each post must include `title`, `content`, `image`, and `tags` (where `tags` is an array of strings)
- Create a `/bacheca` route that returns the posts list as JSON
- Serve static assets so post images can be displayed
- Test the API using Postman or similar tool

## How to help

- Generate project scaffolding in the repository root.
- Prefer a single Express entry point such as `index.js` or `app.js`.
- Add `package.json` if needed and include `express` as a dependency.
- Use a `public/` folder for static assets and configure Express static middleware.
- Ensure `/` returns exactly some readable text like `Server del mio blog`.
- Ensure `/bacheca` returns a valid JSON object with an array of posts.
- Provide sample posts with realistic placeholder content and image paths under `public/`.

## Agent behavior

- If asked to implement the project, create the minimal files required for a working Express server.
- If asked to extend functionality, keep changes small and consistent with the blog introduction theme.
- Do not assume additional backend frameworks or libraries beyond Express unless the user requests them.

## Example prompts

- "Create a minimal Express blog server with `/` and `/bacheca` routes."
- "Add a `public` folder and serve static images for each blog post."
- "Build the blog server and provide sample posts with titles, contents, image paths, and tags."
