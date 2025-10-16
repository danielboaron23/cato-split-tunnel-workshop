# 🎯 Workshop Exercises - CATO Split Tunnel Policy

<div dir="rtl">

## תרגילים מדורגים לסדנה

תרגילים אלו מחולקים לשלושה רמות קושי. התחילו מהתרגילים הקלים והתקדמו בהדרגה.

</div>

---

## 🟢 Beginner Exercises

### Exercise 1: Change the Theme Color (5 minutes)

**Goal:** Learn to use CSS Custom Properties

**Steps:**
1. Open `split-tunnel-policy.html` in your editor
2. Find the `:root` section (around line 12)
3. Locate this line:
   ```css
   --color-primary-green: #158864;
   ```
4. Change it to:
   ```css
   --color-primary-green: #0066cc;  /* Blue theme */
   ```
5. Save and refresh your browser

**Expected Result:** The entire interface should now have blue accents instead of green!

**Try These Colors:**
- Purple: `#9c27b0`
- Orange: `#ff5722`
- Teal: `#009688`
- Pink: `#e91e63`

**Bonus Challenge:**  
Change `--color-logo-green` to match your new theme!

---

### Exercise 2: Increase Text Size (5 minutes)

**Goal:** Understand typography variables

**Steps:**
1. Find this line in `:root`:
   ```css
   --font-size-base: 13px;
   ```
2. Change to:
   ```css
   --font-size-base: 15px;
   ```
3. Save and refresh

**Expected Result:** All text in the interface should be larger.

**Experiment:**
- What happens with `10px`? Too small?
- What happens with `20px`? Too big?
- Find the perfect size for you!

---

### Exercise 3: Adjust Spacing (10 minutes)

**Goal:** Learn spacing system

**Steps:**
1. Find these lines:
   ```css
   --spacing-sm: 8px;
   --spacing-md: 16px;
   --spacing-lg: 24px;
   ```
2. Change to:
   ```css
   --spacing-sm: 12px;
   --spacing-md: 24px;
   --spacing-lg: 32px;
   ```
3. Save and refresh

**Expected Result:** Everything should be more spacious!

**Discussion Questions:**
- Which spacing value affects the table padding?
- Which one affects the sidebar menu items?
- Try extreme values (100px) - what breaks?

---

### Exercise 4: Modify Header Height (10 minutes)

**Goal:** Understand layout measurements

**Steps:**
1. Find:
   ```css
   --header-height: 56px;
   ```
2. Change to:
   ```css
   --header-height: 80px;
   ```
3. Save and refresh

**Expected Result:** The top header bar should be taller.

**Challenge:**
Make the header height `40px`. Does everything still look good?

---

## 🟡 Intermediate Exercises

### Exercise 5: Create a Custom Chip Style (15 minutes)

**Goal:** Learn to create component variants

**Steps:**

1. **Add new CSS rule** (around line 160, after `.chip`):
   ```css
   .chip.vip {
       background-color: #fff3cd;
       border-color: #ffc107;
       color: #856404;
       font-weight: bold;
   }
   ```

2. **Apply to HTML** - Find a chip in the HTML (around line 350):
   ```html
   <div class="chip vip">
       <svg class="chip-icon icon-user" viewBox="0 0 16 16">
           <circle cx="8" cy="5" r="3"/>
           <path d="M3 14c0-2.5 2-4.5 5-4.5s5 2 5 4.5"/>
       </svg>
       VIP User
   </div>
   ```

**Expected Result:** A gold/yellow chip!

**Create More Variants:**

**Admin Chip (Red):**
```css
.chip.admin {
    background-color: #ffebee;
    border-color: #ef5350;
    color: #c62828;
}
```

**Success Chip (Green):**
```css
.chip.success {
    background-color: #e8f5e9;
    border-color: #66bb6a;
    color: #2e7d32;
}
```

---

### Exercise 6: Add Hover Effects to Table Rows (15 minutes)

**Goal:** Create interactive feedback

**Current State:**
```css
.policy-table tbody tr:hover {
    background: rgba(0, 0, 0, 0.01);  /* Very subtle */
}
```

**Your Task:**
Make it more visible:

```css
.policy-table tbody tr:hover {
    background-color: #f0f9f6;  /* Light green */
    cursor: pointer;
    transform: translateX(4px);  /* Slight shift */
    transition: all 0.2s ease;
}
```

**Expected Result:** Table rows should highlight clearly on hover!

**Bonus:**
Add a left border on hover:
```css
.policy-table tbody tr:hover {
    border-left: 4px solid var(--color-primary-green);
}
```

---

### Exercise 7: Customize the Toggle Switch (20 minutes)

**Goal:** Modify complex components

**Current Toggle:**
- Green background
- White knob
- Checkmark icon

**Your Task:** Make it red for "disabled" state

1. Find `.toggle-switch` (around line 100)
2. Create a new variant:
   ```css
   .toggle-switch.disabled {
       background-color: rgba(244, 67, 54, 0.5);  /* Red */
   }
   
   .toggle-switch.disabled::after {
       content: '✗';  /* X instead of checkmark */
       color: #f44336;
   }
   ```

3. Apply in HTML:
   ```html
   <div class="toggle-switch disabled"></div>
   <span class="toggle-label">Disabled</span>
   ```

---

### Exercise 8: Add a New Table Row (25 minutes)

**Goal:** Understand table structure and duplication

**Your Task:** Add a 6th policy row for "Marketing Team"

