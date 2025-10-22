# BookMeBus API - Third Party Integration Guide for Partial Seat Availability for Multi-Segment Trips


**Version:** 1.0  
**Last Updated:** October 2025  
**Base URL:** `{{HOST}}/api/v2/internal`

---

## Overview

This documentation provides a complete guide for third-party integrations to implement multi-segment trip bookings with partial seat availability. The system supports complex routing scenarios where a seat may only be available for specific segments of a journey.

### Use Case: Multi-Segment Journey
**Example Route:** Kep → Kampot → Phnom Penh

- A passenger books from Kep to Phnom Penh
- The bus makes an intermediate stop at Kampot
- Seat 1 might be available for Kep→Kampot only (partially available)
- Seat 2 might be available for the entire journey (fully available)

---

## Quick Reference: Partial Seats

### What is a Partially Available Seat?
A seat that's available for SOME segments but not ALL segments of the journey.

### Key Implementation Points
✅ **DO:** Allow users to select partial seats  
✅ **DO:** Show info notification when partial seat is selected  
✅ **DO:** Display partial seats with distinct visual (orange/striped)  
✅ **DO:** Auto-assign seats for unavailable segments  

❌ **DON'T:** Block partial seat selection  
❌ **DON'T:** Show error when user clicks partial seat  
❌ **DON'T:** Use the same visual for partial and fully available seats  

### API Flow Summary
```
1. GET /api/v2/trip_availabilities → Find trips
2. GET /api/v2/internal/seat_layouts → Get seat data
3. Parse seat.partially_available flag
4. Display seats (green=full, orange=partial, gray=occupied)
5. Allow selection of ALL available seats (full + partial)
6. Show info toast if partial seat selected
7. POST /api/v2/bookings → Backend auto-assigns for unavailable segments
```

---

## Authentication

All API requests require authentication using Bearer tokens.

```http
Authorization: Bearer {your_api_token}
Content-Type: application/json
```

---

## Core Concepts

### 1. Locations
Each stop in the network has a unique `location_id`.

### 2. Trip Segments
A trip can have multiple segments between consecutive stops.

### 3. Seat Availability Types

| Type | Description | UI Indicator |
|------|-------------|--------------|
| **Available** | Seat is available for entire journey | Green seat icon |
| **Partially Available** | Seat is available for some segments only | Orange/Yellow striped seat icon |
| **Occupied** | Seat is not available | Red/Gray seat icon |
| **Selected** | Seat has been selected by user | Blue seat icon |

### 4. Seat Status Codes

```dart
enum SeatStatus {
  available = 0,
  occupied = 1,
  reserved = 2,
  selected = 3
}
```

---

## API Endpoints

### 1. Get Seat Layout

Retrieve seat layout for a specific trip between two stops.

**Endpoint:** `GET /api/v2/internal/seat_layouts`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `trip_id` | integer | Yes | Trip ID |
| `from_stop_id` | integer | Yes | Origin stop ID |
| `to_stop_id` | integer | Yes | Destination stop ID |
| `on_date` | string | Yes | Date in `YYYY-MM-DD` |

**Example Request:**
```http
GET /api/v2/internal/seat_layouts?trip_id=29111&from_stop_id=714&to_stop_id=250&on_date=2026-03-01
```

**Response Example:**
```json
{
  "data": {
    "type": "transit_seat_layouts",
    "attributes": {
      "stop_times": [
        {
          "id": 86730,
          "trip_id": 29111,
          "next_stop_id": 250,
          "departure_time": 75600,
          "arrival_time": 82800,
          "number_of_seats": 15,
          "amenities": ["water", "Insurance", "air-con"],
          "layouts": {
            "VIP VAN": [
              [
                null,
                null,
                {"label": "1", "status": 0},
                {"label": "2", "status": 0}
              ]
            ]
          },
          "stop": {
            "id": 250,
            "name": "Kampot"
          },
          "vehicle_type": {
            "name": "VIP VAN"
          }
        }
      ],
      "from_stop_id": 714,
      "to_stop_id": 250,
      "on_date": "2026-03-01",
      "trip": {
        "id": 29111,
        "stop_legs": [714, 250, 249],
        "operator": {
          "name": "Kim Seng Express"
        }
      },
      "number_of_seats_remaining": {"714": 15}
    }
  }
}
```

