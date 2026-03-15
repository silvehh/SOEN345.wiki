# Sprint 2
---

## Sprint Overview
Sprint 2 focused on implementing core user and admin functionality: displaying the event list to users and implementing the admin event management screens (Add, Edit, Cancel).

---

## Sprint Goals
- Implement the event list screen for users to browse upcoming events
- Implement admin screens: Add Event, Edit Event, Cancel Event
- Navigate between screens
- Begin functional UI testing with Espresso

---

## Completed Features

### Event List (User) 
- Displays upcoming events with date chip, name, location, and category tag
- Filter for All, Music, Sports, Movies, Travel
- Implemented in EventListActivity.java + activity_event_list.xml

### Admin — Add Event
- Form with fields: Event Name, Category, Date, Time, Venue, Tickets, Price
- Full field validation with error messages
- Implemented in AddEventActivity.java + activity_add_event.xml

### Admin — Edit Event
- Pre-filled form with existing event data
- Save Changes and Discard buttons

### Admin — Cancel Event 
- Confirmation with event name and warning message

### Admin Dashboard
- Dashboard screen with Add, Edit, Cancel event cards
- Admin role badge visible in header
- Implemented in AdminDashboardActivity.java + activity_admin_dashboard.xml

---

## App Screenshots

| Landing Page | Event List | Admin Dashboard |
|---|---|---|
| ![Landing Page](<img width="720" height="1280" alt="Screenshot_20260315_124831" src="https://github.com/user-attachments/assets/a5b15ec0-a244-481f-96c8-38005ead03fe" />) | ![Event List](add-screenshot-here) | ![Admin Dashboard](<img width="720" height="1280" alt="Screenshot_20260315_125351" src="https://github.com/user-attachments/assets/1b308fe8-e04a-4969-91ba-c9101d96ab14" />) |


| Add Event | Edit Event | Cancel Event Dialog |
|---|---|---|
| ![Add Event](<img width="720" height="1280" alt="Screenshot_20260315_125431" src="https://github.com/user-attachments/assets/c680742c-0ed8-4bae-9988-db425ebb8d14" />
) | ![Edit Event](add-screenshot-here) | ![Cancel Dialog](add-screenshot-here) |

---

## UI Test Results

**20/20 tests passing**

Tests written for LandingActivity, AddEventActivity, AdminDashboardActivity 
Located in app/src/androidTest/

### Individual Test Breakdown
![Test Breakdown](<img width="1233" height="555" alt="Screenshot 2026-03-15 at 12 55 09 PM" src="https://github.com/user-attachments/assets/97e964ce-00d2-4a0a-b3e2-a7e886ed7772" />)

