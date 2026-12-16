# Blend Shop

Blend Shop is an online shopping application built with **Next.js, React, TypeScript, and Tailwind CSS**.

The application allows users to browse products, search and sort the product catalogue, view individual product details, manage a shopping cart, and complete a simple checkout flow.

**Live Demo:** https://juliesunde-jsframework.netlify.app/

## Features

### Product Browsing
- Fetches products from the Noroff Online Shop API.
- Displays products in a responsive grid.
- Shows product images, ratings, tags, prices, and discounts.
- Displays discount percentages for products on sale.

### Search and Sorting
- Search products by name.
- Sort products by:
  - Recommended
  - Price: Low to High
  - Price: High to Low
  - Highest Rated
  - Name: A to Z

### Product Details
Each product has its own details page displaying:
- Product image, title, and description.
- Price and discount information.
- Rating and tags.
- Customer reviews.
- Add to Cart button.

### Shopping Cart
Users can:
- Add products to the cart.
- Increase or decrease product quantities.
- Remove products.
- Clear the cart during checkout.
- View the total number of items and total price.
- See total savings from discounted products.

Cart data is stored in `localStorage`, allowing it to persist when navigating between pages or refreshing the browser.

### Checkout
The checkout flow includes:
- Order summary.
- Total items and savings.
- Free shipping.
- Total price.
- Checkout confirmation page.

After checkout, users receive a confirmation message.

### Contact Page
The contact page includes a form with validation for:
- Full name.
- Email address.
- Subject.
- Message.

Validation messages are displayed when input does not meet the required criteria. A success toast notification is shown when the form is submitted successfully.

### Notifications
Toast notifications provide feedback for actions such as:
- Adding products to the cart.
- Removing products.
- Submitting the contact form.

### Responsive Design
The application is designed for mobile devices, tablets, and desktop screens. The navigation includes a mobile dropdown menu for smaller screens.

## Improvements Made

The project was refined to improve consistency, usability, and code readability.

- **Consistent product cards:** Improved card heights and alignment by reserving space for product titles and tags and aligning prices.
- **More compact product pages:** Adjusted product images and spacing to create a more balanced layout and make important information and the Add to Cart button easier to reach.
- **Code consistency:** Used Prettier to format the codebase consistently and improve readability and maintainability.

## Technologies

- Next.js
- React
- TypeScript
- Tailwind CSS
- Next/Image
- Next/Link
- React Hooks
- localStorage
- Noroff Online Shop API

## API

Products are retrieved from the Noroff Online Shop API:

`https://v2.api.noroff.dev/online-shop`

Individual products are retrieved using:

`https://v2.api.noroff.dev/online-shop/{id}`

The API logic is located in:

`src/lib/api.ts`

## Getting Started

Make sure Node.js and npm are installed.

Clone the repository and install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server. |
| `npx tsc --noEmit` | Checks for TypeScript errors. |
| `npm run lint` | Runs ESLint. |
| `npm run build` | Creates an optimized production build. |

### Testing

The following checks were run successfully before submission:

- `npx tsc --noEmit`
- `npm run lint`
- `npm run build`

## User Flow

1. Open the shop.
2. Browse available products.
3. Search for a product or sort the product list.
4. Select a product.
5. View the product details.
6. Add the product to the cart.
7. Open the cart.
8. Adjust quantities or remove products.
9. Review the order summary.
10. Proceed to checkout.
11. View the checkout confirmation.
12. Continue shopping.

## Error Handling

The application includes an error page at `src/app/error.tsx`, which displays a user-friendly message if an unexpected error occurs.

A loading page is also included at `src/app/loading.tsx`.

## Accessibility and Responsive Design

The interface uses Tailwind CSS responsive utilities to adapt to different screen sizes. The product grid, navigation, product details, cart, and contact form are designed to work across mobile devices, tablets, and desktop screens.

## Deployment

The application is deployed and available here:

https://juliesunde-jsframework.netlify.app/

For production builds, run:

```bash
npm run build
```

## Author

Created as part of the Noroff Front-End Development JavaScript Frameworks coursework.

## License

This project was created for educational purposes.
