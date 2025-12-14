# Frontend Mentor - Product Preview Card Component Solution

This is a solution to the **Product Preview Card Component** challenge on [Frontend Mentor](https://www.frontendmentor.io/).  
Frontend Mentor challenges help you improve your coding skills by building realistic, production-ready projects.

---

## 📋 Overview

### 🔹 The Challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements
- Experience accessible content for screen readers

---

### 🖼️ Screenshot

**Desktop View**  
![Desktop Screenshot](design/desktop-version.png)

**Mobile View**  
![Mobile Screenshot](design/mobile-version.png)



---

### 🔗 Links

- **Live Site URL:** https://bytesaad.github.io/product-preview-card-component/

---

## 💡 My Process

### 🔧 Built With

- Semantic HTML5 markup
- CSS custom properties (CSS variables)
- Flexbox & CSS Grid
- Mobile-first responsive workflow
- Accessible utility classes (`.visiability-hidden`)
- Responsive images using `<picture>` and `srcset`

---

### 🧠 What I Learned

This project helped me strengthen my understanding of:

- Structuring components using **semantic HTML** (`main`, `article`, `picture`) for better accessibility and document meaning.
- Using the **`<picture>` element with `srcset` and media queries** to serve responsive images based on screen size.
- Understanding that the browser evaluates `<source>` elements **top to bottom** and selects the **first matching media condition**, which taught me to order breakpoints from **largest to smallest**.
- Handling real-world issues where an incorrectly ordered media query caused the wrong image to load on larger screens.
- Using **CSS Grid** for content spacing and **Flexbox** for alignment and layout switching.
- Managing consistent spacing, colors, and typography using **CSS custom properties**.
- Creating accessible, screen-reader-only content using the `.visiability-hidden` utility class without affecting layout or visuals.

#### Example: Accessible visually hidden text

```css
.visiability-hidden:not(:focus):not(:active) {
  width: 1px;
  height: 1px;
  position: absolute;
  overflow: hidden;
  clip: rect(0 0 0 0);
  clip-path: inset(50%);
  white-space: nowrap;
}



## 📚 Useful Resources

- [**MDN Web Docs – Flexbox**](https://developer.mozilla.org/en-US/docs/Web/CSS/flexbox)  
  For understanding flexible layouts and alignment.

- [**Kevin Powell – YouTube Channel**](https://www.youtube.com/@KevinPowell)  
  For deep dives into modern CSS, accessibility, and best practices.

---

## 👨‍💻 Author

- **Frontend Mentor:** [@ByteSaad](https://www.frontendmentor.io/profile/ByteSaad)  
- **GitHub:** [@ByteSaad](https://github.com/ByteSaad)

---

