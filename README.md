
# Design Trim LLC — Clean Vercel Build (no \n artifacts)

- React + Vite + Tailwind
- **Fix:** Removed literal `\n` artifacts in TSX (replaced with real line breaks)
- **SafeImg:** tries lowercase filenames and common extensions
- **vercel.json:** uses `npm install` to avoid `npm ci` noise
- Output: `dist`

## Deploy on Vercel
Upload ZIP or connect GitHub. Set:
- Install: `npm install --no-audit --no-fund` (or leave default if using this vercel.json)
- Build: `npm run build`
- Output: `dist`
