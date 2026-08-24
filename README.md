# 🧹 Cleaning Assessment Form

A professional, multi-page cleaning assessment form designed for **King of Maintenance & Queen of Dust** to streamline client intake and service planning.

## 📋 Overview

This form helps cleaning service providers quickly assess property conditions, client requirements, and service priorities before a cleaning appointment. It's designed to:
- Capture essential client information
- Understand property layout and condition
- Identify specific cleaning priorities
- Note access requirements and special instructions
- Confirm service details

## ✨ Features

### 5-Page Progressive Form
1. **Welcome** — Friendly introduction
2. **Client Details** — Name, contact, address, bedrooms, bathrooms, pets
3. **Service & Condition** — Service type, home condition, hours, occupancy
4. **Priorities & Tasks** — Detailed task checkboxes for each room
5. **Access & Confirmation** — Supplies, access notes, date, final confirmation

### User Experience
- ✅ Progress bar showing completion status
- ✅ Smooth page transitions with back/next navigation
- ✅ Mobile-responsive design
- ✅ Professional rose/mauve color scheme
- ✅ Form validation (required fields)
- ✅ Success confirmation screen
- ✅ Fast & lightweight (pure HTML/CSS/JavaScript)

## 🎨 Design

**Color Scheme:**
- Primary: `#b76e79` (Rose mauve)
- Secondary: `#c98b98` (Lighter mauve)
- Accent: `#70a870` (Success green)
- Background: `#fefefe` (Off-white)

**Typography:** System fonts for fast loading

## 📦 Files

```
index.html          Main form file (all-in-one: HTML + CSS + JavaScript)
README.md          This file
```

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)
1. Go to repository **Settings** → **Pages**
2. Select **main** branch as source
3. Form will be live at: `https://royalsolutionskent-ai.github.io/cleaning-assessment-form/`

### Option 2: Local Testing
1. Download or clone the repository
2. Open `index.html` in any modern web browser
3. No server required

## 📝 Form Fields

### Page 2: Client Details
- Full Name (required)
- Contact Number (required)
- Property Address & Postcode (required)
- Number of Bedrooms (required)
- Number of Bathrooms (required)
- Pets in Home (required)

### Page 3: Service & Condition
- Type of Clean: Standard Regular / One-Off / Deep Clean / End of Tenancy / Move-In/Out
- Overall Condition: Tidy / Average / Needs Attention / Heavily Soiled
- Hours Booked: 1hr to 3+ hours
- Will Anyone Be Home: Yes/No

### Page 4: Priorities & Tasks
**Kitchen:** Worktops, Sink, Appliances, Microwave, Cupboards, Floor
**Bathroom:** Toilet, Bath/Shower, Sink/Mirrors, Tiles, Floor
**Living Areas:** Dusting, Vacuuming, Mopping, Skirting boards, Bins
**Extra Requests:** Open text field for special instructions

### Page 5: Access & Confirmation
- Cleaning Supplies: Client provides / Bring supplies / Mix of both
- Access Instructions: Free text for gate codes, parking, key location
- Date of Clean (required, date picker)
- Confirmation checkbox (required)

## 🔧 Customization

### Add Your Logo
Replace the placeholder in the header:
```html
<img src="your-logo.png" alt="Your Company Name">
```

### Change Colors
Edit the CSS color values:
```css
color: #b76e79;  /* Primary rose */
background: linear-gradient(90deg, #b76e79, #c98b98);  /* Gradient */
```

### Connect to Email/Google Sheets
Add form submission handling in the JavaScript:
```javascript
document.getElementById('assessmentForm').addEventListener('submit', function(e) {
  e.preventDefault();
  // Send formData to your backend/Google Sheets API
  sendFormData(new FormData(this));
});
```

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Data Handling

Currently, the form:
- ✅ Validates on client-side
- ✅ Shows success message
- ❌ Does NOT submit data (ready for you to connect)

To capture responses, connect to:
- Google Sheets API
- Email service (Formspree, Basin, etc.)
- Custom backend endpoint
- CRM system

## 📄 License

This form is provided as-is for **King of Maintenance & Queen of Dust** use.

## 🤝 Support

For issues or customizations, open an issue in this repository.

---

**Made with 💜 for professional cleaning services**
