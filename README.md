# GPS Location & Service Provider Info

A simple browser-based app that:

- Checks whether the device/browser supports GPS location access
- Requests the exact location when available
- Falls back to network/IP provider details if GPS/location services are not available

## Usage

1. Open `index.html` in a browser.
2. Click **Check Location**.
3. Allow location access if prompted.
4. If GPS access is available, the page shows exact coordinates.
5. If not, the page shows provider/network info.
> Note: Opening `index.html` directly as `file://` may block remote provider lookup in some browsers. Use a local HTTP server for full functionality.

## Local server

If you get a fetch error in the browser, run a local server in the project folder:

- PowerShell: `python -m http.server 8000`
- Command Prompt: `python -m http.server 8000`

Then open `http://localhost:8000/index.html`.
## Notes

- The app uses the browser Geolocation API.
- Fallback provider details are requested from `https://ipapi.co/json/`.
- For best results, use the browser on a device with GPS or location services enabled.
