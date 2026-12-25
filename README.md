# 🎂 Interactive Birthday Envelope Card (Maryam's Birthday)

A sleek, romantic, and interactive digital birthday card built using pure **HTML**, **CSS**, and **JavaScript**. It features a 3D animated envelope with a wax seal that opens smoothly to reveal a personalized birthday letter accompanied by falling emoji confetti.

---

## ✨ Features

- **3D Envelope Animation:** Smooth CSS perspective and `rotateX` transitions for opening the envelope flap and sliding the letter out.
- **Custom Styling & Typography:** Styled with a rich burgundy/crimson radial gradient background, gold accents, and paired with **Playfair Display** and **Poppins** Google Fonts.
- **Emoji Confetti Celebration:** Dynamic JavaScript particle generator that drops celebratory emojis (`❤️`, `✨`, `🎉`, `🎂`, `🌸`, `🎁`) across the screen when the card is opened.
- **Responsive Design:** Adapts cleanly to mobile screens and desktop viewports, including a scrollable letter container for longer messages.
- **Zero Dependencies:** Built entirely with vanilla web technologies—no frameworks or external libraries required (aside from Google Fonts).

---

## 🚀 How to Run

1. Save the HTML code as `index.html`.
2. Double-click the `index.html` file to open it directly in any modern web browser (Chrome, Edge, Safari, Firefox).
3. Click the **"Open Your Birthday Surprise 💌"** button to trigger the animation.

---

## 🎨 Customization Guide

Want to reuse this template for someone else? You can easily customize the text inside `index.html`:

- **Page Title:** Update `<title>Happy Birthday Maryam 🎂</title>` in the `<head>` section.
- **Recipient Name:** Change `Maryam Sayed!` inside the `<h2>` tag within `.paper-content`.
- **Letter Message:** Edit the `<p>` tags inside `.paper-content` to write your own personalized wishes.
- **Sender Signature:** Update `Eng. Youssif Ahmed Ali Zayed` inside `<p class="signature">`.
- **Confetti Icons:** Modify the `symbols` array inside the `createConfetti()` JavaScript function to change the falling emojis.

---

## 📁 Project Structure

```text
├── index.html   # Complete structure, CSS animations, and JS logic
└── README.md    # Project documentation
```
