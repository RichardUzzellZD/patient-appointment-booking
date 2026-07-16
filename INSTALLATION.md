# Installation Guide

## Prerequisites

- Zendesk Support account (Professional or Enterprise plan)
- Admin or Agent privileges
- Modern web browser (Chrome, Firefox, Safari, Edge)

## Installation Methods

### Method 1: Upload Private App (Recommended)

1. **Download the app**
   - Clone or download this repository
   - Or download the pre-packaged `.zip` file from [Releases](https://github.com/RichardUzzellZD/patient-appointment-booking/releases)

2. **Package the app** (if cloning from source)
   ```bash
   cd patient-appointment-booking
   zip -r patient-appointment-booking.zip manifest.json assets/ translations/ -x "*.DS_Store" "*.git*"
   ```

3. **Upload to Zendesk**
   - Log in to Zendesk Support
   - Navigate to: **Admin Center** → **Apps and integrations** → **Apps** → **Zendesk Support apps**
   - Click **Upload private app** in the top-right
   - Select the `patient-appointment-booking.zip` file
   - Click **Upload**

4. **Install the app**
   - Once uploaded, the app appears in your **Private apps** list
   - Click the app name to view details
   - Click **Install**
   - Confirm the installation

5. **Verify installation**
   - Open any ticket
   - Look for **Patient Appointment Booking** in the ticket sidebar (right panel)
   - The app should load with patient details pre-filled

### Method 2: Install from Zendesk Marketplace

_Coming soon - app pending marketplace approval_

## Configuration

### No Configuration Required

The app works out-of-the-box with mock appointment data. No API keys, settings, or configuration needed for initial use.

### For Production Use

To connect to a real appointment booking backend:

1. Modify the `constants.js` file in `assets/index.html`
2. Replace `MOCK_APPOINTMENTS` array with API calls
3. Update `filterAppointments()` function to query your API
4. Add authentication headers if required
5. Re-package and re-upload the app

See [CUSTOMIZATION.md](CUSTOMIZATION.md) for detailed instructions.

## Permissions Required

The app requires the following Zendesk API permissions:
- **Read ticket data** - to fetch requester details
- **Write comments** - to post internal notes

These permissions are included by default in the Zendesk Apps Framework.

## Locations

The app appears in:
- **Ticket sidebar** (legacy interface)
- **New ticket sidebar** (Agent Workspace)

Both locations use the same app interface with responsive sizing.

## Troubleshooting

### App doesn't appear in sidebar

**Cause**: App not installed or enabled
**Solution**:
1. Go to Admin Center → Apps and integrations → Apps
2. Find Patient Appointment Booking
3. Ensure it's installed and enabled
4. Refresh your browser

### Patient details not loading

**Cause**: Ticket has no requester
**Solution**:
1. Ensure the ticket has a requester assigned
2. Verify requester has name and email
3. Check browser console for errors (F12)

### "Failed to post internal note" error

**Cause**: API permission issue or network error
**Solution**:
1. Check your Zendesk account has API write permissions
2. Verify you have agent privileges
3. Check browser network tab (F12 → Network) for failed requests
4. Try refreshing the ticket page

### App height is cut off

**Cause**: Auto-resize not working
**Solution**:
1. Refresh the ticket page
2. Check browser console for JavaScript errors
3. Ensure browser supports ResizeObserver API
4. Try a different browser

### Mock appointments not showing

**Cause**: Filters hiding all results
**Solution**:
1. Click "Find Appointments" to expand filters
2. Set Service to "All Services"
3. Set Region to "All Regions"
4. Clear the search field (click × button)

## Uninstallation

1. Navigate to: **Admin Center** → **Apps and integrations** → **Apps**
2. Find **Patient Appointment Booking** in your apps list
3. Click the three-dot menu (⋮)
4. Select **Uninstall**
5. Confirm the uninstallation

## Upgrade Instructions

To upgrade to a new version:

1. Download the new version
2. Uninstall the current version (see above)
3. Upload and install the new version (see Method 1)

**Note**: Uninstalling does NOT delete historical internal notes already posted to tickets.

## Support

- **GitHub Issues**: [Report a bug](https://github.com/RichardUzzellZD/patient-appointment-booking/issues)
- **Documentation**: Check [README.md](README.md) for detailed feature documentation
- **Customization**: See [CUSTOMIZATION.md](CUSTOMIZATION.md)
- **Email**: christopher.harms@zendesk.com

## System Requirements

- **Zendesk Support**: Professional or Enterprise plan
- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Internet**: Stable connection required for API calls
- **JavaScript**: Must be enabled

## Next Steps

After installation:
1. Read the [Usage Guide](README.md#usage-guide)
2. Review the [Mock Data](README.md#mock-data) to understand test appointments
3. Try booking a test appointment on a dummy ticket
4. Review the [Customization Guide](CUSTOMIZATION.md) to connect to your backend
