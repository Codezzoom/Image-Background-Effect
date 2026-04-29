# 🖼️ Image Background Effect Slider

A simple and interactive **Image Comparison Slider UI** built using **HTML, CSS, and JavaScript**.
It allows users to compare two images by sliding a divider horizontally.

---

## 📸 Preview

![Image Effect Preview 1](assets/images/preview.png)

---

## 🚀 Features

- 🎚️ Interactive image comparison slider
- 🖱️ Mouse-based sliding effect
- 🖼️ Overlay image reveal
- 🎯 Smooth and responsive UI
- ⚡ Lightweight and fast
- 🧠 Real-time visual update

---

## 📁 Project Structure

```text id="f82k9d"
image-background-effect/
│── index.html
│── style.css
│── script.js
│── assets/
│   └── images/
│       ├── background.png
│       ├── original.jpg
│       ├── transparent.png
│       └── arrow.png
```

---

## 🛠 Technologies Used

- **HTML5**
- **CSS3**
- **JavaScript**

---

## ⚙️ How It Works

### 1. Select DOM Elements

```js id="h1x92k"
const imgBox = document.querySelector(".img-box");
const imgWrap = document.querySelector(".img-wrap");
const originalImg = document.querySelector("#originalImg");
const line = document.querySelector(".line");
```

- Targets main container, overlay image, and slider line

---

### 2. Set Image Width

```js id="m3ks91"
originalImg.style.width = imgBox.offsetWidth + "px";
```

- Ensures overlay image matches container width

---

### 3. Track Mouse Movement

```js id="p9z4lt"
imgBox.onmousemove = (e) => {
  let boxWidth = e.pageX - leftSpace + "px";
  imgWrap.style.width = boxWidth;
  line.style.left = boxWidth;
};
```

- Calculates cursor position
- Dynamically adjusts overlay width
- Moves slider line accordingly

---

### 4. Calculate Left Offset

```js id="t8d2qa"
let leftSpace = imgBox.offsetLeft;
```

- Determines starting position for accurate sliding

---

## 🎨 UI Highlights

### Image Comparison Area

- Displays two images:
  - Background image (full view)
  - Overlay image (revealed on slide)

---

### Slider Line

- Thin vertical divider
- Moves with cursor
- Indicates comparison position

---

### Arrow Indicator

- Centered on slider
- Improves usability
- Suggests drag interaction

---

## ▶️ How to Run

1. Download or clone the project

2. Ensure images are inside:

```id="k92md1"
assets/images/
```

3. Open `index.html` in your browser

4. Move your mouse over the image to see the effect

---

## 📌 Notes

- Works on mouse movement (desktop-focused)
- Not optimized for touch devices (yet)
- Overlay width is controlled dynamically

---

## 🔮 Future Improvements

- Add touch support (mobile swipe)
- Add smooth drag functionality instead of hover
- Add vertical slider option
- Add animation easing
- Add multiple comparison presets

---

## 📄 License

Free to use for learning and personal projects.

---

## 🙌 Author

**Github:** [https://www.github.com/codezzoom](https://www.github.com/codezzoom)
