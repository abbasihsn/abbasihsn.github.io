# Hasan Abbasi - Personal Homepage

Personal portfolio website built with React, deployed via Docker with nginx.

**Live URL:** [hasanabbasi.com](https://hasanabbasi.com)

---

## Deployment

The site is deployed as a container image. The server never has the source code.

1. A push to `main` that changes `my-homepage/` starts the `Build image` workflow (`.github/workflows/build-image.yml`).
2. The workflow builds the image, scans it for known vulnerabilities, starts it once as a smoke test, and pushes it to `ghcr.io/abbasihsn/my-homepage` with the tags `main` and `sha-<commit>`.
3. The server checks the registry every 5 minutes and restarts the site when the `main` tag has changed.

To publish without a code change, run the workflow by hand:

```bash
gh workflow run build-image.yml -R abbasihsn/abbasihsn.github.io
```

If the scan or the smoke test fails, nothing is pushed and the site keeps running the previous image.

### Run locally

```bash
cd my-homepage
docker compose up -d --build
```

The site is then at [http://localhost:3001](http://localhost:3001). The port is bound to `127.0.0.1` only.

### Image layout

- The build stage uses Node to produce the static files. Source code and `node_modules` stay in that stage.
- The final image is the official nginx image running as a non-root user on port 8080. It can run with a read-only filesystem; `nginx.conf` keeps every writable path in `/tmp`.
- SPA routing is handled in `nginx.conf` (unknown routes fall back to `index.html`).

---

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
