# QR Code Component

A clean and responsive QR code component built with HTML and CSS. This component displays a QR code card with descriptive text, designed to be mobile-friendly and visually appealing.

## Overview

This is a simple, static component that presents a QR code image within a styled card container. The design follows modern web design principles with proper spacing, typography, and responsive behavior.

## Implementation Details

### Structure

The component consists of three main files:

- **index.html** - The HTML structure
- **styles.css** - All styling and responsive design
- **images/** - Contains the QR code image and favicon

### HTML Structure

The HTML uses semantic markup with:
- A `<main>` container for the primary content
- A `.card` div that wraps the QR code and text content
- An `<img>` element for the QR code
- A `.content` section containing the title and description
- An attribution section for credits

### CSS Implementation

#### Layout Approach

1. **Flexbox Layout**: The body uses flexbox to center the card vertically and horizontally
   ```css
   body {
     display: flex;
     flex-direction: column;
     align-items: center;
     justify-content: center;
   }
   ```

2. **Card Design**: 
   - White background with rounded corners (20px border-radius)
   - Maximum width of 320px for optimal readability
   - Subtle box shadow for depth
   - Padding for internal spacing

3. **Typography**:
   - Uses Google Fonts (Outfit) with weights 400 and 700
   - Base font size of 15px
   - Color scheme using HSL values for consistency

#### Color Palette

- Background: `hsl(212, 45%, 89%)` - Light blue-gray
- Card: `hsl(0, 0%, 100%)` - White
- Title: `hsl(218, 44%, 22%)` - Dark blue
- Description: `hsl(216, 15%, 48%)` - Medium gray
- Links: `hsl(228, 45%, 44%)` - Blue

#### Responsive Design

The component includes a media query for mobile devices (max-width: 375px):
- Adjusts card padding
- Reduces title font size
- Ensures content fits smaller screens

### Key Features

1. **Responsive**: Works seamlessly on desktop and mobile devices
2. **Accessible**: Uses semantic HTML and proper alt text for images
3. **Modern Design**: Clean, minimalist aesthetic with proper spacing
4. **Cross-browser Compatible**: Uses standard CSS properties
5. **Performance**: Lightweight with no JavaScript dependencies

## File Structure

```
qr-code-component/
├── index.html
├── styles.css
├── images/
│   ├── image-qr-code.png
│   └── favicon-32x32.png
└── README.md
```

## Usage

Simply open `index.html` in a web browser. No build process or dependencies are required.

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Design Principles

1. **Mobile-First**: Designed to work well on small screens
2. **Visual Hierarchy**: Clear distinction between title and description
3. **Whitespace**: Generous padding and margins for readability
4. **Contrast**: Sufficient color contrast for accessibility

## Customization

To customize the component:

1. **Colors**: Modify the HSL values in `styles.css`
2. **Typography**: Change the Google Fonts import and font-family
3. **Spacing**: Adjust padding and margin values
4. **Card Size**: Modify the `max-width` of `.card`

## Credits

- Challenge by [Frontend Mentor](https://www.frontendmentor.io)
- Coded by Lis-phere
