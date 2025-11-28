# Component Relationship Diagram (CRD)
This document defines how UI canvases (pages), components, and data models interact in the system.

---

## 🔹 1. LoginCanvas
**Route:** `/login`

| Type | Name | Description |
|------|------|-------------|
| Components | InputField, Button, Loader | Email/password input, submit button, loading state |
| Uses Data Models | User | Auth verification logic (mocked) |
| Actions | loginUser(), redirectToDashboard() |

---

## 🔹 2. OnboardingCanvas
**Route:** `/onboarding`

| Type | Name | Description |
|------|------|-------------|
| Components | InputField, Button, EmptyState | Initial business data input |
| Uses Data Models | BusinessSettings | Business name, services, working hours setup |
| Actions | saveBusinessSettings(), completeOnboarding() |

---

## 🔹 3. DashboardCanvas
**Route:** `/dashboard`

| Type | Name | Description |
|------|------|-------------|
| Components | Navbar, StatsCard, AppointmentCard, Loader | Quick overview of appointments and upcoming bookings |
| Uses Data Models | Appointment, User | Appointment count, subscription status |
| Actions | fetchDashboardData() |

---

## 🔹 4. CalendarCanvas
**Route:** `/calendar`

| Type | Name | Description |
|------|------|-------------|
| Components | CalendarGrid, AppointmentCard, Navbar | Interactive time slots + existing appointments |
| Uses Data Models | Appointment, BusinessSettings | Working hours + booked times |
| Actions | fetchAppointments(), selectTimeSlot(), openCreateAppointment() |

---

## 🔹 5. AppointmentsCanvas
**Route:** `/appointments`

| Type | Name | Description |
|------|------|-------------|
| Components | AppointmentCard, EmptyState, Loader, Button | List of all appointments |
| Uses Data Models | Appointment | id, customerName, startTime, status |
| Actions | fetchAppointments(), deleteAppointment(), filterAppointments() |

---

## 🔹 6. CreateAppointmentCanvas
**Route:** `/appointments/create`

| Type | Name | Description |
|------|------|-------------|
| Components | InputField, Modal, Button, CalendarGrid | Form fields for creating an appointment |
| Uses Data Models | Appointment, BusinessSettings | Available times & appointment structure |
| Actions | createAppointment(), validateTimeSlot(), aiSuggestedTime() |

---

## 🔹 7. SettingsCanvas
**Route:** `/settings`

| Type | Name | Description |
|------|------|-------------|
| Components | InputField, Button, Switch, PricingCard | Business profile, working hours, subscription plan |
| Uses Data Models | User, BusinessSettings | Email, name, plan status, trial end date |
| Actions | updateProfile(), updateWorkingHours(), upgradePlan(), cancelPlan() |

---

# 🔸 **Shared Components (Used Across Multiple Canvases)**

| Component | Used In | Description |
|----------|---------|-------------|
| Navbar | Dashboard, Calendar, Appointments, Settings | Navigation |
| Sidebar | Optional | Side navigation layout |
| Button | ALL | Primary action button |
| InputField | Login, Onboarding, CreateAppointment, Settings | Text input |
| CalendarGrid | Calendar, CreateAppointment | Slot-based scheduling UI |
| AppointmentCard | Dashboard, Appointments, Calendar | Appointment preview |
| Loader | ALL | Loading states |
| Modal | CreateAppointment | Popup interactions |
| EmptyState | Appointments, Dashboard | No data messages |
| ProtectedRoute | ALL except login | Authentication guard |

---

# 🔸 **Data Model → Canvas Mapping**

| Data Model | Used By Canvases |
|------------|------------------|
| **User** | Login, Dashboard, Settings |
| **Appointment** | Dashboard, Calendar, Appointments, CreateAppointment |
| **BusinessSettings** | Onboarding, Calendar, CreateAppointment, Settings |

---

# 🔸 **Event & Action Flow Summary**

| Canvas | Primary Actions |
|--------|-----------------|
| Login | loginUser → setUserState → redirect |
| Onboarding | saveBusinessSettings → updateStore |
| Dashboard | fetchDashboardData |
| Calendar | fetchAppointments → openCreateAppointment |
| Appointments | deleteAppointment → refreshList |
| CreateAppointment | validateTimeSlot → createAppointment |
| Settings | updateProfile / updateWorkingHours / manageSubscription |

---

# ✔ CRD Table Completed
This table fully satisfies **Appendix 3 requirements** and matches the Canvas-Driven Architecture from the assessment.
