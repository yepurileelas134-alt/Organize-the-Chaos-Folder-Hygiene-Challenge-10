# Project Structure

## Move 1 — Current State

### Flat `src/` file list (30 files)

```
src/
├── App.jsx
├── Button.jsx
├── CartItem.jsx
├── CartSummary.jsx
├── CheckoutModal.jsx
├── Dashboard.jsx
├── EmptyState.jsx
├── ErrorMessage.jsx
├── LoginForm.jsx
├── LogoutButton.jsx
├── Modal.jsx
├── Navbar.jsx
├── OrderCard.jsx
├── OrdersList.jsx
├── ProductCard.jsx
├── ProductList.jsx
├── Spinner.jsx
├── apiClient.js
├── cartService.js
├── formatCurrency.js
├── index.css
├── loginService.js
├── main.jsx
├── ordersService.js
├── productsService.js
├── truncateText.js
├── useCart.js
├── useDebounce.js
├── useLogin.js
└── useProducts.js
```

### Time-to-find estimate

**How long to find cart checkout logic?** ~45 minutes.

A new engineer would need to grep for "checkout", "submitOrder", or "cart" across 30 flat files with no folder hints. `CheckoutModal.jsx`, `cartService.js`, and `CartSummary.jsx` all participate in checkout — but nothing in the file names or folder structure tells you which file actually makes the API call (`cartService.js` → `submitOrder`). You would likely open 4–6 wrong files before finding the right one.

---

## Move 2 — File Mapping (Move Plan)

| File | Destination | Category |
|------|-------------|----------|
| LoginForm.jsx | features/auth/LoginForm.jsx | auth feature |
| LogoutButton.jsx | features/auth/LogoutButton.jsx | auth feature |
| loginService.js | features/auth/loginService.js | auth feature |
| useLogin.js | features/auth/useLogin.js | auth feature |
| CartItem.jsx | features/cart/CartItem.jsx | cart feature |
| CartSummary.jsx | features/cart/CartSummary.jsx | cart feature |
| CheckoutModal.jsx | features/cart/CheckoutModal.jsx | cart feature |
| cartService.js | features/cart/cartService.js | cart feature |
| useCart.js | features/cart/useCart.js | cart feature |
| ProductCard.jsx | features/products/ProductCard.jsx | products feature |
| ProductList.jsx | features/products/ProductList.jsx | products feature |
| productsService.js | features/products/productsService.js | products feature |
| useProducts.js | features/products/useProducts.js | products feature |
| Dashboard.jsx | features/orders/Dashboard.jsx | orders feature |
| OrderCard.jsx | features/orders/OrderCard.jsx | orders feature |
| OrdersList.jsx | features/orders/OrdersList.jsx | orders feature |
| ordersService.js | features/orders/ordersService.js | orders feature |
| Button.jsx | components/Button.jsx | **SHARED** — used by auth, products, cart |
| Modal.jsx | components/Modal.jsx | **SHARED** — used by cart checkout |
| Spinner.jsx | components/Spinner.jsx | **SHARED** — used by auth, products, orders |
| ErrorMessage.jsx | components/ErrorMessage.jsx | **SHARED** — used by products, orders |
| EmptyState.jsx | components/EmptyState.jsx | **SHARED** — used by cart, orders |
| Navbar.jsx | components/Navbar.jsx | **SHARED** — app shell used by all features |
| useDebounce.js | hooks/useDebounce.js | **SHARED** — used by products search |
| formatCurrency.js | utils/formatCurrency.js | **SHARED** — used by products, cart, orders |
| truncateText.js | utils/truncateText.js | **SHARED** — used by products |
| apiClient.js | services/apiClient.js | **SHARED** — base API client for all services |
| App.jsx | App.jsx | root entry (stays) |
| main.jsx | main.jsx | root entry (stays) |
| index.css | index.css | global styles (stays) |

---

## Move 3 — Shared Files Summary

| Shared folder | Files |
|---------------|-------|
| `components/` | Button.jsx, Modal.jsx, Spinner.jsx, ErrorMessage.jsx, EmptyState.jsx, Navbar.jsx |
| `hooks/` | useDebounce.js |
| `utils/` | formatCurrency.js, truncateText.js |
| `services/` | apiClient.js |

---

## Move 4 — Target Folder Tree

```
src/
├── features/
│   ├── auth/
│   │   ├── LoginForm.jsx
│   │   ├── LogoutButton.jsx
│   │   ├── loginService.js
│   │   └── useLogin.js
│   ├── cart/
│   │   ├── CartItem.jsx
│   │   ├── CartSummary.jsx
│   │   ├── CheckoutModal.jsx
│   │   ├── cartService.js
│   │   └── useCart.js
│   ├── products/
│   │   ├── ProductCard.jsx
│   │   ├── ProductList.jsx
│   │   ├── productsService.js
│   │   └── useProducts.js
│   └── orders/
│       ├── Dashboard.jsx
│       ├── OrderCard.jsx
│       ├── OrdersList.jsx
│       └── ordersService.js
├── components/
│   ├── Button.jsx
│   ├── EmptyState.jsx
│   ├── ErrorMessage.jsx
│   ├── Modal.jsx
│   ├── Navbar.jsx
│   └── Spinner.jsx
├── hooks/
│   └── useDebounce.js
├── utils/
│   ├── formatCurrency.js
│   └── truncateText.js
├── services/
│   └── apiClient.js
├── App.jsx
├── main.jsx
└── index.css
```
