# KidSure

**Location-aware pediatric healthcare discovery for parents and caregivers in Tamil Nadu.**

[![Live demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel)](https://kidsurefrontend.vercel.app/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Geospatial-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

[**Try KidSure**](https://kidsurefrontend.vercel.app/) · [Frontend repository](https://github.com/Varunesh07/kidsurefrontend) · [Backend repository](https://github.com/Varunesh07/KidSure-Backend)

## Project overview

KidSure is a full-stack MERN application that helps families discover nearby hospitals, identify facilities relevant to a child's symptoms, and explore healthcare availability across Tamil Nadu using interactive maps.

### Problem statement

Finding suitable pediatric care can be difficult when hospital information is scattered across directories, emergency availability is unclear, or nearby facilities do not offer the required specialty. Caregivers need a central way to explore hospital locations, contact details, specialties, and operating hours, especially when they are unfamiliar with an area.

KidSure combines location-based discovery, symptom-to-specialty matching, district-level geographic search, and hospital listing management into one responsive web application. It supports care discovery and does not provide medical diagnoses.

## Application screenshots

Screenshots captured from the running KidSure frontend using an illustrative local demo account and sample hospital records.

| Sign-in | Nearby hospital dashboard |
| --- | --- |
| ![KidSure sign-in screen](docs/screenshots/login.png) | ![Nearby hospital dashboard showing demo facilities and availability](docs/screenshots/dashboard.png) |

| GIS hospital discovery | AI-assisted symptom checker |
| --- | --- |
| ![Interactive hospital discovery map around Coimbatore](docs/screenshots/hospital-discovery.png) | ![Free-text symptom checker with structured symptom selection option](docs/screenshots/symptom-checker.png) |

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## Key features

| Feature | Description |
| --- | --- |
| Nearby hospital discovery | Uses browser geolocation and MongoDB spatial queries to find approved hospitals, with a default 10 km search that retries at 50 km when no matches are found. |
| District-level GIS explorer | Browse hospitals by district across Tamil Nadu, filter by specialty, view interactive Leaflet markers, and sort facilities by proximity to a selected hospital. |
| Symptom-based hospital matching | Select structured symptoms associated with weighted medical specialties to find relevant facilities. |
| AI-assisted symptom routing | Maps free-text symptoms to medical specialties using Groq's `openai/gpt-oss-20b`, with a three-second timeout and a local keyword fallback. |
| Hospital profiles | View specialties, contact information, operating hours, emergency and 24/7 availability, ratings, and directions. |
| Saved hospitals and ratings | Bookmark facilities and submit or update one star rating per hospital per user. |
| Authentication | Email/password registration, Google sign-in, JWT access tokens, rotating refresh tokens, and session recovery. |
| Role-based administration | Hospital administrators submit and manage listings. Superadmins approve or reject listings and manage user roles. |
| Responsive interface | Desktop sidebar navigation, mobile navigation, and map/list views for smaller screens. |

## System architecture

```mermaid
flowchart TB
    U[Parents, caregivers and administrators] --> F[React web app - Vercel]
    F -->|HTTPS REST / Axios| API[Node.js and Express API]
    F -->|Map tiles| OSM[OpenStreetMap]
    F -->|Google sign-in| G[Google OAuth 2.0]
    API --> AUTH[Authentication and role middleware]
    AUTH --> S[Hospital, symptom, spatial, user and admin routes]
    S -->|Mongoose / geospatial queries| DB[(MongoDB Atlas)]
    S -->|Symptom classification| AI[Groq API]
    S --> FB[Local keyword fallback]
    S -->|Hospital image upload| C[Cloudinary]
    API -->|Verify Google profile| G
```

The React client consumes JSON endpoints through Axios. Express validates access tokens and roles before invoking business logic. Mongoose models provide persistence and geospatial indexing. Optional external integrations handle symptom classification and hospital image storage.

### Hospital matching workflow

1. The caregiver shares a location and selects symptoms or enters a description.
2. Structured symptoms are mapped to specialty scores. Free-text descriptions are classified by Groq or the built-in keyword engine.
3. MongoDB retrieves approved facilities whose specialties match within the requested radius.
4. The search expands to 50 km if the initial search yields no results. Structured symptom results are ranked by specialty match score.
5. The application displays facility details and navigation options.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Tailwind CSS 3, Lucide React |
| Mapping | Leaflet, React Leaflet, OpenStreetMap, browser Geolocation API |
| Backend | Node.js, Express 5, REST API, Mongoose 9 |
| Database | MongoDB Atlas, GeoJSON, `2dsphere` indexes |
| Authentication | JWT, bcryptjs, Google OAuth 2.0, HttpOnly refresh cookies |
| AI | Groq API, `openai/gpt-oss-20b`, rule-based keyword classification |
| Media | Cloudinary, Multer |
| Deployment | Vercel (frontend), Render (backend hosting configuration) |
| Version control | Git, GitHub, Git submodules |

## API architecture

The backend exposes REST endpoints under `/api`. Protected routes require `Authorization: Bearer <access_token>`. Authentication refresh and logout use the `refreshToken` HttpOnly cookie. The root endpoint `GET /` provides a health check.

| Method | Endpoint | Purpose | Access |
| --- | --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login`, `/api/auth/google` | Register or authenticate a user | Public |
| POST | `/api/auth/refresh`, `/api/auth/logout` | Rotate or revoke a session | Refresh cookie |
| GET | `/api/auth/me` | Current profile | Signed in |
| GET | `/api/hospitals/nearby` | Nearby approved hospitals, adaptive radius | Signed in |
| GET | `/api/hospitals/search` | Location and category search | Signed in |
| GET | `/api/hospitals/:id` | Hospital details | Signed in |
| GET | `/api/spatial/boundaries` | District boundary GeoJSON | Signed in |
| GET | `/api/spatial/within-boundary` | Hospitals inside a district polygon | Signed in |
| GET | `/api/spatial/smart-nearby` | Distance-aware proximity search | Signed in |
| GET | `/api/spatial/boundary-count`, `/api/spatial/distances`, `/api/spatial/radius-comparison` | Geospatial analytics | Signed in |
| GET | `/api/symptoms` | Grouped symptom catalog | Signed in |
| POST | `/api/symptoms/seed` | Replace symptom catalog | Superadmin |
| POST | `/api/symptoms/match`, `/api/symptoms/analyze` | Structured and free-text hospital matching | Signed in |
| GET | `/api/user/saved` | Saved hospitals | Signed in |
| POST | `/api/user/saved/:hospitalId` | Toggle a bookmark | Signed in |
| POST | `/api/ratings/:hospitalId` | Submit or update a star rating | Signed in |
| GET | `/api/ratings/:hospitalId/mine` | Retrieve own rating | Signed in |
| POST | `/api/hospitals/submit`, `/api/hospitals/upload-image` | Submit a listing or upload an image | Hospital admin / Superadmin |
| PUT | `/api/hospitals/:id/edit` | Edit a managed listing | Hospital admin / Superadmin |
| GET | `/api/admin/pending`, `/api/admin/all`, `/api/admin/users` | Review listings and users | Superadmin |
| PUT | `/api/admin/approve/:id`, `/api/admin/reject/:id` | Review a hospital submission | Superadmin |
| PUT | `/api/admin/users/:id/promote` | Promote user role | Superadmin |
| DELETE | `/api/admin/delete/:id` | Remove a listing | Superadmin |

For a nearby search, pass latitude and longitude as query parameters and radius in meters, for example `/api/hospitals/nearby?lat=11.0168&lng=76.9558&radius=10000&extended=true`.

## Database architecture

MongoDB stores five main document collections. ObjectId references associate users, hospital listings, and ratings.

```mermaid
erDiagram
    USERS ||--o{ HOSPITALS : submits
    USERS }o--o{ HOSPITALS : bookmarks
    USERS ||--o{ RATINGS : writes
    HOSPITALS ||--o{ RATINGS : receives
    USERS {
        ObjectId _id PK
        string email UK
        string password
        string role
        ObjectId managedHospital FK
        array savedHospitals
        array refreshTokens
    }
    HOSPITALS {
        ObjectId _id PK
        string name
        string district
        object location
        array categories
        string status
        ObjectId submittedBy FK
        number avgRating
    }
    RATINGS {
        ObjectId _id PK
        ObjectId user FK
        ObjectId hospital FK
        number stars
    }
    SYMPTOMS {
        ObjectId _id PK
        string name UK
        string category
        array specialisationTags
    }
    CITY_BOUNDARIES {
        ObjectId _id PK
        string name UK
        string district
        object boundary
    }
```

| Collection | Data and indexes |
| --- | --- |
| `users` | Profiles, hashed passwords, roles, saved hospital references and hashed refresh tokens. Unique email. |
| `hospitals` | Facility information, approval state, specialties and GeoJSON Point coordinates. `2dsphere` index on `location` and district index. |
| `symptoms` | Unique symptom names, categories and weighted specialty tags. |
| `ratings` | Stars from 1 to 5, with a unique compound index on `(user, hospital)`. |
| `city_boundaries` | District polygons and multipolygons, with a `2dsphere` index on `boundary`. |

The server uses `$near` and `$geoNear` for proximity and distance calculations, and `$geoWithin` for district containment. GeoJSON coordinates are stored in `[longitude, latitude]` order. The repository includes boundary data covering Tamil Nadu's districts.

## Repository structure

This repository brings the two independently maintained applications together using Git submodules.

```text
KidSure/
|-- frontend/              React application (Git submodule)
|   |-- src/api/           Axios client and token refresh
|   |-- src/components/    Maps, hospital cards and navigation
|   |-- src/context/       Authentication and location state
|   |-- src/pages/         Application screens
|   `-- vercel.json        Vercel SPA routing
|-- backend/               Express API (Git submodule)
|   |-- routes/            REST API endpoints
|   |-- models/            Mongoose schemas
|   |-- middleware/        Access control and uploads
|   |-- utils/             Token management
|   |-- data/              District boundary GeoJSON
|   `-- index.js           Server entry point
|-- .gitmodules
`-- README.md
```

## Local installation

### Prerequisites

- Git, Node.js 22.12 or newer, and npm
- A local MongoDB database or a MongoDB Atlas connection URI
- Google OAuth client ID for Google sign-in
- Optional Groq API key for AI-assisted classification and Cloudinary credentials for image uploads

### 1. Clone both submodules

```bash
git clone --recurse-submodules https://github.com/Varunesh07/KidSure.git
cd KidSure
```

If the repository was already cloned without submodules, run the following from its root.

```bash
git submodule update --init --recursive
```

### 2. Configure and start the backend

```bash
cd backend
npm ci
```

Create `backend/.env` with your own values.

```dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/kidsure
ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
REFRESH_TOKEN_SECRET=replace_with_a_different_long_random_secret
ACCESS_TOKEN_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
GROQ_API_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Use a MongoDB Atlas URI instead of the local URI if appropriate. Keep the secrets outside version control. Configure database connectivity and start the API.

```bash
npm run dev
```

The API is available at `http://localhost:5000`. Open that address to check the health response.

### 3. Configure and start the frontend

Open a second terminal in the repository root.

```bash
cd frontend
npm ci
```

Create `frontend/.env`.

```dotenv
VITE_API_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
```

For Google sign-in, use the same OAuth client ID in both environment files and authorize `http://localhost:5173` in its Google Cloud configuration.

```bash
npm run dev
```

Open **http://localhost:5173**, register an account, and allow location access to use proximity search.

### 4. Initialize development data

The local database starts empty. To populate it, register a development account, then use your MongoDB administration tool to set that account's `role` to `superadmin`. Log in again to obtain a fresh access token.

From `backend/`, load district boundaries and example hospital listings.

```bash
node seedBoundaries.js
npm run seed
```

**Important:** `npm run seed` clears the existing hospital collection. Use it only with a disposable development database.

Seed the structured symptom catalog using the superadmin access token from a local login response.

```bash
curl -X POST http://localhost:5000/api/symptoms/seed \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

This endpoint replaces existing symptom records. The optional `node importHospitals.js` import requires the separate `tamil_nadu_1000_hospitals.json` dataset at the KidSure repository root and an existing superadmin. The full hospital dataset is not included in this clone.

### 5. Build and test

From `frontend/`:

```bash
npm run build
npm run lint
node --test test/*.test.js
```

From `backend/`:

```bash
node --test test/*.test.js
```

The frontend production build is generated in `frontend/dist/`. For mobile testing on the same Wi-Fi network, start Vite with `npm run dev -- --host`.

## Author

**Varunesh** · [GitHub profile](https://github.com/Varunesh07)
