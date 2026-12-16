# STILED mobile prototype

An early Expo Router prototype for browsing stylists, booking a session and sharing looks. The screens use sample data from [`lib/mockApi.ts`](lib/mockApi.ts). This is separate from the [STILED website](https://stiled.app).

## Explore the code

- [`app/`](app/) contains the screens and file-based routes.
- [`app/stylist/`](app/stylist/) and [`app/book/`](app/book/) handle stylist details and booking.
- [`components/`](components/) contains shared UI.

This snapshot targets Expo SDK 50 and React Native 0.73. Use a compatible simulator or development client. Run `npm ci`, then `npm start` to open Metro. `npm run ios` and `npm run android` target the respective simulators.
