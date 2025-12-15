## Fake Store Cart - React (CDN) + Tailwind

This is a small ReactJS application that uses the Fake Store API to display products and lets the user add/remove items from a cart shown inside a modal.

### Features

- **Product listing**: Products are fetched from `https://fakestoreapi.com/products` and displayed with image, title, price, category and rating.
- **Add to Cart**: Each card has an **Add to Cart** button.
- **Duplicate protection**: If an item is already in the cart, an alert is shown with the message **"Item already added to the cart"**.
- **Navbar cart badge**: The navbar shows the current number of items in the cart.
- **Cart modal**:
  - Opens when the **Cart** button in the navbar is clicked.
  - Shows all items currently added to the cart.
  - Each item has a **Remove from Cart** button that removes it from the cart.
- **Responsive layout**: Uses Tailwind CSS utility classes to adapt the grid and modal to desktop and mobile screens.

### Tech Stack

- **ReactJS** (via CDN)
- **JavaScript (ES6+)**
- **HTML** and **Tailwind CSS** (via CDN) for styling

### How to Run

1. Open the `cart-app` folder.
2. Double-click `index.html` and open it in any modern browser (Chrome, Edge, Firefox, etc.).
3. Make sure you are online, because this page:
   - Fetches data from the Fake Store API.
   - Loads React, ReactDOM, Babel and Tailwind from CDNs.

### Implementation Notes

- **State management**:
  - `products` – list of products fetched from the API.
  - `cartItems` – array of products currently in the cart.
  - `isCartOpen` – controls whether the cart modal is visible.
  - `loading` / `error` – manage loading and error states for the fetch.
- **Props usage**:
  - `Navbar` receives `cartCount` and `onOpenCart`.
  - `ProductCard` receives `product` and `onAddToCart`.
  - `CartModal` receives `isOpen`, `items`, `onClose` and `onRemove`.
- **Cart logic**:
  - Before adding an item, we check if it already exists in `cartItems` (using `id`).
  - If it exists, `alert("Item already added to the cart")` is called.
  - Removing uses `filter` to create a new list without the removed item.


