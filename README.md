 # Garvit's birthday journey

A seven-stage React + Vite birthday surprise. The site uses Framer Motion for transitions and Lucide icons. No server or database is needed.

## Run locally

```sh
npm install
npm run dev
```

Vite prints a local URL (usually `http://localhost:5173`). Create a production build with `npm run build`; preview it with `npm run preview`.

## Add your photos and music

Copy original photos into `public/images/` with these names: `couple1.jpg` through `couple10.jpg`, plus `garvit.jpg` and `nidhi.jpg`. The scrapbook uses couple1–10. Replace the captions or add entries in `src/data/photos.js`. No image editing is performed.

Edit the sample dates, descriptions and photo references in `src/data/memories.js` to tell your real story. The love letter and reasons are in `src/data/messages.js`.

To enable the music control, add an MP3 you have permission to use as `public/music/birthday.mp3`. Playback begins only after the visitor clicks the music button. The mute button controls playback volume.

## GitHub and Vercel deployment

1. Create a GitHub repository, then from this project folder run `git init`, `git add .`, `git commit -m "Create Garvit birthday journey"`, `git branch -M main`, `git remote add origin <your-repository-url>`, and `git push -u origin main`.
2. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy.
3. Vercel detects Vite automatically. Use build command `npm run build` and output directory `dist` (install command `npm install`). No environment variables are needed.

The `npm run build` script and Vite config are already set for deployment. Use the site preview on desktop and mobile after adding your own assets.
