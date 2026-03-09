# Social Impact Platform Blueprint

## 1) Product Vision
Create a trusted, mobile-first platform that helps donors discover verified orphanages/NGOs with real-time needs, then schedule meal/resource support without duplication.

### Primary Outcomes
- Reduce uncertainty for donors by showing **live, location-based need**.
- Improve planning for orphanages via a **pledge calendar** and predictable support.
- Build trust through **verification workflows**, transparent activity, and status history.

---

## 2) User Roles & Capabilities

### A. Donor (General Public)
- Sign up/login.
- Search orphanages by city, PIN, and "near me" proximity.
- Filter by need category (food/clothes/books/medical) and urgency.
- View orphanage profile, verification badge, live need status, and upcoming unfilled days.
- Pledge a meal/resource for a specific date (birthday/anniversary/general).
- Schedule visit or delivery slot and receive reminders.

### B. Orphanage Admin (Manager)
- Create and maintain orphanage profile.
- Add geolocation (map pin).
- Update daily requirement (e.g., "Need dinner for 50 today").
- Post live status updates (Green/Yellow/Red).
- Upload verification docs and supporting media.
- Manage incoming pledges and mark as completed.

### C. Super Admin (Platform Team)
- Review and approve/reject verification applications.
- Moderate suspicious profiles/content.
- Configure notification rules and shortage thresholds.
- View analytics (critical shortages resolved, donor engagement, response time).

---

## 3) Feature Roadmap

## Phase 1 — MVP (6–8 weeks)
1. Authentication + role-based access.
2. Orphanage profile creation/edit.
3. Search by city/PIN + listing page.
4. Live Need Tracker (Green/Yellow/Red + text need updates).
5. Basic pledge flow (book a date, category, quantity).
6. Verification submission (certificate upload) and manual Super Admin approval.
7. Mobile-responsive UI for key journeys.

## Phase 2 — Core Scale (8–12 weeks)
1. Map-based proximity search (lat/lng + radius filter).
2. Smart matching: show urgent + nearby orphanages first.
3. Critical shortage notifications (push/email/SMS).
4. Calendar occupancy view (covered vs uncovered meals).
5. Donor dashboard: pledge history, reminders, impact summary.
6. Admin dashboard: demand forecast from member strength + pledges.

## Phase 3 — Trust & Optimization (12+ weeks)
1. Evidence of fulfillment (delivery confirmation with optional photo + OTP/check-in).
2. Fraud/risk heuristics (anomaly detection, repeated cancellation patterns).
3. Transparent reputation indicators (response rate, completion rate).
4. Corporate/group donation campaigns.
5. Multi-language support and accessibility hardening.

---

## 4) UX / UI Design Concept

## Design Principles
- **Trust-first:** verification badges, clear status color semantics, transparent activity timeline.
- **Action-first:** every page ends with a clear CTA (Pledge Meal, Contact, Schedule Visit).
- **Mobile-first:** one-thumb friendly controls, sticky CTA, minimal form friction.
- **Low-cognitive load:** concise cards, icon + color coding, progressive disclosure.

## Visual Language
- Color system:
  - Green = stocked/safe
  - Yellow = low supplies
  - Red = critical shortage
  - Neutral blue/gray for primary UI
- Typography: highly legible sans-serif, large touch targets.
- Components: status chips, verification badge, trust panel, need meter, pledge calendar.

## Key Screens
1. **Home / Discovery**
   - Search bar (city/PIN/current location).
   - Quick urgency toggles: Critical, Food Today, Nearby.
   - Featured urgent orphanages carousel.
2. **Orphanage Listing**
   - Card layout with distance, status chip, member count, verification badge.
   - Sort options: nearest, most urgent, newly updated.
3. **Orphanage Profile**
   - Header: name, verified badge, map snippet, contact.
   - Live need panel (today’s requirement + urgency).
   - Pledge calendar (covered/uncovered dates).
   - Photo gallery + compliance documents section.
4. **Donor Pledge Flow**
   - Stepper: select date → category → quantity/budget → visit/delivery method → confirm.
5. **Admin Dashboard**
   - Today’s status update card.
   - Pending/unfulfilled needs list.
   - Upcoming pledges calendar.
   - Quick update buttons for Green/Yellow/Red.
6. **Super Admin Verification Panel**
   - Queue with document previews, profile details, and approve/reject actions.

---

## 5) Database Structure (Extended)

## 5.1 Core Tables (as requested)

### `users`
- `user_id` (PK)
- `full_name`
- `email` (UNIQUE)
- `password_hash`
- `role` ENUM('Donor','Orphanage_Admin','Super_Admin')
- `phone_number`
- `created_at`

### `orphanages`
- `orphanage_id` (PK)
- `admin_id` (FK -> users.user_id)
- `name`
- `address_line`
- `city`
- `state`
- `pincode`
- `latitude`
- `longitude`
- `total_members`
- `verification_status` ENUM('Pending','Verified','Rejected')
- `description`

