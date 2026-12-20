<div align="center">

# 👟 Future Fits

**A futuristic clothing and footwear e-commerce platform with a customer store and an admin panel.**

![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-A52A2A.svg?style=for-the-badge&logo=mongoose&logoColor=white)

[🛍️ Client Live Link](https://future-fits-client.vercel.app)
&nbsp;&nbsp;&nbsp;
[🛠️ Admin Live Link](https://future-fits-admin.vercel.app)

</div>

---

## 📖 Overview

Future Fits is a full-stack MERN e-commerce website. Customers can browse a collection of futuristic clothing and footwear, sort products, add them to a cart, pay securely and track their orders. Admins use a separate panel to add products, upload images, manage inventory and update order status.

The project has three parts:

| Part | Purpose |
| --- | --- |
| **Client** | The shopping website for customers |
| **Admin** | The dashboard for managing products and orders |
| **Backend** | The REST API, database and authentication |

## 📸 Screenshots

<!-- TODO: add your own screenshots to a `screenshots/` folder in this repo -->

| Home Page | Product Page |
| --- | --- |
| ![Home](./image1.png) | ![Product](./image2.png) |

| Cart and Checkout | Admin Panel |
| --- | --- |
| ![Cart](./image3.png) | ![Admin](./image4.png) |

## ⚡ Main Features

**Customer side**
- Futuristic clothing and footwear collection with smooth animations.
- Advanced product sorting and a seamless cart system.
- Latest Collections and Best Seller sections with interactive banners.
- Secure online payment and order placement.
- Order tracking with detailed status updates.

**Admin side**
- Add products and upload product images.
- Manage inventory and all orders.
- Update order status so customers are informed in real time.
- Protected with authentication and security measures.

## 🛠️ Main Technologies

| Technology | Used for |
| --- | --- |
| **React.js** | Building the client and admin user interfaces |
| **Tailwind CSS** | Fast, responsive styling |
| **Node.js and Express.js** | Backend server and REST API |
| **MongoDB and Mongoose** | Database and data models |
| **Stripe** | Online payments |
| **Cloudinary** | Storing and serving product images |
| **JWT and Bcrypt** | Authentication and password security |
| **Framer Motion** | Page and element animations |
| **Vercel** | Hosting the live apps |

## 📦 Dependencies

**Admin panel** (from `admin/package.json`)

| Package | Version | Purpose |
| --- | --- | --- |
| `react` / `react-dom` | ^18.3.1 | UI library |
| `react-router-dom` | ^7.0.0 | Page routing |
| `axios` | ^1.7.7 | API requests to the backend |
| `react-icons` | ^5.3.0 | Icons |
| `react-toastify` | ^10.0.6 | Success and error notifications |
| `tailwindcss`, `postcss`, `autoprefixer` | ^3.4.15 / ^8.4.49 / ^10.4.20 | Styling |
| `vite` and `@vitejs/plugin-react` | ^5.4.10 / ^4.3.3 | Fast dev server and build tool |
| `eslint` and plugins | ^9.13.0 | Code quality checks |

**Client**

| Package | Purpose |
| --- | --- |
| `react`, `react-router-dom` | UI and routing |
| `tailwindcss` | Styling |
| `framer-motion` | Animations |
| `axios` | API requests |
| `react-icons` | Icons |
| `react-toastify` | Notifications |

**Backend**

| Package | Purpose |
| --- | --- |
| `express` | Web server and routes |
| `mongoose` | MongoDB models and queries |
| `jsonwebtoken` | Login tokens (JWT) |
| `bcrypt` | Password hashing |
| `validator` | Validating input such as emails |
| `multer` | Handling image uploads |
| `cloudinary` | Storing uploaded images |
| `stripe` | Payment processing |
| `cors` | Allowing the client and admin to call the API |
| `dotenv` | Loading environment variables |

## 🤔 Why These Technologies?

- **React:** component-based, so shared parts like product cards, the cart and forms are written once and reused in both client and admin.
- **Tailwind CSS:** quick, consistent and responsive styling without writing large CSS files.
- **Express and Node.js:** a simple way to build a REST API using the same language (JavaScript) as the frontend.
- **MongoDB and Mongoose:** flexible documents fit products with different sizes and details, and Mongoose adds structure and validation.
- **JWT and Bcrypt:** JWT keeps users and admins logged in safely, and Bcrypt makes sure passwords are never stored as plain text.
- **Stripe:** a trusted payment service, so card details are never handled by my own server.
- **Cloudinary and Multer:** Multer receives the image upload, and Cloudinary stores it, so images are not saved on the server.
- **Framer Motion:** makes smooth, attractive animations easy.
- **Vite:** much faster to start and build than older tools.
- **Vercel:** free, quick deployment for the client and admin apps.

## 🧩 Challenges This Project Solves

- **A real online shopping experience:** customers can browse, sort, add to cart, pay and track an order in one place.
- **Managing the store without touching code:** the admin panel lets the owner add products, upload images and update orders.
- **Keeping customers informed:** order status updates let customers see where their order is.
- **Protecting data and payments:** hashed passwords, token-based login and Stripe keep user data and payments safe.
- **Controlled access:** only logged-in admins can change products or orders.

## 🔥 Challenges I Faced

### 1. CORS errors when the client and admin called the backend

- **Problem:** When the client and the admin panel tried to call the backend API, the browser blocked the requests with a CORS error, even though the API worked fine when tested separately.
- **What I tried:** I read the error in the browser console and learned that the client, the admin and the backend run on different origins (different ports locally and different domains when deployed), so the browser blocks the requests by default.
- **Solution:** I added the `cors` middleware to the Express server and allowed the client and admin origins. I also made sure custom headers, such as the one used for the login token, were allowed.
- **What I learned:** CORS is enforced by the browser, and the backend must explicitly say which origins and headers it accepts. The allowed origins also need to be updated when the apps are deployed.

### 2. Uploading product images with Multer and Cloudinary

- **Problem:** Product images could not be uploaded from the admin panel the same way normal JSON data is sent.
- **What I tried:** I looked at how file uploads work and found that images must be sent as `multipart/form-data`, which Express cannot read by default.
- **Solution:** In the admin panel I sent the product data and images using `FormData`. On the backend, I used **Multer** to receive the files, uploaded them to **Cloudinary**, and saved only the returned image URLs in MongoDB. I also had to keep the form field names the same on the frontend and in the Multer setup, and load the Cloudinary keys from the `.env` file.
- **What I learned:** Files and JSON are handled differently, and storing images on a service like Cloudinary keeps the server light and the images fast to load.

### 3. Setting up Stripe payments and confirming the order

- **Problem:** Connecting online payments was difficult, and I also had to make sure an order was only treated as paid after the payment actually succeeded.
- **What I tried:** I followed the Stripe documentation step by step and tested the flow with Stripe's test mode.
- **Solution:** The backend creates the Stripe payment session with the order items, and the customer is sent to Stripe to pay. After returning to the website, the backend checks the payment result with Stripe before marking the order as paid, instead of trusting the redirect alone. The secret key stays on the backend only.
- **What I learned:** A redirect back to the website does not prove that a payment worked, so the result must be verified on the server. Secret keys must never be exposed in the frontend.

### 4. JWT login and protecting admin routes

- **Problem:** Anyone could call the admin API routes directly, so only logged-in admins should be allowed to add products or change order status.
- **What I tried:** I learned how token-based login works and how middleware can check a request before it reaches a route.
- **Solution:** After a successful login, the backend creates a **JWT** and sends it to the frontend. The frontend sends the token with every protected request, and an authentication middleware verifies it. Requests with a missing, invalid or expired token are rejected, and admin-only routes check that the user is an admin. Passwords are hashed with Bcrypt.
- **What I learned:** Hiding a page in the frontend is not enough, because the real protection must be done on the backend with middleware.

## 🔧 Run Locally

**Requirements:** [Node.js](https://nodejs.org/), npm, a [MongoDB](https://www.mongodb.com/) database (local or Atlas), a [Cloudinary](https://cloudinary.com/) account and a [Stripe](https://stripe.com/) account.

1. **Clone the repository**

   ```bash
   git clone https://github.com/nazmuldebugs/newfuturefit.git
   cd newfuturefit
   ```

2. **Install dependencies in each folder**

   ```bash
   cd backend && npm install
   cd ../client && npm install
   cd ../admin && npm install
   ```

3. **Create a `.env` file in each folder**

   Backend needs values such as: MongoDB connection string, JWT secret, Cloudinary keys, Stripe secret key, and the admin email and password.
   Client and admin need the backend URL (and the Stripe public key for the client).

4. **Start the apps** (each in its own terminal)

   ```bash
   # Backend
   cd backend && npm run server

   # Client
   cd client && npm run dev

   # Admin
   cd admin && npm run dev
   ```

   Vite shows the local address in the terminal, for example `http://localhost:5173`.

**Admin scripts**

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run lint` | Checks the code with ESLint |
| `npm run preview` | Previews the production build |

## 🔗 Links

- 🛍️ Client: [future-fits-client.vercel.app](https://future-fits-client.vercel.app)
- 🛠️ Admin: [future-fits-admin.vercel.app](https://future-fits-admin.vercel.app)
- 💻 Source code: [github.com/nazmuldebugs/newfuturefit](https://github.com/nazmuldebugs/newfuturefit)
- 📧 Contact: srshuvo6567@gmail.com
- 🔗 LinkedIn: [linkedin.com/in/nazmulhassanshuvo](https://www.linkedin.com/in/nazmulhassanshuvo)