**Understanding the Response Structure:**

The seat layout response provides seat information for your specific journey based on `from_stop_id` and `to_stop_id`.

**Key Response Fields:**

1. **`from_stop_id`**: Your origin stop (e.g., 714 = Kep)
2. **`to_stop_id`**: Your destination stop (e.g., 250 = Kampot)
3. **`trip.stop_legs`**: All stops in the trip route [714, 250, 249] = [Kep, Kampot, Phnom Penh]
4. **`layouts`**: Keyed by stop_id, contains seat arrangement for each segment
5. **`number_of_seats_remaining`**: Available seats per stop

**Understanding `partially_available` Field:**

Each seat object contains a `partially_available` flag:

```json
{
  "label": "1",
  "status": 0,
  "position": 0,
  "partially_available": null  // or true
}
```

**Values:**
- `null` or `false` = Seat is available for your ENTIRE journey (from_stop_id → to_stop_id)
- `true` = Seat is available for SOME segments only

**Example Scenario:**

From the response above:
- **Your Journey:** Stop 714 (Kep) → Stop 250 (Kampot)
- **Trip Route:** 714 → 250 → 249 (Kep → Kampot → Phnom Penh)

If you later search for:
- **New Journey:** Stop 714 (Kep) → Stop 249 (Phnom Penh)
- Seat 1 might show `partially_available: true` if someone already booked it for segment 250→249

**How to Use This:**
```javascript
// When displaying seats
if (seat.partially_available === true) {
  // Show orange/striped icon
  // This seat is SELECTABLE
  // User will get this seat for available segments
  // System auto-assigns for other segments
} else {
  // Show green icon
  // This seat is available for entire journey
}
```

### 2. Get All Locations

Retrieve all available locations in the network.

**Endpoint:** `GET /api/v2/internal/locations`

**Response:**
```json
{
  "data": [
    {
      "id": "1",
      "type": "location",
      "attributes": {
        "location_id": 1,
        "name": "Phnom Penh",
        "name_en": "Phnom Penh",
        "name_km": "ភ្នំពេញ",
        "country_id": 1,
        "latitude": 11.556374,
        "longitude": 104.928207
      }
    },
    {
      "id": "6",
      "type": "location",
      "attributes": {
        "location_id": 6,
        "name": "Kampot",
        "name_en": "Kampot",
        "name_km": "កំពត",
        "country_id": 1,
        "latitude": 10.610892,
        "longitude": 104.182129
      }
    },
    {
      "id": "29",
      "type": "location",
      "attributes": {
        "location_id": 29,
        "name": "Kep",
        "name_en": "Kep",
        "name_km": "កែប",
        "country_id": 1,
        "latitude": 10.482281,
        "longitude": 104.318642
      }
    }
  ]
}
```

**Key Location IDs:**
- Kep: `29`
- Kampot: `6`
- Phnom Penh: `1`

---

### 2. Search Trip Availabilities

Search for available trips between two locations on a specific date.

**Endpoint:** `GET /api/v2/trip_availabilities`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `origin_id` | integer | Yes | Origin location ID |
| `destination_id` | integer | Yes | Destination location ID |
| `on_date` | string | Yes | Date in `YYYY-MM-DD` format |
| `time` | string | No | Time segment filter: `morning`, `afternoon`, `evening`, `night` |

**Example Request:**
```http
GET /api/v2/trip_availabilities?origin_id=29&destination_id=6&on_date=2026-03-01
```

