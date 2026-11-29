# CRWN Clothing

A clothing storefront built with React. Browse product categories, add items to a
cart, sign in, and use the Stripe card-payment form at checkout.

[View the deployed site](https://crwnpt.netlify.app/)

## Preview

The storefront homepage on the deployed site:

![CRWN Clothing homepage showing clothing categories](docs/storefront.png)

## Features

- Browse category previews and individual category pages.
- Add products to a cart, change quantities, and remove items. The cart is
  persisted in browser local storage.
- Sign up or sign in with email and password, or sign in with Google using
  Firebase Authentication.
- Pay by card through Stripe and a Netlify function. Checkout amounts are in EUR.

The frontend uses React, TypeScript and JavaScript, React Router, Redux with
Redux Saga, and styled-components. Firebase supplies authentication and product
data; Stripe and Netlify Functions handle payments.

## Getting started

You will need Node.js, Yarn Classic (the repository has a Yarn v1 lockfile),
a Firebase project, and Stripe test keys. The repository does not pin a Node.js
version.

1. Clone the repository and install dependencies:

   ```sh
   git clone https://github.com/lbento27/crwn-clothing-v2.git
   cd crwn-clothing-v2
   yarn install --frozen-lockfile
   ```

2. Set up Firebase as described below. The checked-in configuration points to an
   existing project, so replace it before using your own backend.
3. Create a `.env` file in the project root:

   ```dotenv
   REACT_APP_STRIPE_PUBLISHABLE_KEY=your_stripe_test_publishable_key
   STRIPE_SECRET_KEY=your_stripe_test_secret_key
   ```

   Use matching test-mode keys. The publishable key is included in the frontend
   build; the secret key must stay server-side and must not be committed.
4. Start the frontend:

   ```sh
   yarn start
   ```

   Open `http://localhost:3000`. To exercise checkout locally, use Netlify Dev
   instead of `yarn start` so the function endpoint is available:

   ```sh
   npx netlify-cli dev
   ```

   Open the local URL printed by Netlify Dev. The normal React development
   server does not serve the Netlify function.

## Firebase setup

1. Create a Firebase web app with Authentication and Cloud Firestore, and
   replace `firebaseConfig` in `src/utils/firebase/firebase.utils.ts` with your
   web app's configuration.
2. Enable the Email/Password and Google sign-in providers in Firebase
   Authentication. Add the development and deployment hosts to its authorized
   domains as needed.
3. Add documents to the `categories` Firestore collection. Each document needs
   a `title` and an `items` array; each item has a numeric `id`, `name`,
   `imageUrl`, and numeric `price`. The sample data in `src/shop-data.js` shows
   the expected structure, but is not automatically loaded into Firestore.
   The homepage links to Hats, Jackets, Sneakers, Womens, and Mens, so use
   matching category titles for those links.
4. Configure Firestore security rules for your application. The app reads
   `categories` and reads or creates user documents in `users`; this repository
   does not provide rules.

## Using the shop

Open **Shop** to browse the catalog, select **Add to cart** on a product, then
open the cart and proceed to checkout. Adjust quantities or remove items there.
Sign-in is available from the navigation bar; checkout also supports a guest
name. For payment testing, use Stripe test mode and its test card details.

## Commands

| Command | Purpose |
| --- | --- |
| `yarn start` | Run the React development server |
| `yarn build` | Create a production build in `build/` |
| `yarn test` | Run the React Scripts test runner |

The existing `src/App.test.js` is a Create React App starter test and has not
been adapted to the storefront.

## Deployment and payment limitations

For Netlify, use `yarn build` as the build command, `build` as the publish
directory, and `netlify/functions` as the functions directory. Set both Stripe
environment variables in Netlify; the publishable key must be available at build
time and the secret key to the function at runtime. `public/_redirects` provides
the single-page app route fallback.

**Do not use this checkout for real payments without further work.** The
function accepts the amount from the browser rather than calculating it from
trusted product data, and the repository does not implement order fulfillment
or server-side order records. Review payment validation, Firebase rules, and
deployment configuration before handling real customer data or charges.
