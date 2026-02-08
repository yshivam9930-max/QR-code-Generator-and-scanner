# QR Code Generator & Scanner

A modern, responsive web application for generating and scanning QR codes directly in your browser. No installation or server required!

![QR Code App](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 🌟 Features

### 📱 QR Code Generator
- **Multiple QR Code Types**: Generate QR codes for different purposes
  - Plain Text
  - Website URLs
  - Email addresses
  - Phone numbers
  - SMS messages
  - WiFi credentials
- **Customizable Sizes**: Choose from three size options (128px, 256px, 512px)
- **Download Functionality**: Save generated QR codes as PNG images
- **High Quality**: Uses error correction level H for maximum reliability
- **Real-time Preview**: Instantly see your QR code as you type

### 🔍 QR Code Scanner
- **Real-time Scanning**: Live camera feed with instant QR code detection
- **Audio Feedback**: Beep sound on successful scan
- **Copy to Clipboard**: Quickly copy scanned results
- **Camera Controls**: Easy start/stop controls
- **Error Handling**: Clear error messages and camera permission guidance
- **Mobile Friendly**: Works on smartphones and tablets

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Camera access (for scanning functionality)
- Internet connection (for loading external libraries)

### Installation

1. **Download the File**
   ```bash
   # Clone or download the qr-code-app.html file
   ```

2. **Open in Browser**
   - Simply double-click the `qr-code-app.html` file, or
   - Right-click and select "Open with" your preferred browser

That's it! No installation, no dependencies to install locally.

## 📖 Usage Guide

### Generating QR Codes

1. **Select QR Code Type**
   - Choose from the dropdown menu (Text, URL, Email, Phone, SMS, WiFi)

2. **Enter Content**
   - Type or paste the content you want to encode
   - The app automatically formats certain types (e.g., adds "mailto:" for emails)

3. **Choose Size**
   - Select Small (128px), Medium (256px), or Large (512px)

4. **Generate**
   - Click the "Generate QR Code" button
   - Your QR code appears instantly

5. **Download**
   - Click "Download QR Code" to save as PNG image

### Scanning QR Codes

1. **Start Camera**
   - Switch to the "Scanner" tab
   - Click "Start Camera" button
   - Allow camera access when prompted

2. **Scan Code**
   - Point your camera at a QR code
   - The app automatically detects and decodes it
   - You'll hear a beep sound on successful scan

3. **Use Result**
   - View the decoded content
   - Click "Copy to Clipboard" to copy the result

4. **Stop Camera**
   - Click "Stop Camera" when finished

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Structure and markup
- **CSS3**: Styling with gradients, animations, and responsive design
- **JavaScript (ES6+)**: Application logic and functionality

### External Libraries
- **QRCode.js** (v1.0.0): QR code generation
  - High-quality QR code creation
  - Multiple error correction levels
- **ZXing** (latest): QR code scanning
  - Browser-based barcode scanning
  - Multi-format support

### Browser Compatibility
- ✅ Chrome/Edge (v90+)
- ✅ Firefox (v88+)
- ✅ Safari (v14+)
- ✅ Opera (v76+)
- ⚠️ Internet Explorer: Not supported

### Responsive Design
- Mobile phones (320px and up)
- Tablets (768px and up)
- Desktops (1024px and up)

## 🎨 Features Breakdown

### Design Elements
- **Modern UI**: Clean, professional interface with gradient backgrounds
- **Tab Navigation**: Easy switching between Generator and Scanner
- **Animations**: Smooth transitions and fade effects
- **Color Scheme**: Purple gradient theme with accent colors
- **Icons**: Emoji-based icons for better visual appeal

### User Experience
- **Instant Feedback**: Visual and audio confirmations
- **Error Messages**: Clear, helpful error notifications
- **Loading States**: Visual indicators during processing
- **Accessibility**: Keyboard navigation support
- **Mobile Optimized**: Touch-friendly controls

## 📋 Code Structure

```
qr-code-app.html
├── HTML Structure
│   ├── Tab Navigation
│   ├── Generator Section
│   └── Scanner Section
├── CSS Styles
│   ├── Layout & Grid
│   ├── Animations
│   └── Responsive Design
└── JavaScript
    ├── Tab Switching
    ├── QR Generation Logic
    ├── Scanner Controls
    └── Utility Functions
```

## 🔒 Privacy & Security

- **No Data Storage**: All processing happens in your browser
- **No Server Calls**: Data never leaves your device (except for loading libraries)
- **Camera Access**: Only used for scanning, no recording or uploads
- **Offline Capable**: Can be saved and used offline (after initial library load)

## 💡 Use Cases

- **Business Cards**: Generate QR codes linking to contact information
- **Event Management**: Create QR codes for event check-ins
- **WiFi Sharing**: Share WiFi credentials without typing passwords
- **Marketing**: Add QR codes to promotional materials
- **Product Tracking**: Scan QR codes for inventory management
- **URL Shortening Alternative**: Quick access to websites
- **Document Verification**: Validate documents with embedded QR codes

## 🐛 Troubleshooting

### Camera Not Working
- **Check Permissions**: Ensure browser has camera access
- **HTTPS Required**: Some browsers require HTTPS for camera access
- **Try Different Browser**: Some browsers have better camera support
- **Check Camera**: Make sure no other app is using the camera

### QR Code Not Generating
- **Enter Content**: Make sure you've entered text/URL
- **Check Format**: Verify the format matches the selected type
- **Browser Console**: Check for JavaScript errors (F12)

### QR Code Not Scanning
- **Lighting**: Ensure good lighting conditions
- **Distance**: Hold camera 6-12 inches from QR code
- **Focus**: Make sure QR code is clear and in focus
- **Cleanliness**: Ensure camera lens is clean

## 🚀 Future Enhancements

Potential features for future versions:
- [ ] Color customization for QR codes
- [ ] Logo/image embedding in QR codes
- [ ] Batch QR code generation
- [ ] History of generated/scanned codes
- [ ] File upload for QR code scanning
- [ ] vCard generation for contacts
- [ ] Custom error correction levels
- [ ] Export in multiple formats (SVG, PDF)
- [ ] QR code analytics

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork, modify, and improve this application. Suggestions and contributions are welcome!

## 📞 Support

If you encounter any issues or have questions:
1. Check the Troubleshooting section above
2. Ensure you're using a modern, updated browser
3. Verify camera permissions are granted
4. Check browser console for errors

## 🙏 Acknowledgments

- **QRCode.js**: For the excellent QR code generation library
- **ZXing**: For the powerful barcode scanning library
- **Modern Web Standards**: HTML5, CSS3, and ES6+ JavaScript

## 📊 Version History

### Version 1.0.0 (Current)
- Initial release
- QR code generation with multiple types
- Real-time QR code scanning
- Download functionality
- Responsive design
- Tab-based interface

---

**Made with ❤️ using HTML, CSS, and JavaScript**

*No frameworks, no complex setup - just pure web technologies!*