**Response:**
```json
{
  "data": [
    {
      "id": "29111",
      "type": "trip_availability",
      "attributes": {
        "trip_id": 29111,
        "operator": {
          "id": 1,
          "name": "Example Bus Company",
          "logo_url": "https://..."
        },
        "vehicle_type": {
          "id": 1,
          "name": "Bus",
          "code": "bus"
        },
        "route_type": "direct",
        "departure_time": 28800,
        "arrival_time": 36000,
        "travel_duration": 7200,
        "seats_remaining": 15,
        "local_price": 5.00,
        "non_local_price": 6.00,
        "currency_code": "USD",
        "service_available": true,
        "departure_over": false,
        "is_selectable": true,
        "has_discount": false,
        "auto_assigned_seat": false,
        "stop_times": [
          {
            "stop_id": 29,
            "stop_name": "Kep",
            "departure_time": 28800,
            "arrival_time": null,
            "stop_time_id": 1001
          },
          {
            "stop_id": 6,
            "stop_name": "Kampot",
            "departure_time": null,
            "arrival_time": 36000,
            "stop_time_id": 1002
          }
        ],
        "from_stop_id": 29,
        "to_stop_id": 6,
        "from_stop_time_id": 1001,
        "to_stop_time_id": 1002
      }
    }
  ]
}
```

---

### 3. Get Trip Details with Seat Layout

Retrieve detailed information including seat layout for a specific trip.

**Endpoint:** `GET /api/v2/internal/internal_trip_availabilities/{trip_id}`

**Example Request:**
```http
GET /api/v2/internal/internal_trip_availabilities/29111
```

**Response:**
```json
{
  "data": {
    "id": "29111",
    "type": "trip_availability",
    "attributes": {
      "trip_id": 29111,
      "decks": [
        {
          "deck_id": 1,
          "deck_name": "Lower Deck",
          "seats_remaining": 8,
          "seats": [
            [
              {
                "label": "1",
                "status": 0,
                "partially_available": true
              },
              null,
              {
                "label": "2",
                "status": 0,
                "partially_available": false
              }
            ],
            [
              {
                "label": "3",
                "status": 1,
                "partially_available": false
              },
              null,
              {
                "label": "4",
                "status": 0,
                "partially_available": false
              }
            ]
          ]
        }
      ],
      "stops": [
        {
          "stop_id": 29,
          "name": "Kep",
          "departure_time": 28800,
          "stop_time_id": 1001
        },
        {
          "stop_id": 6,
          "name": "Kampot",
          "departure_time": 32400,
          "arrival_time": 32400,
          "stop_time_id": 1002
        },
        {
          "stop_id": 1,
          "name": "Phnom Penh",
          "arrival_time": 43200,
          "stop_time_id": 1003
        }
      ]
    }
  }
}
```

---

## Partial Seat Availability

### Understanding Partially Available Seats

A seat is marked as `partially_available: true` when:
1. The seat is available for SOME but not ALL segments of the requested journey
2. The user's origin-destination combination cannot utilize this seat for the entire trip

### Example Scenario

**Route:** Kep (29) → Kampot (6) → Phnom Penh (1)  
**User Journey:** Kep → Phnom Penh

```json
{
  "label": "1",
  "status": 0,
  "partially_available": true
}
```

**Interpretation:**
- Seat 1 is available (status: 0)
- BUT it's only available for one segment (e.g., Kep→Kampot)
- Another passenger has booked seat 1 for Kampot→Phnom Penh
- User **CAN** select this seat - system will auto-assign for other segments

### Visual Representation

```
Kep -------- Kampot -------- Phnom Penh
     [1: ✓]           [1: ✗]

Seat 1: Partially Available
- Available: Kep → Kampot
- Occupied: Kampot → Phnom Penh
```

| Kep → Phnom Penh | Kampot → Phnom Penh |
|-----------------|---------------------|
| <img width="250" src="https://github.com/user-attachments/assets/5c90971b-cf11-40d5-8835-91d1473e546d" alt="Kep to Phnom Penh seat selection" /> | <img width="250" src="https://github.com/user-attachments/assets/5d4d31bc-c5a4-4603-9f33-a112f928276b" alt="Kampot to Phnom Penh seat selection" /> |

**Legend:**
- ✓ Seat available for the segment
- ✗ Seat occupied for the segment

**Important:** In the left image (Kep → Phnom Penh), Seat 1 shows as partially available (orange/striped). In the right image (Kampot → Phnom Penh), Seat 1 shows as occupied because someone already booked it for that segment.

---

## ⚠️ PARTIAL SEAT BOOKING FLOW (CRITICAL)