**Template:**
```html
<tr>
    <td>6</td>
    <td>Marketing Campaign Access</td>
    <td>Access to marketing tools only</td>
    <td>
        <div class="chip">
            <svg class="chip-icon icon-user" viewBox="0 0 16 16">
                <circle cx="8" cy="5" r="3"/>
                <path d="M3 14c0-2.5 2-4.5 5-4.5s5 2 5 4.5"/>
            </svg>
            Marketing Team
        </div>
    </td>
    <td>
        <div class="criteria-cell">
            <div class="criteria-labels">
                <div class="criteria-label">Platform:</div>
            </div>
            <div class="criteria-values">
                <div class="chip">
                    <svg class="chip-icon icon-platform" viewBox="0 0 16 16">
                        <rect x="2" y="3" width="12" height="10" rx="1"/>
                        <line x1="2" y1="6" x2="14" y2="6"/>
                    </svg>
                    Windows
                </div>
            </div>
        </div>
    </td>
    <td>
        <div class="config-cell">
            <div class="config-labels">
                <div class="config-label">Coverage:</div>
                <div class="config-label">Policy:</div>
                <div class="config-label">LAN Access:</div>
            </div>
            <div class="config-values">
                <div class="config-value">Web-only (PAC based)</div>
                <div class="config-value">Route to Cato</div>
                <div class="config-value">Allow</div>
            </div>
        </div>
    </td>
</tr>
```

**Where to Add:** Right before the `</tbody>` closing tag (around line 520)

---

## 🔴 Advanced Exercises

### Exercise 9: Create a Dark Mode Theme (30 minutes)

**Goal:** Complete theme transformation

**Steps:**

1. **Add new CSS section:**
   ```css
   /* Dark Mode Theme */
   body.dark-mode {
       background-color: #1a1a1a;
       color: #e0e0e0;
   }
   
   .dark-mode .top-header {
       background-color: #2d2d2d;
   }
   
   .dark-mode .sidebar {
       background-color: #252525;
       border-right-color: #404040;
   }
   
   .dark-mode .policy-table {
       background-color: #2d2d2d;
       color: #e0e0e0;
   }
   
   .dark-mode .policy-table thead th {
       background-color: #333333;
       border-color: #404040;
   }
   
   .dark-mode .policy-table tbody td {
       border-color: #404040;
   }
   ```

2. **Add to HTML `<body>` tag:**
   ```html
   <body class="dark-mode">
   ```

**Challenge:** Make a toggle button to switch between modes!

---

### Exercise 10: Add a New Column to the Table (45 minutes)

**Goal:** Modify complex layouts

**Task:** Add a "Status" column after the # column

**Steps:**

1. **Add CSS for new column:**
   ```css
   .col-status { width: 100px; }
   ```

2. **Add table header:**
   ```html
   <th class="col-status">Status</th>
   ```

3. **Add to each row:**
   ```html
   <td class="col-status">
       <div class="chip success">Active</div>
   </td>
   ```

**Bonus:** Create different statuses (Active, Pending, Disabled)

---

### Exercise 11: Responsive Sidebar Toggle (60 minutes)

**Goal:** Add JavaScript interactivity

**Create a collapse button:**

1. **Add CSS:**
   ```css
   .sidebar-toggle {
       position: fixed;
       top: 70px;
       left: 224px;
       width: 30px;
       height: 30px;
       background: var(--color-primary-green);
       color: white;
       border: none;
       border-radius: 50%;
       cursor: pointer;
       z-index: 1000;
   }
   
   .sidebar.collapsed {
       width: 0;
       overflow: hidden;
   }
   ```

2. **Add HTML button:**
   ```html
   <button class="sidebar-toggle">◀</button>
   ```

3. **Add JavaScript:**
   ```javascript
   document.querySelector('.sidebar-toggle').addEventListener('click', function() {
       document.querySelector('.sidebar').classList.toggle('collapsed');
       this.textContent = this.textContent === '◀' ? '▶' : '◀';
   });
   ```

---

## 🎨 Creative Challenges

### Challenge 1: Complete Redesign

**Task:** Redesign the interface with your own style

**Requirements:**
- Different color scheme
- Modified spacing
- Custom chip designs
- New hover effects

**Present your design to the group!**

---

### Challenge 2: Add Animation

**Task:** Make the interface more dynamic

**Ideas:**
- Fade-in on page load
- Slide-in menu items
- Bounce effect on buttons
- Smooth transitions everywhere

**Example:**
```css
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

.main-content {
    animation: fadeIn 0.5s ease-in;
}
```

---

### Challenge 3: Mobile Version

**Task:** Make it work on mobile (320px width)

**Hints:**
- Hide sidebar by default
- Stack table cells vertically
- Larger touch targets
- Simplified navigation

**Use media queries:**
```css
@media (max-width: 768px) {
    .sidebar {
        position: fixed;
        left: -224px;
        transition: left 0.3s;
    }
    
    .sidebar.open {
        left: 0;
    }
}
```

---

<div dir="rtl">

## 📝 סיכום והגשה

### מה למדנו?
- ✅ CSS Custom Properties
- ✅ Flexbox Layout
- ✅ Component Design
- ✅ Table Structures
- ✅ Hover Effects
- ✅ Responsive Design (מתקדם)

### הגשת עבודה (אופציונלי)
1. שמרו את הקובץ המעודכן שלכם
2. צלמו screenshot של התוצאה
3. שתפו ב-Slack/GitHub
4. הסבירו מה שיניתם ולמה

### משאבים נוספים
- [CSS-Tricks](https://css-tricks.com)
- [MDN Web Docs](https://developer.mozilla.org)
- [Can I Use](https://caniuse.com)

</div>

---

## 🎉 Congratulations!

You've completed the workshop exercises. Keep experimenting and learning!

**Next Steps:**
- Try building your own interface from scratch
- Learn JavaScript for interactivity
- Explore CSS Grid for complex layouts
- Study responsive design patterns

**Questions?** Ask your instructor or open a GitHub issue!

---

**Happy Coding! 🚀**
