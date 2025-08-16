# Flutter Client for Coin App
## Run locally (Android emulator)
Ensure backend is running at http://localhost:8080 and use 10.0.2.2 from Android emulator.
```bash
flutter pub get
flutter run --dart-define=API_BASE=http://10.0.2.2:8080
```

## Build web (optional free hosting)
```bash
flutter build web --dart-define=API_BASE=https://YOUR-BACKEND.onrender.com
```
Host `build/web` on Netlify, Vercel, or GitHub Pages.


## Crypto deposit flow (Coinbase Commerce)
- Tap **Crypto Deposit $10** → the app requests a charge from backend and opens the Coinbase hosted checkout.
- After network confirmations, the backend webhook credits your in-app balance (1 USD = 1 point).

