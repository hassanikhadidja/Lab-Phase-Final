# Jeunes Toys — Final Phase (Phase 4)

**Document:** Final Phase Report (complete technical & project summary)  
**Date:** March 2026

---

## JEUNES TOYS

**Safe, Fun & Colorful Plastic Toys for Children**  
Made in Algeria • Addeche, Sidi Boukhrisse, Alger •

---

## Final Phase (Phase 4) — Phase Objective Statement

| Field | Value |
|--------|--------|
| **Project Name** | Jeunes Toys E-Commerce Platform |
| **All phases** | Phase 1: Front-end Development: User Interface Design · Phase 2: Back-end Development: Server-side Development · Phase 3: Deployment · **Phase 4: Pitch your work** |
| **Institution** | Maghreb Online Hackerspace |
| **Course** | Software Development Bootcamp with AI skills |
| **Student** | Khadidja Khaoila Hassani |
| **Submission Date** | March 2026 |
| **Tech Stack** | React 18 · Redux Toolkit · Node.js · MongoDB · Cloudinary · Vercel |

**Contact:** Jeunes Toys \| Addeche, Sidi Boukhrisse, Alger \| jeunestoys@gmail.com

---

## 1. Project Overview

Jeunes Toys is a full-stack e-commerce web application developed for a local Algerian children's toy store based in Addeche city, Sidi Boukhrisse, Khraicia 16124, Algiers. The platform enables customers to browse, filter, and purchase safe and colorful plastic toys manufactured in Algeria, while providing the store owner with a complete administrative interface for product and order management.

The project is developed using modern JavaScript technologies across the full stack — React on the frontend, Node.js and Express on the backend, MongoDB as the database, and Cloudinary for image hosting — all deployed on Vercel's serverless infrastructure.

---

## 2. Development Phases

A structured roadmap from front-end design to final deployment:

### Phase 1 — Front-end Development: User Interface Design

| | |
|---|---|
| **Key objectives** | 1. Design the layout of the website (Home page + Product pages) · 2. Implement navigation and search functionality · 3. Style the website using CSS or Bootstrap · 4. Test the website on multiple devices |
| **Deliverables** | 1. Modern, clean & attractive UI · 2. Smooth user navigation & powerful search · 3. Responsive, visually appealing design · 4. Fully responsive across mobile, tablet & desktop |

### Phase 2 — Back-end Development: Server-side Development & Logic

| | |
|---|---|
| **Key objectives** | 1. Set up a database using MongoDB · 2. Implement user authentication using JWT · 3. Create API endpoints for products (CRUD operations) · 4. Implement shopping cart functionality · 5. Implement order processing functionality |
| **Deliverables** | 1. Secure and scalable data storage · 2. Secure login & registration system · 3. Full product management (Add, Update, Delete) · 4. Add to cart, view cart, update quantities · 5. Complete checkout & order management flow |

### Phase 3 — Deployment: Live Deployment & Final Testing

| | |
|---|---|
| **Key objectives** | 1. Choose a suitable hosting provider (Heroku or similar) · 2. Set up and configure the server · 3. Deploy the website to the server · 4. Thorough testing of the entire application |
| **Deliverables** | 1. Reliable hosting platform selected · 2. Environment variables, security, & optimization · 3. Website live and accessible online · 4. Bug-free, stable, and production-ready |

---

## 3. Final Phase Objective

The primary objective of this phase is to:

**Design, implement, and deliver a complete, production-ready full-stack e-commerce platform for "Jeunes Toys"** — demonstrating mastery of modern web development practices, real-world API integration, responsive design, secure authentication, and end-to-end user experience from product discovery through to order placement.

This objective is pursued across three aligned dimensions:

| # | Dimension | Description |
|---|-----------|-------------|
| **01** | **Inform** | Communicate the architecture, design decisions, and technical capabilities of the Jeunes Toys e-commerce platform to instructors and stakeholders — demonstrating a clear understanding of the tools, patterns, and reasoning behind each implementation choice. |
| **02** | **Demonstrate** | Show the practical effectiveness of the application through live features: a filterable product catalog, multi-image product gallery, shopping cart, checkout with Algerian wilaya/commune selection, cash-on-delivery, AI chatbot, and an admin dashboard for managing products, users, and orders in real time. |
| **03** | **Persuade** | Make the case that locally-built Algerian software can meet international quality standards — in design, user experience, code structure, documentation, and deployment — and that this platform is a commercially viable foundation for a real business. |

---

## 4. Alignment with Course Goals

This project directly addresses the competencies defined in the course curriculum for web application development:

| Course competency | How this project addresses it |
|-------------------|-------------------------------|
| **Component-Based Architecture** | 35 React components across 10 pages, built with functional components and hooks only — no class components |
| **State Management** | Redux Toolkit with 4 slices (auth, products, cart, orders) and async thunks for all API calls |
| **REST API Integration** | Full CRUD via Axios with auth interceptors, FormData for file uploads, and graceful error handling |
| **Authentication & Authorization** | JWT-based login/register, localStorage persistence, role-based routing (AdminRoute, PrivateRoute, PublicOnlyRoute) |
| **Responsive UI Design** | Pure CSS with 6 breakpoints, CSS custom properties, Google Fonts — zero CSS frameworks used |
| **Database & Backend** | MongoDB + Mongoose schemas for products, users, and orders; deployed on Vercel serverless |
| **File Upload & Cloud Storage** | Multer memoryStorage + Cloudinary streaming — production-grade multi-image management |
| **Documentation & Professionalism** | README.md, SPEC.md, REPORT.pdf — complete technical documentation of all decisions and bugs fixed |

