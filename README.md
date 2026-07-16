Created by Chris Harms

# Patient Appointment Booking App

A Zendesk ticket sidebar application that enables support agents to book medical appointments for patients calling in. Agents can search for specific treatments, filter by service type and region, and automatically populate bookings with ticket requester details.

![Version](https://img.shields.io/badge/version-1.0-blue)
![Zendesk](https://img.shields.io/badge/Zendesk-App%20Builder-green)
![License](https://img.shields.io/badge/license-MIT-green)

## 📋 Overview

This app streamlines the medical appointment booking process directly from Zendesk tickets. Support agents can:

- **Search** for specific treatments, providers, or clinics
- **Filter** available slots by service type (GP, Dental, Mental Health, Physiotherapy, Optician) and region (Finnish cities)
- **View** detailed appointment information including provider, specialty, clinic, date, time, and duration
- **Book** appointments that automatically populate with the ticket requester's details
- **Post** booking confirmations as internal notes on the ticket

## ✨ Key Features

### 🔍 Smart Search & Filtering

- **Treatment Search**: Find appointments by typing treatments ("back pain", "CBT"), providers, specialties, or clinic names
- **Service Type Filter**: GP, Dental, Mental Health, Physiotherapy, Optician
- **Region Filter**: Helsinki, Espoo, Tampere, Turku, Oulu, Jyvaskyla
- **Collapsible Filters**: Clean UI with expandable filter panel
- **Clear Search**: Quick-clear button in search field

### 📅 Appointment Management

- **28 Mock Appointments**: Pre-populated demo data across all service types and regions
- **Date Sorting**: Slots automatically sorted by earliest available date/time
- **Color-Coded Services**: Visual badges for quick service type identification:
  - 🔵 GP - Blue
  - 🟡 Dental - Yellow  
  - 🟣 Mental Health - Purple
  - 🟢 Physiotherapy - Green
  - 🟠 Optician - Orange
- **Detailed Slot Cards**: Provider, specialty, clinic, region, date, time, duration

### 👤 Patient Integration

- **Auto-Population**: Patient details automatically pulled from ticket requester
- **Real-time Updates**: Name changes reflected immediately
- **Persistent Data**: Patient details remain after booking for same-ticket rebooking

### 🎯 Booking Workflow

**Two-Step Process:**

1. **Find & Select**
   - Browse filtered appointments
   - Select a slot (highlighted in service color)
   - Sticky "Book Selected Slot" button always visible

2. **Confirm & Book**
   - Review appointment details
   - Verify patient information  
   - Confirm booking (with loading state)
   - Automatic internal note posted to ticket

### ✅ Booking Confirmation

- **Success Banner**: Green confirmation with all appointment details
- **Internal Note**: Automatically posted to ticket with:
  - Patient name and email
  - Full appointment details (service, treatment, provider, clinic, region, date, time, duration)
  - Booking timestamp
  - Reference ID
- **Book Another**: Quick reset to book additional appointments

### 🎨 Visual Design

- **Pastel Color Palette**: Soft, easy-to-read colors for better UX
- **Responsive Layout**: Adapts to sidebar width
- **Dynamic Height**: Auto-resizes to fit content
- **Garden Components**: Built with Zendesk Garden UI library
- **Accessible**: ARIA labels, keyboard navigation, focus states

## 🚀 Installation

### Prerequisites

- Zendesk account with Admin permissions
- Zendesk Apps installed on your instance

### Steps

1. **Download the app**
   ```bash
   git clone https://github.com/RichardUzzellZD/patient-appointment-booking.git
   cd patient-appointment-booking
   ```

2. **Package the app**
   ```bash
   zip -r patient-appointment-booking.zip manifest.json assets/ translations/
   ```

3. **Upload to Zendesk**
   - Navigate to Admin Center → Apps and integrations → Apps → Zendesk Support apps
   - Click "Upload private app"
   - Select the `patient-appointment-booking.zip` file
   - Click "Upload"

4. **Install the app**
   - Find the app in your private apps list
   - Click "Install"
   - Follow the installation prompts

## 📖 Usage Guide

### For Support Agents

**Booking an Appointment:**

1. Open a ticket from a patient requesting an appointment
2. The app appears in the ticket sidebar with patient details pre-filled
3. Use filters and search to find suitable appointment slots:
   - **Search**: Type treatment name (e.g., "urgent same-day", "dental check-up")
   - **Service Filter**: Select specific service type or "All Services"
   - **Region Filter**: Select patient's preferred region or "All Regions"
4. Browse available slots (sorted by earliest date/time)
5. Click on a slot card to select it
6. Click "Book Selected Slot" at the bottom of the sidebar
7. Review the appointment and patient details
8. Click "Confirm Booking"
9. Wait for the success message
10. The booking details are automatically added as an internal note on the ticket

**Collapsing Filters:**
- Click the "Find Appointments" header to collapse/expand the filter panel
- Active filters show "(filtered)" when panel is collapsed

**Clearing Search:**
- Click the × button inside the search field to quickly clear your search term

**Booking Multiple Appointments:**
- After a successful booking, click "Book another appointment"
- Patient details persist for the same ticket
- Repeat the search and booking process

### Mock Data

The app includes 28 pre-configured appointments:

**June 30 (Same-Day)**: 13 slots from 16:00-18:00
- 3× Urgent Same-Day GP Assessments
- 3× Standard GP Assessments
- Various Dental, Mental Health, Physio, and Optician slots

**July 1 (Next Day)**: 15 slots from 08:30-15:30
- Full day coverage across all service types
- Includes named appointments (Sick Note & Referral, Annual Health Check)

**Service Type Distribution:**
- GP: 8 appointments
- Dental: 5 appointments
- Mental Health: 5 appointments
- Physiotherapy: 5 appointments
- Optician: 5 appointments

**Regions Covered:**
- Helsinki (most appointments)
- Espoo
- Tampere
- Turku
- Oulu
- Jyvaskyla

## 🏗️ Technical Architecture

### Technology Stack

- **Framework**: React 18 (via ESM imports)
- **UI Library**: Zendesk Garden 9.x
- **Styling**: styled-components 6.x
- **SDK**: Zendesk App Framework SDK 2.0
- **Build**: Zendesk App Builder (bundled in index.html)

### File Structure

```
patient-appointment-booking/
├── manifest.json                  # App configuration
├── assets/
│   ├── index.html                # Bundled React app
│   ├── logo.png                  # App icon (large)
│   └── logo-small.png            # App icon (small)
├── translations/
│   └── en.json                   # English translations
└── docs/
    ├── README.md                 # This file
    ├── ARCHITECTURE.md           # Technical deep dive
    ├── CUSTOMIZATION.md          # How to customize
    └── CHANGELOG.md              # Version history
```

### Component Architecture

```
App.jsx                           # Main application container
├── PatientDetails.jsx           # Displays ticket requester info
├── FilterPanel.jsx              # Search and filter controls
├── AppointmentSlots.jsx         # List of available appointments
└── BookingConfirmation.jsx      # Confirmation and success views
```

**Supporting Files:**
- `constants.js` - Service types, regions, colors, mock appointments
- `styles/AppStyles.js` - Styled components
- `utils/appointmentUtils.js` - Filter, format, and note-building functions

### Data Flow

1. **On Load**: Fetch ticket requester details from Zendesk API
2. **Search/Filter**: Filter `MOCK_APPOINTMENTS` array based on criteria
3. **Select Slot**: Store selected appointment in state
4. **Confirm**: Build internal note text with `buildInternalNote()`
5. **Book**: POST to Zendesk API (`/api/v2/tickets/{id}`) to add comment
6. **Success**: Show confirmation and refresh UI

### API Integration

**Zendesk Client (ZAF) Methods Used:**

```javascript
// Fetch ticket requester
zafClient.get('ticket.requester')

// Fetch ticket ID
zafClient.get('ticket.id')

// Post internal note
zafClient.request({
  url: `/api/v2/tickets/${ticketId}.json`,
  type: 'PUT',
  contentType: 'application/json',
  data: JSON.stringify({
    ticket: {
      comment: {
        body: noteBody,
        public: false
      }
    }
  })
})

// Resize iframe
zafClient.invoke('resize', { height: '800px', width: '100%' })

// Listen for color scheme changes
zafClient.on('colorScheme.changed', callback)

// Listen for requester name changes
zafClient.on('ticket.requester.name.changed', callback)
```

## 🔧 Customization

See [CUSTOMIZATION.md](docs/CUSTOMIZATION.md) for detailed instructions on:

- Adding more service types
- Adding more regions
- Changing colors
- Connecting to a real backend API
- Modifying the internal note format
- Adding custom fields

## 📊 Demo Scenarios

### Scenario 1: Urgent GP Appointment
1. **Search**: "urgent"
2. **Filter**: Service = GP, Region = Helsinki
3. **Result**: 3 urgent same-day slots at 16:00, 16:30, 18:00
4. **Book**: Select 16:00 slot with Dr. Matti Virtanen

### Scenario 2: Mental Health Session
1. **Search**: "CBT"
2. **Filter**: Service = Mental Health, Region = All
3. **Result**: 2 CBT sessions (June 30 at 16:00, July 1 at 14:00)
4. **Book**: Select earliest available

### Scenario 3: Browse All Dental
1. **Clear Search**
2. **Filter**: Service = Dental, Region = All
3. **Result**: 5 dental appointments across both days
4. **Browse**: See routine check-ups, teeth whitening, tooth extraction

## 🐛 Troubleshooting

### App doesn't load
- Check browser console for errors
- Verify Zendesk Apps are enabled
- Ensure you have agent permissions

### Patient details not showing
- Verify ticket has a requester assigned
- Check requester has name and email
- Refresh the ticket page

### Booking fails
- Check Zendesk API permissions
- Verify ticket ID is valid
- Check browser network tab for API errors
- Ensure internal notes are allowed on tickets

### Height issues
- The app auto-resizes via ResizeObserver
- If height seems wrong, refresh the ticket page
- Check for console errors related to `zafClient.invoke('resize')`

## 📜 License

MIT License - see [LICENSE](LICENSE) file for details

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/RichardUzzellZD/patient-appointment-booking/issues)
- **Discussions**: [GitHub Discussions](https://github.com/RichardUzzellZD/patient-appointment-booking/discussions)
- **Email**: christopher.harms@zendesk.com

## 🎯 Roadmap

- [ ] Backend API integration
- [ ] Real-time availability checking
- [ ] Calendar view
- [ ] SMS/Email appointment reminders
- [ ] Multi-language support
- [ ] Custom fields mapping
- [ ] Appointment cancellation/rescheduling
- [ ] Provider profiles
- [ ] Appointment history

---

**Built with ❤️ using Zendesk App Builder**
