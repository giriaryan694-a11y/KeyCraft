# 🔐 KeyCraft Password Generator

A modern, sleek, and customizable password generator web application built with vanilla HTML, CSS, and JavaScript.

![KeyCraft](https://img.shields.io/badge/KeyCraft-Password%20Generator-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

- **🎨 Theme Switcher**: Toggle between dark and light modes for comfortable viewing
- **🔤 Customizable Character Sets**: 
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special characters (!@#$%^&*)
- **📏 Adjustable Length**: Generate passwords from 4 to 32 characters
- **💪 Password Strength Meter**: Visual indicator showing password security level
- **📋 One-Click Copy**: Easy copy-to-clipboard functionality
- **📱 Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **⚡ Fast & Lightweight**: No dependencies, pure vanilla JavaScript

## 🚀 Demo

Simply open the https://giriaryan694-a11y.github.io/KeyCraft/ in your browser to start generating secure passwords!

## 🎯 Usage

1. **Adjust Password Length**: Use the slider to set your desired password length (4-32 characters)
2. **Select Character Types**: Check or uncheck the boxes for:
   - Uppercase letters
   - Lowercase letters
   - Numbers
   - Special characters
3. **Generate**: Click the "Generate Password" button to create a new password
4. **Copy**: Click the "Copy" button to copy the password to your clipboard
5. **Theme**: Toggle between light and dark modes using the theme button in the top right

## 🛠️ Technical Details

### Built With
- **HTML5**: Structure and semantic markup
- **CSS3**: Modern styling with CSS custom properties for theming
- **JavaScript**: Password generation logic and interactivity

### Key Functions
- `generatePassword()`: Creates a random password based on selected options
- `updateStrength()`: Calculates and displays password strength
- `copyPassword()`: Copies generated password to clipboard
- `toggleTheme()`: Switches between light and dark themes

## 🔒 Security Notes

- All password generation happens **client-side** in your browser
- No passwords are ever sent to any server or stored anywhere
- Uses JavaScript's `Math.random()` for character selection
- For maximum security in production environments, consider using `crypto.getRandomValues()` for cryptographically secure random number generation

## 👨‍💻 Author

**Aryan Giri**

Made with ❤️ and ☕

## 🙏 Acknowledgments

- Inspired by the need for quick, secure password generation
- Built with modern web standards and best practices
- Thanks to the open-source community for inspiration

---
