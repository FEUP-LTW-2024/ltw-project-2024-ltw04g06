# DABintage: second-hand marketplace

A full-stack marketplace for buying and selling pre-loved items, written in plain PHP, SQLite and vanilla JavaScript without any framework.

<p align="center">
  <img src="docs/media/hero.gif" alt="Browsing the catalogue, filtering by category, opening items, the cart and live chat" width="800">
</p>

## About

DABintage is a web app where anyone can sign up, list second-hand items for sale, browse and filter what others are selling, chat with sellers, and check out a shopping cart. Once an item is sold, the seller gets a printable shipping form.

It was built as the group project for **LTW (Web Languages and Technologies)** at **FEUP (Faculty of Engineering, University of Porto)**, 2nd year, spring 2024. The team had three students and spent about five weeks on it, from the first mockups in April to the final delivery in May 2024.

## Features

**As a user**
- Register, log in and out, and edit your profile (name, username, email, password, picture, "about me")
- List items for sale with a photo, category, brand, model, size, condition and price, then edit them later
- Track your items by status: available, sold or purchased
- Browse the catalogue by category or with the search bar, with filters for category, condition, size and price range
- Like items to add them to a wishlist (AJAX, no page reload)
- Add items to a cart and check out with a simulated credit-card payment
- Message other users. Conversations load and messages send asynchronously
- As a seller, open a sold item to see the buyer and print a shipping form with buyer, seller, product and delivery details

**As an admin**
- Promote users to admin or delete accounts
- Add or remove item categories, conditions and sizes

**Demo accounts** (from the seed data)

| Username | Password | Role |
|---|---|---|
| `john_doe` | `john_doe1` | Admin |
| `alice_wonderland` | `alice_wonder1` | User |

## Gallery

<table>
  <tr>
    <td><img src="docs/media/screenshots/02-home.png" alt="Home page" width="400"></td>
    <td><img src="docs/media/screenshots/04-item-page.png" alt="Item page" width="400"></td>
    <td><img src="docs/media/screenshots/08-messages.png" alt="Messages" width="400"></td>
  </tr>
  <tr>
    <td align="center">Home: top sellers and the catalogue</td>
    <td align="center">Item page</td>
    <td align="center">Buyer–seller chat</td>
  </tr>
  <tr>
    <td><img src="docs/media/screenshots/06-cart.png" alt="Cart" width="400"></td>
    <td><img src="docs/media/screenshots/07-checkout.png" alt="Checkout" width="400"></td>
    <td><img src="docs/media/screenshots/12-shipping-form.png" alt="Shipping form" width="400"></td>
  </tr>
  <tr>
    <td align="center">Shopping cart</td>
    <td align="center">Simulated payment</td>
    <td align="center">Printable shipping form</td>
  </tr>
  <tr>
    <td><img src="docs/media/screenshots/09-sell-item.png" alt="Sell an item" width="400"></td>
    <td><img src="docs/media/screenshots/10-profile.png" alt="Profile" width="400"></td>
    <td><img src="docs/media/screenshots/14-admin.png" alt="Admin panel" width="400"></td>
  </tr>
  <tr>
    <td align="center">Listing a new item</td>
    <td align="center">Profile and own listings</td>
    <td align="center">Admin panel</td>
  </tr>
</table>

<details>
<summary>More screenshots</summary>

<table>
  <tr>
    <td><img src="docs/media/screenshots/01-sign-in.png" alt="Sign in" width="400"></td>
    <td><img src="docs/media/screenshots/03-category-filter.png" alt="Category filter" width="400"></td>
    <td><img src="docs/media/screenshots/05-wishlist.png" alt="Wishlist" width="400"></td>
  </tr>
  <tr>
    <td align="center">Sign in</td>
    <td align="center">Category filter</td>
    <td align="center">Wishlist</td>
  </tr>
  <tr>
    <td><img src="docs/media/screenshots/11-sold-item.png" alt="Sold item" width="400"></td>
    <td><img src="docs/media/screenshots/13-settings.png" alt="Settings" width="400"></td>
    <td><img src="docs/media/screenshots/15-mobile.png" alt="Mobile view" width="200"></td>
  </tr>
  <tr>
    <td align="center">Sold item: seller and buyer</td>
    <td align="center">Profile settings</td>
    <td align="center">Narrow and mobile layout</td>
  </tr>
</table>

**Original mockups** (designed before implementation):

