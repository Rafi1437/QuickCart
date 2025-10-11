# QuickCart 🛒

A modern, full-stack e-commerce platform built with Next.js 15, featuring user authentication, product management, shopping cart, order processing, and a dedicated seller dashboard.

## 🚀 Tech Stack

### Frontend
- **Next.js 15.1.6** - React framework with App Router
- **React 19** - UI library
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **React Hot Toast** - Toast notifications

### Backend
- **Next.js API Routes** - Serverless API endpoints
- **MongoDB Atlas** - Cloud database via Mongoose ODM
- **Clerk** - Authentication and user management
- **Inngest** - Background job processing and event orchestration
- **Cloudinary** - Image upload and storage

### Key Features
- ✅ User authentication with Clerk (sign up, sign in, profile management)
- ✅ Role-based access control (Buyer/Seller)
- ✅ Product catalog with categories and search
- ✅ Shopping cart with real-time updates
- ✅ Order management and tracking
- ✅ Seller dashboard for product and order management
- ✅ Address management
- ✅ Newsletter subscription
- ✅ Responsive design for mobile and desktop
- ✅ Background job processing with Inngest
- ✅ Image upload to Cloudinary

---

## 📋 Prerequisites

Before running this project, ensure you have:

- **Node.js** (v18 or higher)
- **npm** or **yarn** or **pnpm**
- **MongoDB Atlas** account (or local MongoDB)
- **Clerk** account for authentication
- **Cloudinary** account for image storage
- **Inngest** account for background jobs

---

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd QuickCart
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Environment Variables

Create a `.env.local` file in the root directory (or rename `.env` to `.env.local` for security):

```env
# ---------- Public Environment Variables ----------
NEXT_PUBLIC_CURRENCY=$
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# ---------- Private Environment Variables ----------
MONGODB_URI=your_mongodb_connection_string
CLERK_SECRET_KEY=your_clerk_secret_key

# Inngest Setup 
INNGEST_SIGNING_KEY=your_inngest_signing_key
INNGEST_EVENT_KEY=your_inngest_event_key

# Cloudinary 
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### Getting API Keys:

**MongoDB:**
1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster and get connection string
3. Format: `mongodb+srv://username:password@cluster.mongodb.net`