### Overview
**This is the core behavior third-party integrators MUST implement:**

When a user selects a partially available seat, the system must:
1. **ALLOW the selection** (user CAN click and select partial seats)
2. **Show info notification** explaining auto-assignment for other segments
3. **Auto-assign a different seat** for the remaining segment(s) where the seat is not available
4. **Keep the seat visually distinct** from fully available seats (orange/striped icon)

### Key Principle
> **Partial seats are SELECTABLE.** Users can click and book them. The system handles auto-assignment for unavailable segments.

### Complete User Flow (Step-by-Step)

**Scenario:** User wants to travel from Kep → Phnom Penh. Seat 1 is partially available (only for Kep→Kampot).

1. **User sees seat layout**
   - Green seats = Fully available ✅
   - Orange/striped seats = Partially available ⚠️
   - Gray seats = Occupied ❌

2. **User clicks on Seat 1 (orange/striped)**
   - System allows the selection
   - Seat changes to selected state (blue)
   - Info toast appears: "Seat 1 will be used where available. Other segments will be auto-assigned."

3. **User proceeds to booking**
   - Confirms seat selection
   - Proceeds to passenger details and payment

4. **Booking confirmed**
   - **Kep → Kampot:** User gets Seat 1 (their choice)
   - **Kampot → Phnom Penh:** User gets Seat 5 (system auto-assigned)
   - Confirmation shows both seat assignments clearly

### Step-by-Step Booking Flow Diagram

**Example: User books Kep → Phnom Penh, selects seat 1 (partial: available Kep→Kampot only)**

```
┌─────────────────────────────────────────────────────────────┐
│  USER ACTION: Clicks on seat 1 (orange/striped icon)       │
└─────────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────────┐
│  SYSTEM CHECK: Is seat.partiallyAvailable === true?        │
└─────────────────────────────────────────────────────────────┘
                         ↓
                    YES  │  NO
         ┌───────────────┴───────────────┐
         ↓                               ↓
┌──────────────────────┐      ┌──────────────────────┐
│  ALLOW SELECTION     │      │  ALLOW SELECTION     │
│                      │      │  (Normal flow)       │
│  Seat 1: Selected    │      │                      │
│  Status: 3           │      │  Single seat for     │
│                      │      │  entire journey      │
│  ✓ Kep → Kampot      │      └──────────────────────┘
│    (Seat 1)          │
│                      │
│  ⚠️ Kampot → PP:     │
│    Auto-assigned     │
│    (System picks)    │
└──────────────────────┘
         ↓
┌─────────────────────────────────────────────────────────────┐
│  BOOKING RESULT:                                            │
│  Segment 1 (Kep → Kampot):     Seat 1 (user selected)     │
│  Segment 2 (Kampot → PP):      Seat 5 (auto-assigned)     │
└─────────────────────────────────────────────────────────────┘
```

### Implementation Requirements

#### 1. Visual Indicators (BEFORE Selection)
```dart
// Display partial seats with distinct icon
if (seat.partiallyAvailable == true && seat.status == 0) {
  return SeatWidget(
    iconPath: 'assets/icons/partially_available_seat_icon.svg',
    label: seat.label,
    // Add visual cue: striped pattern, orange color, etc.
  );
}
```

#### 2. Click Handler (DURING Selection)
```dart
void onSeatClicked(Seat seat) {
  // Check if seat is available (both partial and full seats can be selected)
  if (!seat.isAvailable()) {
    showError('Seat is occupied');
    return;
  }
  
  // ALLOW selection - whether partial or not
  seat.select();
  seat.status = 3; // Mark as selected
  
  // If partial, notify user about auto-assignment
  if (seat.partiallyAvailable == true) {
    showInfoToast(
      message: 'Seat ${seat.label} will be assigned for available segments. Other segments will be auto-assigned.'
    );
  }
  
  // Proceed with selection
  onSeatPressed(true, seat);
}
```

#### 3. Info Notification for Partial Seat Selection

**Notification Specification:**
```javascript
{
  "type": "info_toast",
  "message": "Seat {seat_number} will be assigned for available segments. Other segments will be auto-assigned.",
  "duration": 3000, // 3 seconds
  "position": "bottom",
  "dismissible": true
}
```

