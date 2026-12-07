# Bookler

Hotel booking app built with React and Vite: browse hotels, filter the results, open a hotel page, book it and review your bookings.

## Features

- Hotel search with filters (`SearchFilters`, `SearchInput`) and result cards
- Hotel details page, then a booking flow behind a protected route
- My bookings page, also protected
- Login and signup pages, plus Google and Facebook sign-in wired through Firebase
- Redux Toolkit store, an axios client that talks to a local API in development and to `/api` in production, react-hook-form forms, Flowbite and Tailwind UI
- Mock data: `booking-db.json` served by json-server on port 3001

## Stack

React 19, Vite, React Router, Redux Toolkit, axios, react-hook-form, Firebase Auth, Tailwind CSS with Flowbite, json-server

## Run it

```bash
npm install
npm run start     # starts the Vite dev server and json-server together
```

Or one at a time:

```bash
npm run api       # json-server on http://localhost:3001
npm run dev       # Vite on http://localhost:5173
```

## Known gaps

- The Firebase config in `src/services/apiService.js` is still a placeholder, so Google and Facebook sign-in do not complete.
- All data comes from the local json-server file; there is no real backend behind it.
- `/api-test`, `/tailwind-test` and `/system-test` are developer scratch pages, not part of the product.

## Build and deploy

```bash
npm run build
npm run deploy    # gh-pages
```
