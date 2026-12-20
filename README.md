# Fairway | Wainui

Private-first mobile web app for iPhone. No account, analytics, API keys, or server-side shot storage. Source contains the user's simulator medians, so do not publish it publicly without permission.

## Deploy privately
1. Create a **private** repository under Willyo82, named `wainui-caddie`.
2. Upload all files from this directory to its root. Do not enable a public GitHub Pages site. Ordinary personal GitHub Pages sites are public even from private repos. Private Pages access controls require an eligible Enterprise Cloud organisation. Use an authenticated HTTPS host (for example, a private deployment behind Cloudflare Access or equivalent) if available. Configure host access before publishing. A static HTML password prompt is not real security.
3. Open the private HTTPS site in Safari, allow location, load the map, verify all 18 holes, then use Share > Add to Home Screen. Confirm GPS and score saving on the physical phone before relying on it. Internet access is required on the first map download. App shell and geometry are cached separately; iOS may clear storage. Export scores after each round.

## Use
- Play: select hole, enable GPS, check approximate centre/edge distances, choose a club, tap Start at ball, hit, walk to the ball and tap Mark ball. Distances are straight-line displacement, not carry. GPS shot marking requires a recent fix with reported accuracy within 25 m. Low confidence readings are retained but excluded from GPS medians.
- Score: gross strokes include putts and penalties; enter optional breakdown. The shot log never adds strokes automatically. Tap Save score & next hole. Export score and shot history.
- Practice: club advice and tips; Auto/Tee/Approach selector and manual distance fallback. Competition mode (default) hides club advice. Check the Rules and local rules before using electronic aids in a counting round.
- Bag: 60 previously logged simulator shots summarised as medians; 5 iron not included because the previous card did not log it. Real-world GPS totals are separate.

## Course data
Map is fetched by the browser from the OpenStreetMap Overpass API, using a fixed Wainui bounding box and two endpoints. Geometry is cached locally. No fabricated hole GPS coordinates are embedded. If the map download fails, use the import option or manually enter verified green coordinates. The app attempts to identify numbered main-course hole lines and match nearby greens. Duplicate hole numbers or missing geometry require visual verification. Green edges are approximate, not surveyed. No actual pin position. Map data © OpenStreetMap contributors, ODbL: https://www.openstreetmap.org/copyright. Official course guide: https://wainui.online/golf-courses. Par references: https://openyardage.com/en/course/wainui-golf-course.html (not the official scorecard).

## Validation
JavaScript syntax checked; mobile-sized Chromium UI exercised with synthetic course geometry, mocked GPS and mocked local storage. A simulated 180 m shot, gross scoring, putts, penalties, storage writes and mode switching passed. No production map download, real Safari GPS, real storage persistence, hosted service worker or private HTTPS deployment was verified in the build environment. Test data is not shipped.

## Private iPhone test using GitHub Codespaces
Open the repository, choose Code > Codespaces > Create codespace on main. The included configuration starts an HTTP server on port 8000 and forwards it through an authenticated HTTPS URL. In the Ports tab check visibility is Private, then open the forwarded URL in Safari, signing in to GitHub if required. Keep the codespace running for testing; usage limits and idle shutdown apply. Do not change the port visibility to Public. This is a development preview, not permanent hosting. Test at home by enabling GPS, allowing precise location, selecting a club and recording a short walking displacement. Clear test data before a real round. Course mapping and actual iPhone GPS require live verification.
