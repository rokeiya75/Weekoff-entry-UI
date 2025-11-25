# Work Calendar Application

A responsive web application for creating and managing work calendars with flexible day scheduling options.

## Features

- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Weekly Calendar View**: 7-day week layout with day organization
- **Flexible Scheduling Options**:
  - Full day work schedule
  - Half-day scheduling (1st half or 2nd half)
  - Bulk operations for entire weeks
- **Intuitive UI**: Clean, modern interface with Tailwind CSS styling
- **Toggle Functionality**: Easily switch between full-day and half-day modes

## File Structure

```
project/
├── index.html      # Main application file
├── style.css       # Custom styles (if any)
└── README.md       # This documentation file
```

## Dependencies

- **Tailwind CSS** - Utility-first CSS framework for styling
- **Font Awesome** - Icon library for UI elements
- **Modern JavaScript** - Vanilla JS for functionality

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Installation & Usage

1. **Simple Setup**: Just open `index.html` in a web browser
2. **No build process required** - uses CDN for all dependencies
3. **Offline capable** - once loaded, works without internet connection

## How to Use

### Basic Operation

1. The calendar displays all 7 days of the week
2. Each day has checkboxes for different periods (All, 1st, 2nd, 3rd, 4th, 5th)
3. Check the boxes to mark working periods

### Half-Day Scheduling

1. Enable "Half working day & half weekend" checkbox
2. Dropdown menus will appear for each time period
3. Select from:
   - **Full Day** - Entire day is working
   - **1st Half** - First half of the day is working
   - **2nd Half** - Second half of the day is working

### Actions

- **Save Calendar** - Save your calendar configuration
- **Cancel** - Discard changes and exit

## Customization

### Styling

- Modify Tailwind classes in the HTML for visual changes
- Add custom CSS in `style.css` for additional styling

### Functionality

- Extend JavaScript in the `<script>` tags
- Add event listeners for additional interactions
- Connect to backend APIs for data persistence

## Development

This is a frontend-only application that can be extended with:

- Backend integration for saving calendars
- User authentication
- Multiple calendar management
- Export functionality (PDF, Excel)

## License

Open source - feel free to modify and use as needed.
