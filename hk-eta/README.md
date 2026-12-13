# HK Transport ETA

A static web app for live estimated arrival times on Hong Kong public transport. It talks to official open-data feeds in the browser. There is no backend and no API key.

## What it covers

- **MTR** next train for all heavy-rail lines, including interchange search. Yau Tong is on both Kwun Tong and Tseung Kwan O.
- **Buses**: KMB / LWB, Citybus, NLB, and MTR Bus. Search a route, pick a stop, then read the ETA.
- **Green minibuses** from the Transport Department feed.
- **Light Rail** live arrivals by route or stop search.
- **Tram**: Hong Kong Tramways stop list. There is no public live ETA, so this tab is a guide only.
- **Ferry**: Hong Kong & Kowloon Ferry live ETA, with the official timetable when no boat is due. Star Ferry is a static guide.
- **Stops**: search a KMB / LWB stop by name and see every route due there.
- **Favorites** stored in `localStorage` on this browser.

The KMB, LWB, and Citybus public feeds return arrival times and remarks. They do not return fleet numbers. MTR Bus does.

## Run it

Live data needs a web server (or a GitHub Pages deployment). Opening `index.html` as a file will not register the service worker, and some feeds reject that origin.

```bash
# macOS / Linux
./serve.sh

# or, from this folder
python3 -m http.server 8080
```

On Windows, double-click `start-server.bat` or run `serve.ps1`. Then open http://localhost:8080.

## Put it on GitHub Pages

1. Push this folder to a public repository.
2. In the repo, open **Settings → Pages**.
3. Deploy from the `main` branch, folder `/` (root).
4. The site will be at `https://<user>.github.io/<repo>/`.

When hosting inside another repository, upload this entire app to a subfolder (for example `hk-eta/`). It will then be available under `https://<user>.github.io/<repo>/hk-eta/`, provided GitHub Pages is enabled for the hosting repository.

To wrap the hosted site as an Android app, see [ANDROID-APK.md](./ANDROID-APK.md).

## Data sources

| Mode | Feed |
| --- | --- |
| MTR next train | https://rt.data.gov.hk/v1/transport/mtr/getSchedule.php |
| KMB / LWB | https://data.etabus.gov.hk |
| Citybus | https://rt.data.gov.hk/v2/transport/citybus |
| NLB | https://rt.data.gov.hk/v2/transport/nlb |
| MTR Bus | https://rt.data.gov.hk/v1/transport/mtr/bus/getSchedule |
| Green minibus | https://data.etagmb.gov.hk |
| Light Rail | https://rt.data.gov.hk/v1/transport/mtr/lrt/getSchedule |
| HKKF | https://www.hkkfeta.com/opendata |

The Tuen Ma Line open feed often returns an empty schedule even when the call succeeds. The app says so instead of showing a blank success.

## Notes

- Bus and minibus ETAs update about once a minute. MTR next-train data is closer to every 10 seconds. The in-app live refresh polls every 30 seconds.
- Overnight and end-of-service stops return no ETA. That is normal.
- Favorites live only in this browser. Clearing site data removes them.
- This project is not affiliated with the HKSAR Government, MTR, KMB, Citybus, NLB, or the ferry operators. For a journey that matters, check [HKeMobility](https://www.hkemobility.gov.hk/) or the operator app.

## License

App code is [MIT](./LICENSE). The timetable and ETA data belong to the Hong Kong SAR Government and the operators that publish it.

## Offline and deployment limitations

- Live ETA requests always require an internet connection and are never cached.
- The app shell is cached for offline use after a successful online visit. Tailwind CSS, Font Awesome and Google Fonts are loaded from CDNs; their offline availability depends on having downloaded those resources at least once.
- Public API availability, CORS policies and operator data formats can change.
- This is a client-side application; it does not hide API keys or provide a server-side proxy.

## Verification

Run `python3 tests/check_static.py` from the app folder to check required assets and the web manifest. For the JavaScript syntax check, run `node --check sw.js` and inspect the inline script in a browser.
