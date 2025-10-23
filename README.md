# Dana Alyahya - Portfolio Website

## 📋 Project Description

This is an enhanced personal portfolio website built as part of Assignment 2. It showcases my projects, skills, and provides a way for visitors to contact me. The website features modern interactive elements, smooth animations, and a responsive design that works seamlessly across all devices.

This project builds upon Assignment 1 by adding:
- Dynamic content with filtering and search capabilities
- Dark/light theme toggle with localStorage persistence
- Form validation with real-time feedback
- Smooth animations and transitions
- Enhanced user experience with loading states and error handling

## 🚀 Features

### 1. Dynamic Content
- **Personalized Greeting**: Time-based greeting that updates based on the time of day (Morning/Afternoon/Evening)
- **Project Filtering**: Filter projects by category (All, Games, Web, AI)
- **Live Search**: Real-time search functionality to find projects instantly
- **Expandable Details**: Click "Show Details" to expand and view more information about each project

### 2. Theme Toggle
- **Dark/Light Mode**: Toggle between dark and light themes with a single click
- **Persistent Storage**: Your theme preference is saved using localStorage and restored on subsequent visits

### 3. Form Validation
- **Real-time Validation**: Form fields are validated as you type or when you leave a field
- **Inline Error Messages**: Clear error messages appear directly below invalid fields
- **Email Validation**: Proper email format validation using regex
- **Success Confirmation**: Visual confirmation when the form is successfully submitted

### 4. Animations & Transitions
- **Smooth Scroll**: Clicking navigation links smoothly scrolls to the respective section
- **Fade-in Effects**: Sections fade in as you scroll down the page
- **Hover Effects**: Interactive hover animations on cards, buttons, and links
- **Loading States**: Spinner animations while content is loading

### 5. Error Handling
- **Form Errors**: Inline validation messages for empty or invalid fields
- **API Error Simulation**: Demonstrates error handling with a retry option
- **Empty States**: "No projects found" message when search/filter returns no results
- **Loading Indicators**: Visual feedback during data fetching operations

### 6. Responsive Design
- **Mobile-First**: Optimized for mobile devices with a collapsible navigation menu
- **Tablet & Desktop**: Adapts beautifully to larger screens with grid layouts
- **Touch-Friendly**: All interactive elements are easily accessible on touch devices

## 🛠️ Technologies Used

- **HTML5**: Semantic markup for better accessibility and SEO
- **CSS3**: Modern styling with CSS variables, Grid, Flexbox, and animations
- **JavaScript (ES6+)**: Interactive features, DOM manipulation, and event handling
- **LocalStorage API**: For persisting theme preferences and user data
- **Intersection Observer API**: For scroll-triggered animations

## 📦 How to Run Locally

1. **Download or Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/assignment-2.git
   cd assignment-2
   ```

2. **Open in Browser**
   - Simply open the `index.html` file in your web browser
   - No build process or server required!

3. **Alternative: Use a Local Server** (Optional)
   
   Using Python:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`
   
   Using Node.js (with npx):
   ```bash
   npx http-server
   ```

## 📁 Project Structure

```
assignment-2/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # All styles and animations
├── js/
│   └── script.js          # Interactive features and functionality
├── assets/
│   └── images/            # Project images (if any local images)
├── docs/
│   ├── ai-usage-report.md # Detailed AI usage documentation
│   └── technical-documentation.md # Technical details
├── README.md              # This file
└── .gitignore            # Git ignore file
```

## 🤖 AI Tools Used

This project was developed with assistance from AI tools to enhance productivity and code quality. For detailed information about AI usage, please see [docs/ai-usage-report.md](docs/ai-usage-report.md).

**Summary:**
- **Code Generation**: GitHub Copilot for boilerplate code and function suggestions
- **Debugging**: ChatGPT for troubleshooting CSS layout issues
- **Code Review**: AI-powered suggestions for code optimization
- **Documentation**: AI assistance in writing clear and comprehensive documentation

## 🎨 Design Decisions

### Color Scheme
- **Light Theme**: Clean and professional with purple accent colors (#667eea)
- **Dark Theme**: Easy on the eyes with high contrast for readability

### Typography
- System fonts for fast loading and native feel
- Clear hierarchy with appropriate font sizes and weights

### Layout
- Grid-based layout for projects and skills sections
- Maximum width containers for optimal reading experience
- Consistent spacing and padding throughout

## 🔄 Interactive Features Explained

### Project Filtering
Click on category buttons (All, Games, Web, AI) to filter projects. The page shows a loading animation and then displays only projects matching the selected category.

### Live Search
Type in the search bar to instantly filter projects by title or description. The search is debounced to avoid excessive filtering during typing.

### Theme Toggle
Click the moon/sun icon in the top-right corner to switch between dark and light themes. Your preference is automatically saved.

### Form Validation
The contact form validates:
- **Name**: Must be at least 2 characters
- **Email**: Must be a valid email format
- **Message**: Must be at least 10 characters

Validation occurs when you leave a field (blur event) and on form submission.

## 📱 Browser Compatibility

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🚀 Future Enhancements

- Integration with a real backend API for form submissions
- Add more projects with detailed case studies
- Implement a blog section
- Add animations using GSAP or Framer Motion
- Integrate with a CMS for easier content management

## 📄 License

This project is created for educational purposes as part of a web development course.

## 👤 Author

**Dana Alyahya**
- Computer Science Student
- Aspiring Game Developer

---

**Note**: This is Assignment 2, building upon the foundation created in Assignment 1. All new features have been implemented following modern web development best practices.

Last Updated: October 2025
