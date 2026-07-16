# Changelog

All notable changes to the Patient Appointment Booking app are documented in this file.

## [1.0.0] - 2026-06-30

### Initial Release - Version 9

This is the production-ready version after 9 iterations of development with App Builder.

### Added

**Core Features:**
- Medical appointment booking directly from Zendesk ticket sidebar
- Smart search for treatments, providers, specialties, and clinics
- Multi-criteria filtering (service type + region)
- 28 pre-populated mock appointments across all service types
- Automatic patient detail population from ticket requester
- Internal note posting with complete booking details
- Two-step booking workflow (Find → Confirm)

**Service Types Supported:**
- GP (General Practice) - 8 appointments
- Dental - 5 appointments  
- Mental Health - 5 appointments
- Physiotherapy - 5 appointments
- Optician - 5 appointments

**Finnish Regions:**
- Helsinki
- Espoo
- Tampere
- Turku
- Oulu
- Jyvaskyla

**UI Enhancements:**
- Pastel color-coded service badges
- Collapsible filter panel
- Search field with quick-clear button
- Sticky "Book Selected Slot" button
- Loading states on booking confirmation
- Success banner with appointment details
- Breadcrumb navigation (Back link)
- Service-tinted slot cards
- Dynamic height auto-resize

**Technical:**
- React 18 with Zendesk Garden 9.x components
- styled-components for theming
- Zendesk App Framework SDK 2.0 integration
- ResizeObserver for dynamic iframe sizing
- Real-time ticket requester updates

### Development History

#### Version 9 (June 29, 2026 - 5:45 PM)
- Added pastel color palette across all components
- Service-specific background colors for slot cards
- Enhanced patient details panel with blue theme
- Improved success banner with green pastel
- Sticky book bar with tinted background
- Selected slot cards with stronger visual highlighting

#### Version 8 (June 29, 2026 - 5:41 PM)
- Updated mock data dates: June 30 (same-day), July 1 (next-day)
- Aligned with demo schedule requirements
- 13 slots on June 30 from 16:00-18:00
- 15 slots on July 1 from 08:30-15:30

#### Version 7 (June 29, 2026 - 5:39 PM)
- Refined GP appointments to focus on urgent and standard assessments
- 3× Urgent Same-Day Symptom Assessment
- 3× Standard GP Assessment
- Retained named variants (Sick Note, Annual Health Check)

#### Version 6 (June 29, 2026 - 5:36 PM)
- Updated appointment categories to reflect service types
- Made GP treatments more realistic and varied
- Improved treatment names for all service types

#### Version 5 (June 29, 2026 - 5:34 PM)
- Expanded mock data from 15 to 28 appointments
- Added slots for tomorrow (16:00-18:00) and day after (full day)
- Improved filter effectiveness with more test data

#### Version 4 (June 29, 2026 - 1:44 PM)
- Increased initial height from 550px to 800px
- Added ResizeObserver for dynamic content-based height
- Automatic iframe resize on content changes

#### Version 3 (June 29, 2026 - 1:42 PM)
- Changed regions to Finnish cities (Helsinki, Espoo, Tampere, etc.)
- Updated all mock appointments with Finnish clinic names
- Updated mock phone number to Finnish format (+358)
- Changed date locale to fi-FI

#### Version 2 (June 29, 2026 - 1:38 PM)
**Major Visual & Workflow Improvements:**
- Color-coded service badges
- Date/time as primary slot element
- Stronger patient card design
- Cleaner section headings
- No scroll-within-scroll (natural scrolling)
- Collapsible filter panel with active indicator
- Search clear button
- Slots sorted by earliest date/time
- Sticky CTA bar for booking
- Breadcrumb back navigation
- Service type visible on confirm screen
- Loading state on confirm button
- Single consolidated success state
- Patient details persist on reset

#### Version 1 (June 29, 2026 - 1:34 PM)
**Initial Build:**
- Two-step booking workflow
- Patient details auto-population
- Search, filter, and browse appointments
- Slot selection with visual feedback
- Booking confirmation with internal note posting
- Mock data across 5 service types and 6 regions

### Known Limitations

- Uses mock data (no backend API connection)
- Dates are hardcoded (June 30 - July 1, 2025)
- No appointment cancellation/rescheduling
- No real-time availability updates
- Single language (English) only
- No custom field mapping

### Roadmap

See [README.md](README.md#roadmap) for planned features.

---

## Development Prompts Archive

### Original Request
> "I need an app that allow me to book appointments on behalf of my patients calling in. They will call me to get an appointment for GP, Dental, mental, etc and i need to be able to filter by region and find free slots for them. Please add mock data as we don't have the backend yet connected. But from a flow it should take over the details from the ticket requester when booking and write back the details into the ticket as an internal note."

### Feature Request
> "And I need to be able to search for specific treatments"

### Regional Update
> "regions should be focused on finland"

### Date Update
> "i like the app but we need to update the dates and time slots the demo is tomorrow at 2 PM. I needs slot starting at 4 PM and a few for the next day."

### Treatment Focus
> "and the appointment categories needs to reflect the service types, I'll probably filter for GP"

### GP Workflow
> "The way should be that i filter for GP, and then it should show relevant available slots. same day appointment (urgent) and maybe standard within 12 hours."

### Date Correction
> "just to be clear tomorrow is the 30.06. and that would be the same day, 1st of july would be within 12 hours. adjust accordingly."

### Visual Improvements
> "nice now make some suggestions for visual improvements as we did for the other app. Light pastel colors that make it easier to distinguish and more visual appealing"

---

## License

MIT License - Copyright (c) 2026 Chris Harms / Zendesk
