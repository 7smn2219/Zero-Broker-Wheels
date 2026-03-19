# 🚗 Used Car Resale App - Database Schema

## 📌 Overview

This document describes the database schema for the Used Car Resale application.

The system is designed with separation between:
- **Car Models (static data)**
- **Car Listings (dynamic marketplace data)**
- **Images & Metadata**

---

## 🧱 Tables

---

## 1. 🚘 `car_models`

### 📖 Description
Stores **static car specifications** that are common across multiple listings.

### 📋 Columns

| Column | Type | Description |
|--------|------|------------|
| id | uuid (PK) | Unique model identifier |
| brand | text | Manufacturer name |
| model | text | Car model name |
| variant | text | Variant (e.g., VXI, SX) |
| year | int | Manufacturing year |
| body_style | text | Hatchback, Sedan, SUV |
| seating_capacity | int | Number of seats |
| engine_hp | int | Horsepower |
| torque_nm | int | Torque (Nm) |
| transmission | text | Manual / Automatic |
| drivetrain | text | FWD / RWD / AWD |
| fuel_city | int | Mileage (city) |
| fuel_highway | int | Mileage (highway) |
| length_mm | int | Length in mm |
| width_mm | int | Width in mm |
| height_mm | int | Height in mm |
| wheelbase_mm | int | Wheelbase |
| ground_clearance_mm | int | Ground clearance |
| created_at | timestamp | Record creation time |

---

## 2. 🏷️ `car_listings`

### 📖 Description
Stores **actual cars listed for sale** by users.

### 📋 Columns

| Column | Type | Description |
|--------|------|------------|
| id | uuid (PK) | Unique listing ID |
| model_id | uuid (FK) | Reference to `car_models` |
| title | text | Listing title |
| price | int | Selling price |
| location | text | City |
| km_driven | int | Kilometers driven |
| ownership | int | Number of previous owners |
| registration_year | int | Registration year |
| fuel_type | text | Petrol / Diesel / EV |
| transmission_type | text | Manual / Automatic |
| insurance_valid | boolean | Insurance availability |
| accidental | boolean | Accident history |
| service_history | boolean | Service records available |
| description | text | Additional details |
| seller_phone | text | Seller contact |
| created_at | timestamp | Listing creation time |

---

## 3. 🖼️ `car_images`

### 📖 Description
Stores image URLs linked to listings.

### 📋 Columns

| Column | Type | Description |
|--------|------|------------|
| id | uuid (PK) | Unique image ID |
| listing_id | uuid (FK) | Reference to `car_listings` |
| image_url | text | Public image URL (Supabase Storage) |

---

## 4. 🎨 `car_colors` (Optional)

### 📖 Description
Stores color information for listings.

### 📋 Columns

| Column | Type | Description |
|--------|------|------------|
| id | uuid (PK) | Unique ID |
| listing_id | uuid (FK) | Reference to `car_listings` |
| exterior_color | text | Exterior color |
| interior_color | text | Interior color |

---

## 🔗 Relationships

- **car_models → car_listings**
  - One-to-Many
- **car_listings → car_images**
  - One-to-Many
- **car_listings → car_colors**
  - One-to-One / One-to-Many

---

## 🧠 Data Flow

1. User creates a listing → stored in `car_listings`
2. Images uploaded to **Supabase Storage**
3. Image URLs stored in `car_images`
4. Optional specs referenced from `car_models`

---

## ⚡ MVP Minimum Tables

To launch quickly, only these are required:

- `car_listings`
- `car_images`

Other tables can be added later.

---

## 🚀 Future Enhancements

- AI-based price prediction
- Advanced filtering (engine, specs)
- Dealer dashboards
- Recommendation system

---

## 📝 Notes

- Images are **not stored in database**, only URLs
- Supabase Storage is used for file hosting
- Schema is designed for scalability and normalization

---
