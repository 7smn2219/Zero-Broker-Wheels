# Database Schema Documentation

## Overview

This document defines the database schema for the Used Car Resale Application. The schema is designed to support a scalable marketplace for listing, browsing, and managing used vehicles.

The architecture separates:
- Static vehicle specifications (`car_models`)
- Dynamic marketplace listings (`car_listings`)
- Associated media (`car_images`)
- Optional metadata (`car_colors`)

This separation ensures normalization, reduces redundancy, and enables efficient querying and future extensibility.

---

## Tables

### 1. car_models

#### Description
Stores static vehicle specifications shared across multiple listings. This prevents duplication of model-level data.

#### Columns

| Column Name | Data Type | Constraints | Description |
|------------|----------|-------------|------------|
| id | uuid | Primary Key | Unique identifier for the car model |
| brand | text | Not Null | Manufacturer name |
| model | text | Not Null | Model name |
| variant | text | | Variant name (e.g., VXI, SX) |
| year | integer | | Manufacturing year |
| body_style | text | | Vehicle type (SUV, Sedan, Hatchback) |
| seating_capacity | integer | | Number of seats |
| engine_hp | integer | | Engine horsepower |
| torque_nm | integer | | Torque in Nm |
| transmission | text | | Transmission type |
| drivetrain | text | | Drive type (FWD, RWD, AWD) |
| fuel_city | integer | | City fuel efficiency |
| fuel_highway | integer | | Highway fuel efficiency |
| length_mm | integer | | Length in millimeters |
| width_mm | integer | | Width in millimeters |
| height_mm | integer | | Height in millimeters |
| wheelbase_mm | integer | | Wheelbase |
| ground_clearance_mm | integer | | Ground clearance |
| created_at | timestamp | Default: now() | Record creation timestamp |

---

### 2. car_listings

#### Description
Stores individual car listings created by users. This is the core transactional table of the application.

#### Columns

| Column Name | Data Type | Constraints | Description |
|------------|----------|-------------|------------|
| id | uuid | Primary Key | Unique listing identifier |
| model_id | uuid | Foreign Key → car_models(id) | Reference to car model |
| title | text | Not Null | Listing title |
| price | integer | Not Null | Selling price |
| location | text | Not Null | City or location |
| km_driven | integer | | Distance driven |
| ownership | integer | | Number of previous owners |
| registration_year | integer | | Registration year |
| fuel_type | text | | Fuel type (Petrol, Diesel, EV) |
| transmission_type | text | | Transmission type |
| insurance_valid | boolean | | Insurance status |
| accidental | boolean | | Accident history indicator |
| service_history | boolean | | Service record availability |
| description | text | | Additional details |
| seller_phone | text | Not Null | Seller contact number |
| created_at | timestamp | Default: now() | Listing creation timestamp |

---

### 3. car_images

#### Description
Stores image metadata associated with listings. Actual image files are stored in Supabase Storage, and only URLs are persisted in the database.

#### Columns

| Column Name | Data Type | Constraints | Description |
|------------|----------|-------------|------------|
| id | uuid | Primary Key | Unique image identifier |
| listing_id | uuid | Foreign Key → car_listings(id) ON DELETE CASCADE | Associated listing |
| image_url | text | Not Null | Public URL of the image |

---

### 4. car_colors (Optional)

#### Description
Stores color-related metadata for listings. This table is optional and can be extended for advanced filtering.

#### Columns

| Column Name | Data Type | Constraints | Description |
|------------|----------|-------------|------------|
| id | uuid | Primary Key | Unique identifier |
| listing_id | uuid | Foreign Key → car_listings(id) ON DELETE CASCADE | Associated listing |
| exterior_color | text | | Exterior color |
| interior_color | text | | Interior color |

---

## Relationships

- car_models to car_listings: One-to-Many
- car_listings to car_images: One-to-Many
- car_listings to car_colors: One-to-One or One-to-Many

---

## Data Flow

1. A user creates a listing → stored in `car_listings`
2. Images are uploaded to Supabase Storage
3. Image URLs are stored in `car_images`
4. Listings optionally reference standardized data from `car_models`

---

## Storage Strategy

- Images are stored in Supabase Storage (object storage)
- Database stores only metadata and URLs
- This ensures optimal performance and scalability

---

## Minimum Viable Schema

For initial deployment, only the following tables are required:

- car_listings
- car_images

Additional tables can be introduced incrementally.

---

## Design Considerations

- Normalized schema to reduce duplication
- Separation of static and dynamic data
- Extensible structure for future AI and analytics features
- Optimized for filtering, search, and recommendation systems

---

## Future Enhancements

- Pricing prediction models
- Advanced filtering based on specifications
- Dealer and inventory management modules
- Recommendation and personalization systems
- Audit logs and moderation workflows

---
