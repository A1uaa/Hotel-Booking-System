# Demo Seed Data

Demo data for **Koktem Park Hotel** is provided through an idempotent Django management command:

- **Script path:** `backend/hotel/management/commands/seed_hotel.py`

## What the Seed Command Populates
- **3 Room Types:** Standard Room, Deluxe Room, Executive Suite
- **9 Hotel Rooms:** pre-configured with room numbers, capacities, descriptions, and nightly rates in KZT
- **4 Optional Extras:** Breakfast, Parking, Late Check-out, Airport Transfer (with room-type pricing rules)
- **2 Role Groups:** `Guest` (customer access) and `Admin` (staff portal permissions)

## How to Load Demo Data
From the `backend/` directory (with your virtual environment activated):

```bash
python manage.py migrate
python manage.py seed_hotel