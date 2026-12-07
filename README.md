# Delivery

This repository contains the mobile app and web app in one monorepo. Each app
has its own dependencies and can be installed and run independently.

## Repository layout

```text
App/    Expo / React Native mobile application
Web/    Next.js web application
```

## Mobile app

```bash
cd App
npm install
npm start
```

Use `npm run ios` or `npm run android` to start the app on a specific platform.

## Web app

```bash
cd Web
npm install
cp .env.example .env.local
npm run dev
```

Configure the required environment variables in `Web/.env.local` before using
authentication or database features. See [Web/README.md](Web/README.md) for
setup details.

## Working in the monorepo

Run commands from the relevant app directory (`App/` or `Web/`). The apps
maintain separate `package.json` files and lockfiles; install dependencies in
each directory as needed.
