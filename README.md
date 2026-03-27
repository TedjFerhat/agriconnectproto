# AgriConnect DZ 🌾

AgriConnect DZ is a modern, professional-grade agricultural marketplace MVP tailored specifically for the Algerian agricultural sector. It connects farmers, agri-businesses, and buyers, fostering an authentic and accessible digital ecosystem for agricultural goods, from fresh produce to livestock and farming equipment.

## ✨ Key Features

- **Multi-Role User Ecosystem:** Users can register as a *Farmer (Agriculteur)*, *Agri-Business*, or *Buyer (Acheteur)*, tailoring the experience to their specific needs.
- **Rich Product Catalog:** A localized, authentic catalog featuring Algerian products like *Deglet Nour Dates*, *Ouled Djellal Sheep*, *Spunta Potatoes*, and local olive oils. Products are categorized logically (Vegetables, Fruits, Grains, Livestock, Dairy, Equipment, Fertilizers, Olives).
- **Bilingual Product Listings:** Product listings and categories support bilingual titling (Arabic / French) making it accessible to the local user base.
- **Freemium Marketplace Model:** Non-premium users have a structured "3-action limit" to encourage upgrading, featuring redirection to a premium subscription page for monetization.
- **Detailed Product & Seller Profiles:** Dedicated dynamic pages for each product listing and auto-generated seller profiles derived from user behavior.
- **Premium UI/UX:** Earthy, professional design utilizing modern typography (*DM Sans* & *Playfair Display*) moving away from generic templates to a custom, trustworthy aesthetic built with pure CSS.

## 🛠️ Technology Stack

- **Frontend Framework:** React.js (v18+)
- **Build Tool:** Vite
- **Routing:** React Router DOM
- **Icons:** Lucide React
- **Styling:** Vanilla CSS (Custom Design System in `index.css`)
- **State Management & Persistence:** React Context API & `localStorage` (Mock data implementation for the MVP)

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

Ensure you have Node.js and npm installed on your system.

### Installation

1. Clone the repository or extract the project folder.
2. Open your terminal and navigate to the root directory of the application:
   ```bash
   cd agriconnect-web
   ```
3. Install the required dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open your browser and navigate to the local URL provided by Vite (usually `http://localhost:5173`).

## 🧪 Testing and Usage Guide

Because this application is currently an MVP, it utilizes the browser's **`localStorage`** to persist data, simulate a real database, and demonstrate state changes.

### 1. Resetting Mock Data
If you need to refresh the initial product catalog (the mock data) after deleting items, or if the images appear broken, simply clear your local storage:
- **Chrome / Edge:** Press `F12` to open DevTools -> Go to the **Application** tab -> **Local Storage** -> **`http://localhost:5173`** -> Right-click and **Clear**.
- Refresh the page, and the application will re-seed its fresh state from `src/data/mockData.js`.

### 2. Creating an Account
- Click **Connexion / S'inscrire** in the Navbar.
- Choose your desired account type (Agriculteur, Acheteur, etc.).
- The app will log you in immediately.

### 3. Creating a Listing
- Once logged in, click the **+ Créer une annonce** (Create Listing) button in the navigation.
- Fill out the form fields. The new product will instantly appear on the marketplace feed and will be saved in your browser storage.

### 4. Testing the Freemium Limit
- As a newly registered standard user, attempt to perform multiple actions (e.g., viewing farmer contact information, trying to send messages).
- After your 3rd action, the application will redirect you to an **Upgrade Premium** page, demonstrating the monetization workflow.

## 📁 Key Project Structure

```text
src/
├── components/          # Reusable UI components (Navbar, Footer, ProductCards, Modal, etc.)
├── context/             # React Context providers (AuthContext for user sessions and permissions)
├── data/                # Initial seed data for the MVP
│   └── mockData.js      # Contains all preset Algerian products, sellers, and ad banners
├── pages/               # Application route views (Home, ProductDetail, CreateListing, Login, Premium)
├── App.jsx              # Main routing and layout wrapper
└── index.css            # Global CSS variables, design system tokens, and typography
```

## 📋 Next Steps (Future Development)

- **Backend Integration:** Replace `localStorage` with a robust backend (Node.js/Express) and Database (MongoDB/PostgreSQL).
- **Real Chat System:** Integrate a socket-based real-time chat between buyers and sellers.
- **Admin Dashboard:** Administrative panel to verify sellers and moderate marketplace listings.

---
*Developed for the Algerian Agricultural Community.*