---

## 5. Deliverables & Key Metrics (Full Stack)

### Frontend (Create React App)

| Metric | Count | Notes |
|--------|------:|-------|
| Source files (`.js` + `.css`) | **51** | All `.js` and `.css` in the app (including root `App.js` / `index.js`), excluding `node_modules`. Count under `src/` only: **49**. |
| Pages / routes | **11** | `<Route>` entries in `src/App.js` (10 paths + `*` 404). |
| CSS frameworks | **0** | Hand-written CSS; no Bootstrap / Tailwind UI / MUI in app code (see README.md / SPEC.md). |
| Bugs fixed | **7** | |
| Algerian wilayas | **58** | `src/data/algeria.js`: full WILAYAS list (codes 01–58). |
| Docs produced | **2** | README.md, SPEC.md (unless another report file is added). |

### Backend (API)

| Metric | Count | Notes |
|--------|------:|-------|
| Source files | **17** | `.js` only: `index.js` + `config/` + `controllers/` + `middlewares/` + `models/` + `routes/` + `utils/`. |
| Total project files (no `node_modules`) | **26** | Includes `.js`, `package.json` / lock, `vercel.json`, `.gitignore`, `.env`, `.md`, `.jpg`, `.vscode/settings.json`, etc. |
| API route modules | **3** | `productRoutes.js`, `userRoutes.js`, `orderRoutes.js` → mounts `/product`, `/user`, `/order`. |
| HTTP endpoints (router registrations) | **16** | Product 5 + User 5 + Order 6. |
| CSS frameworks | **0** | Hand-written CSS; no Bootstrap / Tailwind UI / MUI in app code (see README.md / SPEC.md). |
| Docs produced | **2** | README.md, SPEC.md (unless another report file is added). |

### Complete Feature Checklist

- Product catalog with search, filter & sort  
- Multi-image product gallery with navigation  
- Product recommendations engine  
- Shopping cart (add / remove / quantity)  
- Checkout — cash on delivery  
- Free delivery threshold (5 000 DA)  
- Wilaya + commune selection (all 58 wilayas)  
- JWT authentication (login / register)  
- Admin Dashboard — products CRUD  
- Admin Dashboard — orders tab with status  
- Admin Dashboard — clients list  
- Role-based access control (admin guard)  
- AI chatbot (Claude API, trilingual)  
- Privacy Policy & Terms pages  
- About Us + Contact + Google Maps  
- Responsive design (mobile-friendly)  

---

## 6. Development of the Project

| Phase | Key deliverables | Status |
|-------|------------------|--------|
| Phase 1 | Project setup, folder structure, Redux store, API service layer, routing | Complete |
| Phase 2 | UI components (Navbar, Footer, ProductCard, ProductList), global CSS design system | Complete |
| Phase 3 | Home page, Product Details with gallery, About Us, Contact with Google Maps | Complete |
| Phase 4 | Authentication (Login/Register), JWT integration, route guards | Complete |
| Phase 5 | Admin Dashboard — products CRUD, multi-image upload, Cloudinary integration | Complete |
| Phase 6 | Dashboard — clients tab, orders tab, status management | Complete |
| Phase 7 | Checkout flow, payment on delivery, Algerian wilaya/commune picker | Complete |
| Phase 8 | AI Chatbot (Claude API), Privacy Policy, Terms & Conditions | Complete |
| Phase 9 | Bug fixing, Vercel deployment, documentation (README, SPEC, REPORT) | Complete |
| Phase 10 | Online payment, order notifications, wishlist, advanced search | **Pending** |

---

## 7. Value & Impact

This project demonstrates that a complete, professional-grade e-commerce platform can be designed and built locally in Algeria, using open-source technologies, with no dependency on paid UI frameworks or external design tools.

### For the Business

- Functional online store ready for real traffic  
- Admin panel to manage catalog without code  
- Order management with status tracking  
- Supports Algerian delivery addresses precisely  
- Free delivery incentive drives higher cart values  

### For the Course

- Real-world project — not a tutorial clone  
- Every feature driven by genuine business requirements  
- 7 non-trivial bugs identified, diagnosed, and resolved  
- Full technical documentation produced independently  
- Deployed and accessible live on the internet  

---

## 8. Conclusion

The Jeunes Toys project succeeds in achieving its stated objective: to **inform** by documenting architecture and decisions with precision; to **demonstrate** through a live, fully functional application; and to **persuade** by showing that locally-developed Algerian software can reach professional international standards.

This work marks the successful completion of **all phases**. The application is deployed, documented, and ready for demonstration.

> *"Every child in Algeria deserves toys that are safe, beautiful, and made with pride. Jeunes Toys is our contribution to that goal — developed in Algiers, Algeria, for every Algerian family."*  
> — Jeunes Toys Team, March 2026

---

## Signatures

| Role | Name | Date |
|------|------|------|
| **Student** | Khadidja Khaoila Hassani | 28/03/2026 |
| **Instructor** | Mehdi Ben Alaya | 28/03/2026 |

---

*Jeunes Toys \| Addeche, Sidi Boukhrisse, Alger \| jeunestoys@gmail.com*