### `needs_status`
- `need_id` (PK)
- `orphanage_id` (FK -> orphanages.orphanage_id)
- `category` ENUM('Food','Clothing','Medical','Education')
- `priority_level` ENUM('High','Medium','Low')
- `description`
- `is_fulfilled` BOOLEAN
- `updated_at`

### `pledges`
- `pledge_id` (PK)
- `donor_id` (FK -> users.user_id)
- `orphanage_id` (FK -> orphanages.orphanage_id)
- `event_type` ENUM('Birthday','Anniversary','General')
- `scheduled_date`
- `status` ENUM('Pledged','Completed','Cancelled')

## 5.2 Recommended Supporting Tables

### `verification_documents`
- `document_id` (PK)
- `orphanage_id` (FK)
- `doc_type` (NGO Registration, Tax Certificate, etc.)
- `file_url`
- `review_status` ENUM('Pending','Approved','Rejected')
- `reviewed_by` (FK -> users.user_id, nullable)
- `review_notes`
- `uploaded_at`

### `orphanage_media`
- `media_id` (PK)
- `orphanage_id` (FK)
- `media_type` ENUM('Photo','Video')
- `file_url`
- `caption`
- `uploaded_at`

### `need_updates` (status timeline)
- `update_id` (PK)
- `orphanage_id` (FK)
- `status_color` ENUM('Green','Yellow','Red')
- `meal_type` ENUM('Breakfast','Lunch','Dinner','General')
- `required_people_count`
- `note`
- `effective_date`
- `created_by` (FK -> users.user_id)
- `created_at`

### `delivery_slots`
- `slot_id` (PK)
- `orphanage_id` (FK)
- `date`
- `start_time`
- `end_time`
- `capacity_limit`

### `notifications`
- `notification_id` (PK)
- `user_id` (FK)
- `type` ENUM('CriticalShortage','PledgeReminder','VerificationUpdate')
- `title`
- `body`
- `is_read` BOOLEAN
- `created_at`

### `saved_preferences`
- `preference_id` (PK)
- `user_id` (FK)
- `preferred_city`
- `preferred_pincode`
- `radius_km`
- `notify_food_only` BOOLEAN
- `notify_critical_only` BOOLEAN

---

## 6) Data Flow (High Level)
1. Admin posts/updates today’s need + urgency.
2. System writes to `needs_status` and `need_updates` timeline.
3. Notification service matches nearby donors by city/radius and sends alerts.
4. Donor opens alert, reviews profile/trust panel, creates pledge.
5. Pledge reserves date/slot and updates coverage indicators.
6. On completion, admin marks fulfilled; donor receives impact confirmation.

---

## 7) Core Technical Logic

## Proximity Query (Geo Search)
- Store coordinates in `orphanages`.
- Use PostGIS (`ST_DWithin`) or Haversine formula for distance sorting.
- Return nearest + urgent results first.

Pseudo-SQL:
```sql
SELECT o.*, 
       (6371 * acos(cos(radians(:lat)) * cos(radians(o.latitude)) * 
        cos(radians(o.longitude) - radians(:lng)) + 
        sin(radians(:lat)) * sin(radians(o.latitude)))) AS distance_km
FROM orphanages o
WHERE o.verification_status = 'Verified'
ORDER BY distance_km ASC;
```

## Urgency Prioritization
- Priority score = status weight + shortage age + unmet member ratio.
- Example weight: Red=100, Yellow=60, Green=20.

## Capacity Logic (Food Estimation)
- Daily meal estimate = `total_members * meals_per_person_per_day * std_portion_cost`.
- Show donor-friendly suggestion: “Estimated dinner support: ₹X for 50 members.”

## Overbooking Prevention
- Before confirming pledge, check if date + meal type is already fully covered.
- If covered, suggest next high-priority slot.

---

## 8) Verification & Trust Framework
1. Mandatory NGO certificate upload during onboarding.
2. Multi-step review by Super Admin (document check + address validation).
3. Verified badge only after approval.
4. Public trust panel:
   - verification status
   - last update time
   - completion rate
   - recent fulfilled pledges count
5. Abuse reporting mechanism for donors.

---

## 9) Notification Strategy
- Trigger when:
  - status turns Red,
  - unfilled meal within next X hours,
  - pledge reminder 24h before scheduled date.
- Channels by phase:
  - MVP: in-app + email
  - Scale: push + SMS/WhatsApp integration
- Donor controls frequency and category preferences.

---

## 10) Suggested Tech Stack
- Frontend: Next.js + TypeScript + Tailwind CSS + component library (shadcn/ui or MUI).
- Backend: Node.js (NestJS/Express) or Django REST.
- Database: PostgreSQL (+ PostGIS for location).
- Auth: JWT + refresh tokens (or managed auth provider).
- Storage: S3-compatible object storage for certificates/media.
- Notifications: Firebase Cloud Messaging + email provider + SMS gateway.
- Maps: Google Maps or Mapbox.

---

## 11) MVP Success Metrics
- Time to first pledge after signup.
- % urgent needs fulfilled within 24 hours.
- Donor repeat pledge rate.
- Verification approval turnaround time.
- Ratio of unfulfilled meal slots over time (should decrease).
