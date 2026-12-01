# studio-echo.github.io

Website for the Fizzy iOS app, served by GitHub Pages.

- `/.well-known/apple-app-site-association`: lets recipe links open in the app (universal links).
- `/recipe/`: landing page for shared recipe links. The recipe is inside the link after `#` and is decoded in the browser; it is never sent to the server.
- `/privacy/`: privacy policy, generated from PRIVACY_POLICY.md in the app repo.
- `.nojekyll`: needed so GitHub Pages serves the `.well-known` folder.
