# frishCart

An e-commerce storefront built with Angular. It covers the usual shopping flow: browse products by category and brand, search by title, add items to a cart or a wishlist, and check out through a hosted payment session.

This is a personal learning and portfolio project, not a commercial product.

## Tech stack

Taken from `package.json`:

| Area | What the project uses |
| --- | --- |
| Framework | Angular 16.2, Angular CLI 16.2.11 |
| Language | TypeScript 5.1 |
| Reactive layer | RxJS 7.8, zone.js 0.13 |
| Styling | Bootstrap 5.3, SCSS, Font Awesome 6.5 |
| UI packages | ngx-owl-carousel-o 16 (carousels), ngx-pagination 6 (paging), ngx-spinner 16 (loading spinner), ngx-toastr 18 (toasts) |
| Token helper | jwt-decode 4 |
| Tests | Karma and Jasmine, the default Angular setup |

## Features

**Accounts and auth**
- Sign-up with Reactive Forms validation: name length, email format, password pattern, repeated password check, and an Egyptian mobile number pattern.
- Sign-in that stores the returned JWT in `localStorage`; `jwt-decode` reads the token payload to get the current user.
- Password reset in three steps: request a code by email, verify the code, then set a new password.
- An auth guard on the shop layout, so a visitor without a token is redirected to `/login`.
- An HTTP interceptor that adds the stored token to every API request, and a second interceptor that shows the global spinner for the duration of each request.

**Catalogue**
- Home page with a main slider and a categories carousel, both built with ngx-owl-carousel-o.
- Product list with server-side pagination, using ngx-pagination together with the API's page parameter.
- Product details page: cover image, title, description, category, price in EGP, average rating, add to cart.
- Category and brand pages, each with a list view and a details view.
- Client-side search by product title on the home page, through a custom `search` pipe, plus a `cutText` pipe that shortens long titles in product cards.

**Cart and wishlist**
- Add to cart, change the quantity of an item, remove one item, and clear the whole cart.
- Cart and wishlist counters in the navbar, kept in sync across components with RxJS `BehaviorSubject`s.
- Wishlist page where items can be added, removed, and moved to the cart.
- Checkout: a Reactive Form for shipping details (details, phone, city) that asks the API for a checkout session and then opens the payment provider's hosted page.

**Layout and UI**
- Two layouts: one for the shop (navbar, content, footer) and one for the login and register screens.
- Toast notifications for cart and wishlist actions, a back-to-top button, a navbar that picks up a shadow on scroll, and a not-found page for unknown routes.

## API

The app talks to the hosted demo API at `https://ecommerce.routemisr.com/api/v1/`. The base URL is written directly in each file under `src/app/core/services/`; there is no `environment.ts`.

Endpoints used: `auth/signup`, `auth/signin`, `auth/forgotPasswords`, `auth/verifyResetCode`, `auth/resetPassword`, `products`, `products/:id`, `categories`, `categories/:id`, `brands`, `brands/:id`, `cart`, `wishlist`, `orders/checkout-session/:cartId`.

## Running it locally

You need Node.js 18.10 or newer (Angular 16 also supports Node 16.14) and npm.

```bash
npm install
npm start
```

`npm start` runs `ng serve`, and the app is then on `http://localhost:4200`.

Other scripts:

```bash
npm run build   # production build into dist/app
npm test        # Karma unit tests
```

The checkout call sends `http://localhost:4200` as its return URL, so keep the dev server on that port if you want to walk through the payment flow.

## Project structure

```
src/app/
  core/
    guard/           auth.guard.ts
    interceptors/    my-http.interceptor.ts (token), loding.interceptor.ts (spinner)
    interface/       Product, Categorie and Brand types
    pipe/            search.pipe.ts, cut-text.pipe.ts
    services/        auth, cart, wishlist, product and forgot-password services
  components/        one folder per page, plus navbar, footer and not-found
  layouts/           blank-layout (shop shell), auth-layout (login and register)
  app-routing.module.ts   routes; every page component is lazy loaded
  app.module.ts           root module and interceptor providers
src/assets/image/    slider images, logo and icons
docs/                compiled production build kept in the repository
```

## Notes and current limits

- `allorders` is still a placeholder component, so order history is not implemented.
- The API base URL is hardcoded in each service instead of coming from an environment file.
- The unit test files are the ones Angular generated per component; they are not written against the app's real behaviour.