**Example Implementation (React/JavaScript):**
```javascript
function handleSeatClick(seat) {
  if (!seat.is_available) {
    showError('Seat is occupied');
    return;
  }
  
  // ALLOW selection
  seat.status = 3; // Selected
  
  // Show info if partial
  if (seat.partially_available === true) {
    showToast({
      message: `Seat ${seat.label} will be used where available. Other segments will be auto-assigned.`,
      type: 'info',
      duration: 3000
    });
  }
  
  onSeatSelected(seat);
}
```

**Example Implementation (Mobile Native):**
```swift
// iOS - Swift
func handleSeatTap(_ seat: Seat) {
    guard seat.isAvailable else {
        showError("Seat is occupied")
        return
    }
    
    // ALLOW selection
    seat.status = .selected
    
    // Show info toast if partial
    if seat.partiallyAvailable {
        showToast(
            message: "Seat \(seat.label) will be used where available. Other segments will be auto-assigned.",
            duration: 3.0
        )
    }
    
    onSeatSelected(seat)
}
```

```kotlin
// Android - Kotlin
fun onSeatClick(seat: Seat) {
    if (!seat.isAvailable) {
        showError("Seat is occupied")
        return
    }
    
    // ALLOW selection
    seat.status = SeatStatus.SELECTED
    
    // Show info toast if partial
    if (seat.partiallyAvailable == true) {
        Toast.makeText(
            context,
            "Seat ${seat.label} will be used where available. Other segments will be auto-assigned.",
            Toast.LENGTH_LONG
        ).show()
    }
    
    onSeatSelected(seat)
}
```

### User Experience Flow

**Scenario: User books Kep → Phnom Penh (selects partial seat)**

1. **User opens seat selection screen**
   - Sees mix of green (available) and orange/striped (partial) seats
   - Legend shows: "⚠️ Orange = Partially available (auto-assigned for other segments)"

2. **User clicks on orange/striped seat 1**
   - Click is detected
   - System checks: `seat.partiallyAvailable === true`
   - **SELECTION IS ALLOWED**

3. **Info toast displays (3 seconds):**
   ```
   ℹ️ Seat 1 will be used where available.
   Other segments will be auto-assigned.
   ```

4. **Seat 1 changes to selected state**
   - Visual changes to blue/selected icon
   - Seat status = 3 (selected)
   - User continues to booking

5. **Booking is processed:**
   - **Kep → Kampot:** User gets seat 1 (their selection)
   - **Kampot → Phnom Penh:** System auto-assigns seat 5 (or next available)
   - Confirmation shows both seat assignments

**Alternative Scenario: User selects fully available seat**

1. **User clicks on green seat 2**
   - No partial flag
   - Seat successfully selected
   - Visual changes to blue/selected state
   - No toast message needed

2. **Booking is processed:**
   - **Entire journey (Kep → Phnom Penh):** User gets seat 2

### Testing Checklist

- [ ] Partial seats display with distinct visual indicator (orange/striped)
- [ ] Clicking partial seat ALLOWS selection (changes to selected state)
- [ ] Info toast displays when partial seat is selected
- [ ] Toast message explains auto-assignment for other segments
- [ ] Partial seat changes to selected status (status = 3)
- [ ] User can select partial seats and continue to booking
- [ ] Backend auto-assigns seats for segments where partial seat is not available
- [ ] Booking confirmation shows seat assignments for each segment
- [ ] Legend/key explains: "Orange = Partially available (auto-assigned for other segments)"
- [ ] Mobile: Toast is mobile-responsive
- [ ] Desktop: Tooltip shows on hover explaining partial availability
- [ ] Accessibility: Screen readers announce partial status and auto-assignment

---

### Handling in UI

**Available Seat (fully available):**
```dart
if (seat.status == 0 && seat.partiallyAvailable == false) {
  // Show green available seat icon
  return SeatWidget(
    iconPath: 'assets/icons/available_seat_icon.svg',
    label: seat.label
  );
}
```