<table>
  <tr>
    <td><img src="docs/media/screenshots/mockups/01-log-in.png" alt="Log in mockup" width="260"></td>
    <td><img src="docs/media/screenshots/mockups/02-sign-up.png" alt="Sign up mockup" width="260"></td>
    <td><img src="docs/media/screenshots/mockups/03-main-page.png" alt="Main page mockup" width="260"></td>
  </tr>
  <tr>
    <td><img src="docs/media/screenshots/mockups/04-view-item.png" alt="View item mockup" width="260"></td>
    <td><img src="docs/media/screenshots/mockups/05-sell-item.png" alt="Sell item mockup" width="260"></td>
    <td><img src="docs/media/screenshots/mockups/06-profile.png" alt="Profile mockup" width="260"></td>
  </tr>
</table>
</details>

## Tech stack and highlights

**Stack:** PHP 8 (no framework), SQLite through PDO, vanilla JavaScript (XHR and `fetch`), and hand-written HTML and CSS.

- **Security measures:**
  - CSRF tokens on every state-changing form, checked in each action
  - Prepared statements for all SQL queries
  - Passwords hashed with bcrypt (`password_hash`, cost 12)
  - Output escaped with `htmlspecialchars`
  - Server-side validation of all input, including the checkout form (`database/validate_input.php`)
- **Asynchronous UI without a framework.** Wishlist likes, the chat and checkout talk to the server over AJAX. User text is HTML-escaped on the client and again on the server.
- **Relational data model.** It has 15 tables (users, items, images, categories, sizes, conditions, statuses, wishlists, carts, messages, shipping forms and more), with foreign keys and cascading rules. The database seeds itself from `populate.sql` the first time anyone opens the site.
- **Admin-managed lookup tables.** Categories, conditions and sizes are database rows managed from the admin panel, not hard-coded values.
- **Design first.** The UI was mocked up before any code was written. The mockups are kept in the gallery above.

## Architecture

The app uses the PHP structure taught in the course. Pages render views, forms post to actions, and both go through model classes to SQLite.

```mermaid
flowchart LR
  B[Browser] -->|GET| P[pages/*.php]
  P --> T[templates/*.php<br/>view functions]
  B -->|POST / AJAX| A[actions/*.php<br/>CSRF check + validation]
  A -->|redirect| P
  P --> C[classes/*.class.php<br/>User, Item, Message, ShoppingCart…]
  A --> C
  C --> D[(SQLite<br/>database/create.db)]
```

```
actions/     form and AJAX endpoints (sign-in, add item, buy cart, send message, …)
classes/     model classes wrapping the SQL (one per entity) + Session
pages/       entry points, one per screen
templates/   functions that render HTML for each screen
database/    schema (create.sql), seed data (populate.sql), DB connection, input validation
css/ js/     per-page styles and scripts
images/      seed item and profile pictures, plus user uploads
docs/        media for this README (screenshots, mockups, UML)
```

<details>
<summary>UML class diagram</summary>
<p align="center"><img src="docs/media/diagrams/uml.png" alt="UML diagram" width="700"></p>
</details>

## Build and run

**Requirements:** PHP 8 with the `pdo_sqlite` extension. There's nothing else to install or build.

```bash
git clone https://github.com/FEUP-LTW-2024/ltw-project-2024-ltw04g06.git
cd ltw-project-2024-ltw04g06
php -d output_buffering=4096 -S localhost:9000
```

Then open <http://localhost:9000/pages/signIn.php> and log in with one of the [demo accounts](#features).

**Without PHP installed,** you can use Docker. The official image already includes `pdo_sqlite`:

```bash
docker run --rm -p 9000:9000 -v "$PWD":/app -w /app php:8.3-cli \
  php -d output_buffering=4096 -d display_errors=0 -S 0.0.0.0:9000
```

Notes:
- `output_buffering` is needed because a few actions print output before sending their redirect header. A typical `php.ini` turns it on, but the CLI server's default doesn't.
- The SQLite database (`database/create.db`) is committed and gets modified as you use the site. To reset it, run `git checkout database/create.db`.

## Credits

| Member | Main contributions |
|---|---|
| **Alexandre Costa** (me) | First UI mockups, the purchase flow and cart checkout, shipping forms (view, edit, print), the admin page, and AJAX wishlist likes |
| Beatriz Bernardo ([@beatrizbernardoo](https://github.com/beatrizbernardoo)) | Selling and editing items (with images), the shopping cart, the wishlist, and the active-item page |
| Diana Nunes ([@dimochii](https://github.com/dimochii)) | Database schema and seed data, most of the model classes and actions (auth, account settings, messages, cart, filters), input validation, and admin functionality |

Course: LTW, Web Languages and Technologies (FEUP), 2023/24.

## Links

- Repository: <https://github.com/FEUP-LTW-2024/ltw-project-2024-ltw04g06>
- Short clip: [`docs/media/clips/browse-and-chat.mp4`](docs/media/clips/browse-and-chat.mp4)
- There's no live demo or report; everything lives in this repository.
