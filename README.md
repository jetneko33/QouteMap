# QuoteMap Pitch Deck

A static site: the QuoteMap map is the background, each of the 32 pitch slides has a pin, and moving between pins flies the camera to the next pin while the slide pops up.

## Files
- `index.html`: the whole deck (HTML, CSS and JavaScript in one file)
- `bg.jpg`: the map background
- `slides/s-01.jpg` to `slides/s-32.jpg`: the slides, rendered from the original PPTX
- `vercel.json`: Vercel config (static, no build step)

## Run locally
Open `index.html` in a browser, or run `npx serve .` in this folder.

## Deploy on GitHub + Vercel
1. Create a new GitHub repository and push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "QuoteMap pitch deck"
   git branch -M main
   git remote add origin https://github.com/<your-user>/<repo>.git
   git push -u origin main
   ```
2. On vercel.com, click **Add New > Project**, import the GitHub repository, and leave the framework preset as **Other**. There is no build command and no output directory to set.
3. Click **Deploy**. Every push to `main` redeploys automatically.

Note: the page loads the Figtree and Instrument Serif fonts from Google Fonts, so it needs internet access to show them.
