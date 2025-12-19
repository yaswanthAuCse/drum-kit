# 🥁 Drum Kit – JavaScript Key Events Project

A simple and interactive Drum Kit built using **HTML, CSS, and JavaScript**.  
This project demonstrates how **keyboard events (keydown)** can be used to trigger sounds and animations in the browser.

---

## 🚀 Live Demo
👉 https://<yaswanthAuCse>.github.io/drum-kit/

---

## 🎯 Features
- Play drum sounds using **keyboard keys**
- Smooth key press animations
- Instant sound replay using `currentTime = 0`
- Clean UI with CSS transitions
- Deployed using **GitHub Pages**

---

## ⌨️ Key Events Used
This project mainly focuses on **JavaScript Keyboard Events**.

### `keydown` Event
- Listens for key presses on the keyboard
- Each key is mapped using a **keyCode**

```js
window.addEventListener("keydown", playSound);

How it Works:
->When a key is pressed, keydown event fires
->The pressed key’s keyCode is captured
->Corresponding <audio> element is selected using data-key
->Sound is played and animation class is added

Technologies Used :
->HTML5
->CSS3 (Flexbox & Transitions)
->JavaScript (DOM Manipulation & Key Events)

ThankYou
Yaswanth Bammidi
