# 🌟 Spotlight Effect (Web Animation)

This guide explains the **spotlight effect** conceptually and highlights key parts of the code so you can understand how it works in practice.

---

## 🧠 Concept

The **spotlight effect** creates the illusion of a moving light source that follows the user's cursor.

- The page is covered with a **dark overlay**
- A **transparent circular area** reveals content underneath
- The circle follows the mouse smoothly

---

## 🧩 Core Idea

We simulate light using a **CSS radial gradient**:

```css
background: radial-gradient(circle at X Y, transparent, black);
```

- `X Y` → cursor position  
- `transparent` → visible area (light)  
- `black` → dark overlay  

---

## 🏗️ Structure

### HTML

```html
<div class="spotlight"></div>
```

- A full-screen overlay element

---

## 🎨 Styling the Overlay

```css
.spotlight {
  position: fixed;
  width: 100%;
  height: 100%;
  pointer-events: none;
  background: rgba(0, 0, 0, 0.95);
}
```

### Key Points

- `position: fixed` → covers entire screen  
- `pointer-events: none` → allows clicks through it  
- Dark background → acts as "darkness"  

---

## 🎯 Tracking Mouse Position

```js
document.addEventListener("mousemove", (e) => {
  activateSpotlight(e.clientX, e.clientY);
});
```

### What happens?

- Captures cursor position  
- Updates spotlight target location  

---

## ⚙️ Activating the Spotlight

```js
function activateSpotlight(x, y) {
  mouseX = x;
  mouseY = y;
  spotlight.style.opacity = 1;
  isActive = true;
}
```

- Stores cursor position  
- Turns the spotlight ON  

---

## 🎞️ Smooth Animation (Important)

```js
posX += (mouseX - posX) * 0.1;
posY += (mouseY - posY) * 0.1;
```

### Why this matters

- Creates **smooth lagging motion**  
- Instead of jumping, the spotlight "eases" toward the cursor  

---

## 💡 Creating the Spotlight

```js
spotlight.style.background = `radial-gradient(
  circle ${size}px at ${posX}px ${posY}px,
  transparent 0%,
  rgba(0, 0, 0, 0.9) 100%
)`;
```

### Breakdown

- `circle ${size}px` → size of light  
- `${posX}px ${posY}px` → position  
- `transparent` → visible area  
- dark color → fades to black  

---

## 🔁 Animation Loop

```js
requestAnimationFrame(animate);
```

- Runs animation continuously  
- Syncs with browser refresh rate (smooth performance)  

---

## 🖱️ Extra Interactions

### Click to Resize

```js
document.addEventListener("click", () => {
  size = size === 120 ? 200 : 120;
});
```

- Toggles spotlight size  

---

### Mouse Leave (Full Dark)

```js
document.addEventListener("mouseleave", () => {
  isActive = false;
  spotlight.style.background = "rgba(0, 0, 0, 0.95)";
});
```

- Removes spotlight when cursor exits  

---

## 📱 Touch Support

```js
document.addEventListener("touchmove", (e) => {
  const touch = e.touches[0];
  activateSpotlight(touch.clientX, touch.clientY);
});
```

- Enables spotlight on mobile devices  

---

## 🚀 Summary

The spotlight effect works by combining:

1. A **full-screen dark overlay**  
2. A **radial gradient hole** (light)  
3. **Mouse tracking**  
4. **Smooth animation (lerp)**  
5. **Dynamic updates via JavaScript**  

---

## ✨ Key Takeaway

> You're not moving a light — you're dynamically changing a gradient to *fake* one.