**Partially Available Seat:**
```dart
if (seat.status == 0 && seat.partiallyAvailable == true) {
  // Show orange/striped partially available seat icon
  return SeatWidget(
    iconPath: 'assets/icons/partially_available_seat_icon.svg',
    label: seat.label
  );
}
```

**Selected Partially Available Seat:**
```dart
if (seat.status == 3 && seat.partiallyAvailable == true) {
  // Show selected state for partial seat
  return SeatWidget(
    iconPath: 'assets/icons/selected_partially_available_seat_icon.svg',
    label: seat.label,
    textColor: Colors.white
  );
}
```

### Complete Seat Selection Logic

**Reference Implementation (based on BookMeBus Flutter app):**

```dart
void _onSelected(Seat seat) {
  // Step 1: Try to select/deselect (toggles state)
  _preventSelectSeat(seat);
  
  // Step 2: Show info if partial seat selected
  if (seat.partiallyAvailable == true && seat.isSelected()) {
    // Show info toast (not blocking)
    showToast(
      tr('seatWillBeAutoAssignedForOtherSegments'),
      duration: Duration(seconds: 3),
    );
  }
  
  // Step 3: Notify parent widget of selection change
  if (seat.isSelected()) {
    widget.onSeatPressed(true, seat);
  } else if (seat.isAvailable()) {
    widget.onSeatPressed(false, seat);
  }
}

void _preventSelectSeat(Seat seat) {
  // Check if maximum seats reached
  if (_isReachMaximumSeat() && seat.isAvailable()) {
    AlertCustomDialog(
      context: context,
      title: tr('noMoreSeatLeft'),
      description: tr('numberOfSeatIsReachOutInThisStopOrNextStop'),
      iconPath: 'assets/icons/dialog/seat_icon.svg',
      showCancelButton: false,
      btnOkOnPress: () {},
    ).show();
  } else {
    // Allow selection - toggle the seat
    setState(() {
      seat.select(); // Toggles between available/selected
    });
  }
}

bool _isReachMaximumSeat() {
  if (widget.selectedStop.getSelectedSeatPerStop() >= 
      widget.deck.getSeatRemaining()) {
    return true;
  }
  return false;
}
```

**Simplified Version for Third-Party Integration:**

```javascript
function onSeatClick(seat, selectedStop, deck) {
  // PRIORITY 1: Check if seat is occupied
  if (seat.status === 1 || seat.status === 2) {
    showErrorDialog({
      title: 'Seat Occupied',
      message: 'This seat has already been booked.'
    });
    return;
  }
  
  // PRIORITY 2: Check maximum seats for this segment
  if (getSelectedSeatsCount(selectedStop) >= deck.seats_remaining) {
    showWarningDialog({
      title: 'No More Seats',
      message: 'Maximum seats reached for this stop or next stop.'
    });
    return;
  }
  
  // PRIORITY 3: Toggle selection (ALLOW both partial and full seats)
  if (seat.status === 3) {
    // Deselect
    seat.status = 0;
    onSeatDeselected(seat);
  } else if (seat.status === 0) {
    // Select (works for both partial and full seats)
    seat.status = 3;
    onSeatSelected(seat);
    
    // Show info if partial
    if (seat.partially_available === true) {
      showToast({
        message: `Seat ${seat.label} will be used where available. Other segments will be auto-assigned.`,
        type: 'info',
        duration: 3000
      });
    }
  }
}
```

---

## Complete Integration Example

### Scenario: Book from Kep to Phnom Penh

#### Step 1: Get Locations
```http
GET /api/v2/internal/locations
```

Extract:
- Kep: location_id = 29
- Kampot: location_id = 6
- Phnom Penh: location_id = 1

#### Step 2: Search for Direct Trip
```http
GET /api/v2/trip_availabilities?origin_id=29&destination_id=1&on_date=2026-03-01
```

If no direct trip exists, search segment by segment:

**Segment 1: Kep → Kampot**
```http
GET /api/v2/trip_availabilities?origin_id=29&destination_id=6&on_date=2026-03-01
```
Result: `trip_id: 29111`

