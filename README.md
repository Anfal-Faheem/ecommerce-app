E-Commerce Frontend Application
A responsive E-Commerce frontend application built with React.js and Tailwind CSS.

 --------Tech Stack
Framework: React.js (Vite)
Styling: Tailwind CSS v4
Routing: React Router DOM
Icons: Lucide React
State Management: React Context API
---------Features Implemented
Pages
-Home Page - Hero section and featured products
-Shop Page - Product listing with search functionality
-Product Details Page - Detailed view of individual products
-Cart Page - Shopping cart with quantity management
-Login/Signup Page - User authentication UI
Components
-Navbar (with cart count)
-Footer
-Product Card
-Button (Primary, Outline, Danger variants)
-Rating Component
-Search Bar
-Cart Item
---------Functional Requirements
✅ Add to Cart
✅ Remove from Cart
✅ Update product quantity
✅ Search/Filter products
✅ Responsive design (Mobile & Desktop)
✅ Local Storage persistence for cart data
--------Getting Started
-Prerequisites
-Node.js installed
---------Installation
-Clone the repository
git clone <your-repo-url>
---------Navigate to project folder
cd commerce-app
---------Install dependencies
npm install
---------Install Tailwind CSS (if not installed)
npm install -D tailwindcss postcss autoprefixer
npm install @tailwindcss/postcss
---------Configure Tailwind
Create postcss.config.js in root:
export default {
  plugins: {
    '@tailwindcss/postcss': {},
    autoprefixer: {},
  },
}

Update src/index.css:
@import "tailwindcss";

----------Run the Application
npm run dev
Open http://localhost:5173 in your browser.

----------Project Structure
src/
├── components/
│   ├── ui/           (Button, Rating)
│   ├── layout/       (Navbar, Footer)
│   └── features/     (ProductCard)
├── context/          (CartContext)
├── data/             (products.js)
├── pages/            (Home, Shop, ProductDetails, Cart, Login)
├── App.jsx
└── main.jsx

-----------Dependencies
-react
-react-dom
-react-router-dom
-lucide-react
-tailwindcss
-@tailwindcss/postcss