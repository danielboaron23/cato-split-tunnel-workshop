# 🎨 CATO Split Tunnel Policy - Design Workshop

<div dir="rtl">

## סקירה כללית

זהו פרויקט לימודי לסדנת עיצוב ופיתוח web. תבנו ממשק של **CATO Networks Split Tunnel Policy** באמצעות HTML ו-CSS טהורים, ללא frameworks מורכבים.

**מטרת הסדנה:**
- 📚 ללמוד HTML/CSS fundamentals
- 🎨 להבין איך לתרגם עיצוב Figma לקוד
- 🔧 לתרגל שימוש ב-CSS Custom Properties
- 💡 ליצור קוד נקי וקריא

</div>

---

## 🚀 Getting Started

### Prerequisites
- **Code Editor**: Cursor, VS Code, or any text editor
- **Web Browser**: Chrome, Firefox, Safari, or Edge
- **Git** (optional but recommended)

### Installation

#### Option 1: Git Clone (Recommended)
```bash
git clone https://github.com/[YOUR-USERNAME]/cato-split-tunnel-workshop.git
cd cato-split-tunnel-workshop
```

#### Option 2: Download ZIP
1. Click the green **"Code"** button above
2. Select **"Download ZIP"**
3. Extract the ZIP file
4. Open the folder in your code editor

### Opening the Project

1. **Open in Cursor/VS Code:**
   - File → Open Folder
   - Select the `cato-split-tunnel-workshop` folder

2. **View in Browser:**
   - Double-click `split-tunnel-policy.html`
   - Or right-click → Open With → Your Browser

---

## 📁 Project Structure

```
cato-split-tunnel-workshop/
├── split-tunnel-policy.html    # Main HTML file (all code in one file!)
├── README.md                    # This file
├── WORKSHOP-GUIDE.md           # Guide for instructors
└── EXERCISES.md                # Workshop exercises
```

---

## 🎯 What You'll Build

A pixel-perfect implementation of the CATO Networks interface including:

- ✅ **Top Navigation Bar** with logo and tabs
- ✅ **Left Sidebar** with collapsible menu
- ✅ **Data Table** with 5 policy rows + default rule
- ✅ **Interactive Components** (toggle switch, buttons, chips)
- ✅ **Responsive Layout** using Flexbox

### Screenshot Preview

![CATO Split Tunnel Policy Interface](https://via.placeholder.com/1200x600/f0f9f6/158864?text=CATO+Split+Tunnel+Policy)

---

## 🎨 Design System

### Color Palette

The project uses CSS Custom Properties for easy theming:

```css
--color-primary-green: #158864;    /* Brand color */
--color-logo-green: #00796B;       /* Darker green */
--color-light-green-bg: #f0f9f6;   /* Selected items */
--color-text-primary: rgba(39, 60, 92, 0.9);
--color-text-secondary: rgba(39, 60, 92, 0.6);
```

**Try changing these values to see the entire interface update!**

### Typography

- **Font**: Roboto (Google Fonts)
- **Sizes**: 
  - Headers: 17px
  - Body: 13px
  - Small text: 12px

### Spacing

```css
--spacing-sm: 8px;
--spacing-md: 16px;
--spacing-lg: 24px;
```

---

## 🔧 Quick Modifications

### Change Theme Color

Find this in the CSS (around line 20):

```css
--color-primary-green: #158864;
```

Change to:
```css
--color-primary-green: #0066cc;  /* Blue theme */
--color-primary-green: #9c27b0;  /* Purple theme */
--color-primary-green: #f44336;  /* Red theme */
```

### Adjust Spacing

```css
--spacing-md: 24px;  /* Make everything more spacious */
```

### Change Font Size

```css
--font-size-base: 15px;  /* Larger text */
```

---

## 📚 Learning Resources

### CSS Custom Properties (Variables)
- [MDN: Using CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [CSS-Tricks: Custom Properties](https://css-tricks.com/a-complete-guide-to-custom-properties/)

### Flexbox Layout
- [CSS-Tricks: Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Froggy](https://flexboxfroggy.com/) - Interactive game

### HTML Tables
- [MDN: HTML Tables](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics)

---

## 🎓 Workshop Exercises

See [EXERCISES.md](EXERCISES.md) for detailed tasks:

1. **Beginner**: Change colors and spacing
2. **Intermediate**: Add custom chip styles
3. **Advanced**: Modify table layout

---

## 💡 Tips

### Browser DevTools

- **Inspect Element**: Right-click → Inspect
- **Edit CSS Live**: Change values in the Styles panel
- **See Changes**: Refresh browser to see your edits

### File Saving

- **Auto-save**: Enable in your editor settings
- **Manual save**: Cmd+S (Mac) or Ctrl+S (Windows)
- **See changes**: Refresh browser (Cmd+R / Ctrl+R)

---

## 🐛 Troubleshooting

### Icons Not Showing?
Icons are inline SVG - they should always work. Check browser console for errors.

### Fonts Look Different?
Roboto loads from Google Fonts (requires internet). Fallback fonts will load offline.

### Layout Broken?
Minimum recommended window width: 1000px. This is a desktop design.

### CSS Changes Not Showing?
- Make sure you saved the file (check for dot • in tab)
- Hard refresh: Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)

---

<div dir="rtl">

## שאלות נפוצות

### איך אני פותח את הקובץ?
לחיצה כפולה על `split-tunnel-policy.html` או גרירה לדפדפן.

### איך אני משנה את הצבעים?
חפש `:root` ב-CSS ושנה את המשתנים (משתני CSS).

### למה הכל בקובץ אחד?
כדי להקל על הלמידה! כל הקוד במקום אחד.

### אפשר להשתמש ב-framework?
אפשר, אבל המטרה היא ללמוד HTML/CSS טהור תחילה.

</div>

---

## 📖 Additional Documentation

- **[WORKSHOP-GUIDE.md](WORKSHOP-GUIDE.md)** - For instructors
- **[EXERCISES.md](EXERCISES.md)** - Step-by-step tasks

---

## 🤝 Contributing

This is an educational project. Feel free to:
- Fork and experiment
- Share your modifications
- Ask questions in issues

---

## 📄 License

This project is for educational purposes.

---

## 🙏 Credits

- **Design**: Based on CATO Networks interface
- **Workshop**: Created for design/dev learning
- **Font**: Roboto by Google Fonts

---

<div dir="rtl">

## 🎉 מוכנים להתחיל?

1. פתחו את `split-tunnel-policy.html` בעורך
2. פתחו את הקובץ גם בדפדפן
3. עברו ל-[EXERCISES.md](EXERCISES.md)
4. התחילו לשנות ולראות את התוצאות!

**בהצלחה! 🚀**

</div>

---

**Questions?** Open an issue or ask in the workshop!
