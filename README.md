# ShoeVista - Technical Test Submission

This repository contains the requested modifications for the Answer Test.

## Test Tasks Completed

1. **Add an "About Us" option to the navigation bar and display the About Us content when clicked.**
   - Added the "About Us" link to the navbar in `client/src/components/Header.jsx`.
   - The route logic was already present in `client/src/main.jsx` pointing to `client/src/components/About.jsx`.

2. **Fix the frontend–backend connection by adding the missing line of code in the backend.**
   - Added the missing `app.use("/api", router);` line to `server/index.js`.
   - Also ensured that `app.use(express.json());` is appropriately instantiated *before* the router layer to prevent `POST` requests from failing to parse the request body.

## Getting Started

### Backend
1. `cd server`
2. Configure `.env` if necessary.
3. `npm start`

### Frontend
1. `cd client`
2. `npm run dev`


---

Enjoy ShoeVista!