**Clerk:**
1. Sign up at [Clerk.com](https://clerk.com)
2. Create a new application
3. Get keys from Dashboard → API Keys
4. **Important:** Set user role in Clerk Dashboard → Users → Select User → Metadata → Public Metadata:
   ```json
   { "role": "seller" }
   ```
   (For seller access)

**Cloudinary:**
1. Sign up at [Cloudinary.com](https://cloudinary.com)
2. Get credentials from Dashboard

**Inngest:**
1. Sign up at [Inngest.com](https://www.inngest.com)
2. Create a new app
3. Get signing key and event key from Settings

### 4. Configure Clerk Webhooks (Important!)

For user sync to work properly:

1. Go to Clerk Dashboard → Webhooks
2. Add endpoint: `https://your-domain.com/api/inngest`
3. Subscribe to events:
   - `user.created`
   - `user.updated`
   - `user.deleted`
4. Copy signing secret to Inngest

### 5. Configure Inngest

1. Go to [Inngest Dashboard](https://app.inngest.com)
2. Add your app URL: `https://your-domain.com/api/inngest`
3. Inngest will discover your functions automatically

---

## 🏃 Running the Project

### Development Mode

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

### Linting

```bash
npm run lint
```

---

## 📁 Project Structure

```
QuickCart/
├── app/                      # Next.js App Router
│   ├── api/                  # API Routes
│   │   ├── cart/            # Cart operations
│   │   ├── inngest/         # Inngest webhook handler
│   │   ├── order/           # Order management
│   │   ├── product/         # Product CRUD
│   │   └── user/            # User data & addresses
│   ├── seller/              # Seller dashboard pages
│   ├── cart/                # Shopping cart page
│   ├── product/[id]/        # Product detail page
│   ├── my-orders/           # User orders page
│   ├── add-address/         # Address form page
│   ├── layout.js            # Root layout
│   └── page.jsx             # Home page
├── components/              # React components
│   ├── Navbar.jsx
│   ├── Footer.jsx
│   ├── ProductCard.jsx
│   ├── OrderSummary.jsx
│   └── seller/              # Seller-specific components
├── config/                  # Configuration files
│   ├── db.js               # MongoDB connection
│   └── inngest.js          # Inngest functions
├── context/                 # React Context
│   └── AppContext.jsx      # Global app state
├── lib/                     # Utility functions
│   └── authSeller.js       # Seller authorization
├── models/                  # Mongoose models
│   ├── User.js
│   ├── Product.js
│   ├── Order.js
│   └── Address.js
├── assets/                  # Static assets
├── public/                  # Public files
├── middleware.ts            # Clerk middleware
├── next.config.mjs          # Next.js config
├── tailwind.config.mjs      # Tailwind config
└── package.json
```

---

## 🔌 API Documentation

### Authentication
All protected routes require Clerk authentication. Include the Clerk session token in the `Authorization` header:
```
Authorization: Bearer <clerk_token>
```

### Product APIs

#### **GET** `/api/product/list`
Get all products (public)
- **Auth:** Not required
- **Response:**
  ```json
  {
    "success": true,
    "products": [...]
  }
  ```

#### **POST** `/api/product/add`
Add a new product (Seller only)
- **Auth:** Required (Seller role)
- **Content-Type:** `multipart/form-data`
- **Body:**
  - `name` (string)
  - `description` (string)
  - `category` (string)
  - `price` (number)
  - `offerPrice` (number)
  - `images` (files, multiple)
- **Response:**
  ```json
  {
    "success": true,
    "message": "Upload successful",
    "newProduct": {...}
  }
  ```

#### **GET** `/api/product/seller-list`
Get all products for seller dashboard
- **Auth:** Required (Seller role)
- **Response:**
  ```json
  {
    "success": true,
    "products": [...]
  }
  ```

---

### Cart APIs

#### **GET** `/api/cart/get`
Get user's cart items
- **Auth:** Required
- **Response:**
  ```json
  {
    "success": true,
    "cartItems": {...}
  }
  ```

#### **POST** `/api/cart/update`
Update cart items
- **Auth:** Required
- **Body:**
  ```json
  {
    "cartData": {
      "productId": quantity
    }
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "message": "Cart updated"
  }
  ```

---

### Order APIs

#### **POST** `/api/order/create`
Create a new order
- **Auth:** Required
- **Body:**
  ```json
  {
    "address": "addressId",
    "items": [
      {
        "product": "productId",
        "quantity": 2
      }
    ]
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "message": "Order Placed"
  }
  ```
- **Note:** This triggers an Inngest event for background processing

#### **GET** `/api/order/list`
Get user's orders
- **Auth:** Required
- **Response:**
  ```json
  {
    "success": true,
    "orders": [...]
  }
  ```

#### **GET** `/api/order/seller-orders`
Get all orders for seller
- **Auth:** Required (Seller role)
- **Response:**
  ```json
  {
    "success": true,
    "orders": [...]
  }
  ```

---

### User APIs

#### **GET** `/api/user/data`
Get current user data
- **Auth:** Required
- **Response:**
  ```json
  {
    "success": true,
    "user": {
      "_id": "userId",
      "name": "John Doe",
      "email": "john@example.com",
      "cartItems": {...}
    }
  }
  ```

#### **POST** `/api/user/add-address`
Add a new address
- **Auth:** Required
- **Body:**
  ```json
  {
    "address": {
      "fullName": "John Doe",
      "phoneNumber": "1234567890",
      "pincode": 123456,
      "area": "Street Name",
      "city": "City",
      "state": "State"
    }
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "message": "Address added successfully",
    "newAddress": {...}
  }
  ```

#### **GET** `/api/user/get-address`
Get all addresses for user
- **Auth:** Required
- **Response:**
  ```json
  {
    "success": true,
    "addresses": [...]
  }
  ```

---

### Inngest Webhook

#### **GET/POST/PUT** `/api/inngest`
Inngest webhook handler (managed by Inngest)
- **Purpose:** Receives events from Inngest and triggers background functions
- **Functions:**
  - `sync-user-from-clerk` - Creates user in MongoDB when Clerk user is created
  - `update-user-from-clerk` - Updates user in MongoDB when Clerk user is updated
  - `delete-user-with-clerk` - Deletes user from MongoDB when Clerk user is deleted
  - `create-user-order` - Batch processes order creation (up to 5 orders or 5s timeout)

---

## 🎯 Key Features Explained

### 1. **Inngest Background Jobs**

Inngest handles asynchronous operations:

**User Sync:** When users sign up/update/delete via Clerk, webhooks trigger Inngest events that sync data to MongoDB.

**Order Batching:** Multiple orders are batched together (max 5 orders or 5 seconds) and inserted in bulk for better performance.

**Benefits:**
- Non-blocking API responses
- Automatic retries on failure
- Better database performance with batching
- Observability via Inngest dashboard

### 2. **Role-Based Access**

Users can have two roles:
- **Buyer** (default): Can browse, add to cart, place orders
- **Seller**: Can add products, view all orders, manage inventory

Set role in Clerk Dashboard → User → Public Metadata:
```json
{ "role": "seller" }
```

### 3. **Image Upload Flow**

1. Seller uploads product images via form
2. Images sent to `/api/product/add` as `multipart/form-data`
3. Server uploads to Cloudinary
4. Cloudinary URLs stored in MongoDB
5. Images served via Cloudinary CDN

### 4. **Cart Management**

- Cart stored in MongoDB `User.cartItems` object
- Format: `{ "productId": quantity }`
- Real-time updates via `AppContext`
- Cleared automatically after order placement

---

## 🗄️ Database Schema

### User
```javascript
{
  _id: String (Clerk User ID),
  name: String,
  email: String,
  imageUrl: String,
  cartItems: Object // { productId: quantity }
}
```

### Product
```javascript
{
  userId: String (ref: User),
  name: String,
  description: String,
  price: Number,
  offerPrice: Number,
  image: [String], // Cloudinary URLs
  category: String,
  date: Number
}
```

### Order
```javascript
{
  userId: String (ref: User),
  items: [{
    product: String (ref: Product),
    quantity: Number
  }],
  amount: Number,
  address: String (ref: Address),
  status: String (default: "Order Placed"),
  date: Number
}
```

### Address
```javascript
{
  userId: String,
  fullName: String,
  phoneNumber: String,
  pincode: Number,
  area: String,
  city: String,
  state: String
}
```

---

## 🔐 Security Best Practices

1. **Never commit `.env` file** - Add to `.gitignore`
2. **Rotate all API keys** if accidentally exposed
3. **Use `.env.local`** for local development
4. **Validate all inputs** on server side
5. **Use Clerk middleware** for route protection
6. **Verify seller role** before allowing product operations

---

## 🚀 Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Import project in [Vercel](https://vercel.com)
3. Add all environment variables in Vercel Dashboard
4. Deploy!

### Post-Deployment

1. Update Clerk webhook URL to production domain
2. Update Inngest app URL to production domain
3. Test all flows in production

---

## 🐛 Troubleshooting

**Issue:** Users not syncing to MongoDB
- **Solution:** Check Clerk webhook configuration and Inngest logs

**Issue:** Images not uploading
- **Solution:** Verify Cloudinary credentials and check file size limits

**Issue:** "Not authorized" error for sellers
- **Solution:** Ensure `role: "seller"` is set in Clerk public metadata

**Issue:** Orders not being created
- **Solution:** Check Inngest dashboard for failed jobs and retry

---

## 📚 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Clerk Documentation](https://clerk.com/docs)
- [Inngest Documentation](https://www.inngest.com/docs)
- [MongoDB Documentation](https://docs.mongodb.com)
- [Cloudinary Documentation](https://cloudinary.com/documentation)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📧 Support

For issues and questions, please open an issue in the GitHub repository.

---

**Built with ❤️ using Next.js and modern web technologies**
