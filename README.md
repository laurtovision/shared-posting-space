# 🌸 Fragrant Violation
**Shared Posting Space**

A nostalgic, beautifully designed web application for shared posting between two editors. Combines **early Windows HP aesthetics** with **Frutiger Aero design principles** and **Japanese/Asian visual influences**.

---

## ✨ Features

### 📝 **Blog**
- Share thoughts, stories, and articles
- Timestamped posts attributed to editors
- Full text support with line breaks preserved
- Easy deletion and management

### 📌 **Notice Board**
- Pin important announcements
- **Color-coded by priority:**
  - 🟢 **Low** (green jade)
  - 🟡 **Medium** (gold)
  - 🔴 **High** (rose pink)
- Quick reference for shared information

### 🖼️ **Collage Wall**
- Visual gallery of images
- Image titles and captions
- Responsive grid layout
- Supports external image URLs

### 📔 **Public Diary**
- Shared personal diary entries
- **Mood tracking:** Happy, Sad, Thoughtful, Tired, Confused, Frustrated, Peaceful, Inspired
- Italicized, personal reflections
- Chronologically organized

---

## 🎨 Design Philosophy

### **Early Windows HP** 🖥️
- Classic taskbar at bottom
- Beveled borders and buttons
- Functional, no-nonsense UI
- Nostalgic grid-based layout

### **Frutiger Aero** 💧
- Soft, organic gradients
- Rounded corners and smooth transitions
- Light reflections and depth
- Warm, inviting color palette

### **Japanese/Asian Influence** 🌸
- Sakura (cherry blossom) color palette
- Jade and bamboo greens
- Paper-white, elegant backgrounds
- Floating animations
- Noto Sans JP typography

### **Color Palette**
```
🔵 Aero Blue:     #a8d8ea
🔵 Aero Cyan:     #4fa3d1
🌸 Sakura Pink:   #f8d7da
🟢 Jade Green:    #b8e6d5
🟡 Accent Gold:   #d4a574
⚫ Ink Black:     #1a1a1a
⚪ Paper White:   #faf8f3
```

---

## 🚀 Quick Start

### **No Installation Required**
1. Open `index.html` in any modern web browser
2. Start posting immediately
3. Data is automatically saved to your browser

### **Customization**

**Change Editor Names:**
```html
<option value="Your Name">Your Name</option>
```

**Add More Sections:**
Duplicate a section in `index.html` and add corresponding JavaScript functions.

---

## 📋 How to Use

### **Blog Post**
1. Click 📝 **Blog** in sidebar
2. Enter title, select editor
3. Write your post
4. Click **Post to Blog**

### **Notice**
1. Click 📌 **Notices**
2. Enter title, select editor, write message
3. Choose priority level
4. Click **Pin Notice**

### **Collage Image**
1. Click 🖼️ **Collage**
2. Enter image title, select editor
3. Paste image URL
4. Add optional caption
5. Click **Add to Collage**

### **Diary Entry**
1. Click 📔 **Diary**
2. Enter title, select editor
3. Write your entry
4. Choose mood emoji
5. Click **Save Entry**

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Alt+1** | Jump to Blog |
| **Alt+2** | Jump to Notices |
| **Alt+3** | Jump to Collage |
| **Alt+4** | Jump to Diary |

---

## 💾 Data Storage

**Uses Browser LocalStorage:**
- ✅ All data saved locally (no server needed)
- ✅ Data persists across browser sessions
- ⚠️ Clearing browser cache deletes all data
- ✅ Perfect for low-tech, self-hosted setup

**To Export Data:**
Open browser DevTools (F12) → Console → Type:
```javascript
copy(JSON.stringify(localStorage.getItem('fragrantViolationData')))
```

---

## 🛠️ Future Enhancements

- [ ] Backend server integration (Node.js/Express)
- [ ] Database storage (SQLite/PostgreSQL)
- [ ] Real-time sync between editors
- [ ] User authentication & login
- [ ] Export posts as PDF/JSON
- [ ] Search and filter functionality
- [ ] Post categories and tags
- [ ] Comment system
- [ ] Image upload (drag & drop)
- [ ] Markdown support
- [ ] Dark mode toggle
- [ ] Multi-language support

---

## 📱 Responsive Design

- ✅ Desktop (1024px+)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (480px - 768px)
- ✅ Small Mobile (<480px)

---

## 🔧 Technical Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6)
- **Storage:** Browser LocalStorage
- **Fonts:** Segoe UI, Noto Sans JP, Google Fonts
- **No Dependencies:** Fully standalone application

---

## 📁 File Structure

```
shared-posting-space/
├── index.html          # Main HTML structure
├── style.css           # All styling (Aero + Windows + Asian)
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

---

## 🌐 Browser Support

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Firefox | ✅ Full |
| Safari  | ✅ Full |
| Edge    | ✅ Full |
| IE 11   | ❌ Not supported |

---

## 💡 Tips & Tricks

💡 **Blog:** Perfect for longer reflections and discussions

💡 **Notices:** Use for urgent announcements and deadlines

💡 **Collage:** Great for mood boards, inspiration, and visual ideas

💡 **Diary:** Safe space for personal thoughts and feelings

---

## 🤝 Collaboration

This space is designed for **two editors** to share content freely. To add more editors:

1. Edit all `<select>` dropdowns in `index.html`
2. Add new `<option>` tags:
   ```html
   <option value="Editor 3">Editor 3</option>
   <option value="Editor 4">Editor 4</option>
   ```

---

## 📝 Notes

- Data is stored only in your local browser
- No accounts or login required
- Fully offline-capable
- All posts are public within this shared space
- Perfect for small teams or creative partnerships

---

## 🎨 Design Credits

- **Frutiger Aero Design:** Microsoft Windows Vista/7 era
- **Early Windows HP:** Classic Windows 95/98/XP aesthetic
- **Japanese Influence:** Modern minimalism, nature colors, elegant typography
- **Color Psychology:** Calming blues, warm golds, natural greens

---

## 📄 License

Open source — feel free to use, modify, and share!

---

[Your tagline here]

[Your description here]
