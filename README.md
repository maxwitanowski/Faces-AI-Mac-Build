# Faces AI - Mac Build

## Build Instructions

1. Install dependencies:
```bash
npm install
```

2. Build the app:
```bash
npm run package
```

3. The built app will be in `builds/mac-arm64/` (Apple Silicon) or `builds/mac/` (Intel).

## Running in Development

```bash
npm run dev
```

## Notes

- Make sure you have Node.js 18+ installed
- The app icon is in `build/icon.png`