**Segment 2: Kampot → Phnom Penh**
```http
GET /api/v2/trip_availabilities?origin_id=6&destination_id=1&on_date=2026-03-01
```
Result: `trip_id: 29111` (same trip continues)

#### Step 3: Get Seat Layout
```http
GET /api/v2/internal/internal_trip_availabilities/29111
```

#### Step 4: Parse Seat Availability

```javascript
function parseSeats(tripData, userOriginStopId, userDestinationStopId) {
  const decks = tripData.data.attributes.decks;
  const availableSeats = [];
  
  decks.forEach(deck => {
    deck.seats.forEach(row => {
      row.forEach(seat => {
        if (seat === null) return;
        
        if (seat.status === 0 && seat.partially_available === false) {
          availableSeats.push({
            label: seat.label,
            type: 'fully_available',
            selectable: true,
            icon: 'green'
          });
        } else if (seat.status === 0 && seat.partially_available === true) {
          availableSeats.push({
            label: seat.label,
            type: 'partially_available',
            selectable: true, // ✅ PARTIAL SEATS ARE SELECTABLE
            icon: 'orange_striped',
            info: 'Will be used where available. Other segments auto-assigned.'
          });
        }
      });
    });
  });
  
  return availableSeats;
}
```

#### Step 5: Display Seats to User

**UI Guidelines:**
- ✅ **Green Icon:** Fully available seats (selectable for entire journey)
- ⚠️ **Orange/Striped Icon:** Partially available seats (SELECTABLE - auto-assigned for other segments)
- ❌ **Gray Icon:** Occupied seats (not selectable)
- 🔵 **Blue Icon:** Selected seats (user's choice)

#### Step 6: Create Booking

```http
POST /api/v2/bookings
Content-Type: application/json

{
  "booking": {
    "trip_id": 29111,
    "from_stop_time_id": 1001,
    "to_stop_time_id": 1003,
    "seats": ["2", "4"],
    "passenger_details": [...]
  }
}
```

---

## Error Handling

### Common Errors

#### 1. No Trips Available
```json
{
  "data": []
}
```
**Action:** Inform user no trips found for selected route/date.

#### 2. Partial Seat Selection Attempt
```json
{
  "error": {
    "code": "PARTIAL_SEAT_NOT_ALLOWED",
    "message": "Selected seat is only partially available for your journey"
  }
}
```
**Action:** Prevent selection, show appropriate message.

#### 3. Seat Already Booked
```json
{
  "error": {
    "code": "SEAT_UNAVAILABLE",
    "message": "One or more selected seats are no longer available"
  }
}
```
**Action:** Refresh seat layout, ask user to select again.

---

## Best Practices

### 1. Real-time Seat Updates
- Refresh seat layout every 30-60 seconds during selection
- Lock seats for 10 minutes after selection
- Clear selection if lock expires

### 2. Multi-Segment Booking
- Always check if trip continues through intermediate stops
- Verify seat availability for ALL segments
- Handle partial availability correctly

### 3. User Experience
- Clearly distinguish between partial and full availability
- Provide tooltips explaining partial availability
- Show seat legends with all status types

### 4. Caching Strategy
```javascript
const cacheRules = {
  "/locations": "cache for 24 hours",
  "/trip_availabilities": "cache for 5 minutes",
  "/internal_trip_availabilities/{id}": "cache for 1 minute"
};
```

### 5. Error Recovery
- Implement retry logic with exponential backoff
- Validate seat selection before proceeding to payment
- Show clear error messages to users

---

### **⚠️ Partial Seat Booking Flow (CRITICAL - Must Implement)**
- [ ] **Parse `partially_available` flag from API response**
- [ ] **Implement visual differentiation for partial seats (orange/striped icon)**
- [ ] **ALLOW selection of partial seats (user can click and select)**
- [ ] **Display info toast when user selects partial seat**
- [ ] **Toast message: "Seat will be used where available. Other segments will be auto-assigned."**
- [ ] **Backend auto-assigns seats for segments where partial seat is not available**
- [ ] **Booking confirmation shows seat assignment for each segment**
- [ ] **Test: Clicking partial seat SELECTS it and shows info toast**


**End of Documentation**
