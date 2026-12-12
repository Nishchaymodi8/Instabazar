# InstaBazaar

### Discover. Connect. Shop.

**A social commerce marketplace connecting independent sellers with customers through a unified product discovery and shopping experience.**

---

## Overview

Social media has changed how independent sellers showcase their products and connect with customers. However, the shopping experience is often scattered across profiles, posts, stories, and direct messages.

**InstaBazaar brings this experience together in one marketplace.**

It provides customers with a centralized place to discover products, explore independent vendors, save favourites, and stay connected with sellers. At the same time, vendors get a dedicated platform to showcase their products, build their presence, and communicate with their audience.

## Key Features

### 1. Product Discovery & Gallery

- Browse products from multiple independent sellers.
- Explore products through a centralized gallery.
- View product images, descriptions, and details.
- Discover products across different categories.

### 2. Vendor Profiles

- Dedicated profiles for individual sellers.
- Explore products offered by each vendor.
- Discover independent creators and their collections.
- Access seller information through a centralized storefront experience.

### 3. Wishlist

- Save products for later.
- Keep favourite discoveries organized.
- Easily revisit products of interest.

### 4. Following Feed

- Follow vendors and stay connected with their activity.
- Discover updates from followed sellers.
- Bring vendor activity closer to the product discovery experience.

### 5. Broadcast System

- Vendors can publish announcements and updates.
- Share product-related information with their audience.
- Provide customers with a dedicated feed for vendor broadcasts.

### 6. Vendor Subscription Plans

- Subscription-based plans for vendors.
- Different feature availability across plans.
- Structured access to platform capabilities.

### 7. Authentication & User Management

- Secure user authentication.
- JWT-based authentication.
- Separate customer and vendor experiences.

## Technology Stack

| Layer          | Technologies                  |
| -------------- | ----------------------------- |
| Frontend       | Next.js, React                |
| Styling        | Tailwind CSS                  |
| Backend        | Python, Django REST Framework |
| Database       | PostgreSQL                    |
| Authentication | JSON Web Tokens (JWT)         |
| Deployment     | Vercel                        |

## Application Screens

The platform includes the following major sections:

| Section            | Purpose                                    |
| ------------------ | ------------------------------------------ |
| Home               | Marketplace overview and product discovery |
| Gallery            | Browse available products                  |
| Vendors            | Discover independent sellers               |
| Wishlist           | Access saved products                      |
| Following Feed     | View activity from followed vendors        |
| Broadcasts         | Explore seller announcements and updates   |
| Subscription Plans | View vendor subscription options           |

## Project Structure

```text
InstaBazaar/
│
├── backend/
│   ├── config/
│   ├── accounts/
│   ├── products/
│   ├── vendor/
│   ├── broadcasts/
│   └── manage.py
│
└── frontend/
    ├── app/
    ├── components/
    ├── lib/
    ├── public/
    └── package.json
```

*Note: The structure above illustrates the main application areas. Adjust it to match the final repository structure if your folders differ.*

## Getting Started

Follow these steps to run InstaBazaar locally.

### Prerequisites

Make sure you have installed:

- Python
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd InstaBazaar
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

Configure your Django environment variables and PostgreSQL database connection using your project's environment configuration.

Apply database migrations:

```bash
python manage.py migrate
```

Start the Django development server:

```bash
python manage.py runserver
```

Backend runs at:

```text
http://127.0.0.1:8000/
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure the frontend API URL in `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Frontend runs at:

```text
http://localhost:3000/
```

## Project Vision

InstaBazaar aims to make independent sellers easier to discover and their products easier to explore.

By bringing product discovery, vendor profiles, social interaction, and seller communication into one platform, it creates a more connected experience for both sides of the marketplace.

**Discover something different. Connect with the creators. Shop with purpose.**

##

---

## Acknowledgement

Built as a collaborative full-stack development project, focused on creating a unified social commerce experience for independent sellers and customers.
