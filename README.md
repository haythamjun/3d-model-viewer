# 3D Model Viewer

A lightweight web app to display `.glb` 3D models using [Google `<model-viewer>`](https://modelviewer.dev/).

## Project Structure

```
├── public/
│   ├── index.html        # Frontend
│   └── models/
│       └── model.glb     # Your 3D model
├── server.js             # Express server
├── package.json
└── .gitignore
```

## Run Locally

**Prerequisites:** Node.js 18+

```bash
# Install dependencies
npm install

# Start the server
npm start
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.

## Deploy to Railway

1. Push this project to a GitHub repository.

2. Go to [railway.app](https://railway.app) and create a new project.

3. Select **Deploy from GitHub repo** and choose your repository.

4. Railway will automatically detect Node.js, install dependencies, and run `npm start`.

5. Your app will be live at the Railway-provided URL within a minute.

> Railway automatically sets the `PORT` environment variable — the server is already configured to use it.

## Swapping the Model

Replace `public/models/model.glb` with your own `.glb` file (keep the same filename), then redeploy.
