# 🏠 Premium Estate - Single House Listing Website

A modern, responsive single-page web application for selling a premium house. Built with HTML5, CSS3, TailwindCSS, and vanilla JavaScript.

## ✨ Features

- **Modern Design**: Clean, premium real estate aesthetics with neutral tones
- **Mobile-First**: Fully responsive design that looks great on all devices
- **Interactive Gallery**: Lightbox-style image viewer with smooth animations
- **Contact Form**: Functional contact form with validation
- **WhatsApp Integration**: Direct WhatsApp messaging
- **Smooth Animations**: Elegant scroll effects and hover animations
- **SEO Optimized**: Meta tags and structured content
- **Performance Optimized**: Lazy loading and efficient code

## 🚀 Quick Start

1. **Clone or Download** the project files
2. **Open** `index.html` in your browser
3. **Customize** the content as needed (see customization guide below)

## 📁 Project Structure

```
ev/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## 🎨 Customization Guide

### 1. Update House Information

Edit the following sections in `index.html`:

- **Hero Section**: Update title, description, and phone number
- **Features Section**: Modify bedroom/bathroom counts and features
- **Contact Information**: Update phone, email, and viewing hours

### 2. Replace Images

The website currently uses placeholder images from Unsplash. To use your own images:

1. **Upload your images** to a hosting service (or use local files)
2. **Update the gallery** in `script.js` (lines 45-75)
3. **Replace the hero image** in `index.html` (line 67)

### 3. Update Contact Information

Update these elements in `index.html`:

```html
<!-- Phone number -->
<a href="tel:+905309318235">+90 530 931 82 35</a>

<!-- WhatsApp link -->
<a href="https://wa.me/905309318235">+90 530 931 82 35</a>

<!-- Email -->
<a href="mailto:info@premiumestate.com">info@premiumestate.com</a>
```

### 4. Add Google Maps

To integrate Google Maps:

1. **Get a Google Maps API key** from [Google Cloud Console](https://console.cloud.google.com/)
2. **Replace the map placeholder** in `index.html` (around line 280)
3. **Add your coordinates** and API key

### 5. Customize Colors

The website uses TailwindCSS classes. To change colors:

- **Primary Blue**: Replace `blue-600` with your preferred color
- **Background**: Modify `bg-gray-50` and `bg-white` classes
- **Text**: Update `text-gray-900` and `text-gray-600` classes

## 🌐 Deployment Options

### Option 1: Vercel (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Deploy**:
   ```bash
   vercel
   ```

### Option 2: Netlify

1. **Drag and drop** the project folder to [Netlify](https://netlify.com)
2. **Or use Netlify CLI**:
   ```bash
   npm install -g netlify-cli
   netlify deploy
   ```

### Option 3: Firebase Hosting

1. **Install Firebase CLI**:
   ```bash
   npm install -g firebase-tools
   ```

2. **Initialize and deploy**:
   ```bash
   firebase login
   firebase init hosting
   firebase deploy
   ```

### Option 4: GitHub Pages

1. **Push to GitHub** repository
2. **Enable GitHub Pages** in repository settings
3. **Select source branch** (usually `main` or `master`)

## 📱 Mobile Optimization

The website is already mobile-optimized with:

- **Responsive design** using TailwindCSS
- **Touch-friendly** buttons and navigation
- **Optimized images** for mobile loading
- **Mobile menu** for smaller screens

## 🔧 Technical Details

### Dependencies

- **TailwindCSS**: Utility-first CSS framework
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family
- **Vanilla JavaScript**: No framework dependencies

### Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### Performance Features

- **Lazy loading** for images
- **Debounced scroll** events
- **Optimized animations** with CSS transforms
- **Minimal JavaScript** bundle

## 📞 Contact Integration

The website includes:

- **Phone calls**: `tel:+905309318235`
- **WhatsApp**: `https://wa.me/905309318235`
- **Email**: `mailto:info@premiumestate.com`
- **Contact form**: Sends to dummy endpoint (customize as needed)

## 🎯 SEO Features

- **Meta tags** for social sharing
- **Structured content** with semantic HTML
- **Fast loading** times
- **Mobile-friendly** design
- **Accessible** navigation

## 🔒 Security Considerations

- **No sensitive data** in client-side code
- **Form validation** on both client and server side
- **HTTPS recommended** for production
- **Content Security Policy** ready

## 📈 Analytics Integration

To add Google Analytics:

1. **Get your tracking ID** from Google Analytics
2. **Add this script** before `</head>` in `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**: Check image URLs and CORS settings
2. **Form not working**: Ensure JavaScript is enabled
3. **Mobile menu not working**: Check for JavaScript errors in console
4. **Slow loading**: Optimize image sizes and use CDN

### Debug Mode

Open browser console to see:
- Website load status
- Contact information
- Any JavaScript errors

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Support

For questions or support:
- **Email**: info@premiumestate.com
- **Phone**: +90 530 931 82 35
- **WhatsApp**: +90 530 931 82 35

---

**Built with ❤️ for premium real estate marketing** # ev
