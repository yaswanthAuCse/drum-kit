# 🥁 Drum Kit – JavaScript Key Events Project

A simple and interactive Drum Kit built using HTML, CSS, and JavaScript.  
This project focuses on understanding and implementing JavaScript keyboard events (keydown) to play sounds and apply animations.

## Features
- Play drum sounds using keyboard keys
- Smooth key press animations
- Instant sound replay using audio.currentTime = 0
- Clean UI using Flexbox
- Deployed using GitHub Pages

## JavaScript Key Events
This project demonstrates the use of keyboard events in JavaScript.

The keydown event is used to detect which key is pressed on the keyboard.

window.addEventListener("keydown", playSound);

## How It Works
1. User presses a key on the keyboard
2. The keydown event captures the key’s keyCode
3. The matching audio element is selected using data-key
4. The sound is played and animation is applied
5. Animation is removed after the transition ends

function playSound(e) {
  const audio = document.querySelector(`audio[data-key="${e.keyCode}"]`);
  const key = document.querySelector(`.key[data-key="${e.keyCode}"]`);

  if (!audio) return;

  audio.currentTime = 0;
  audio.play();
  key.classList.add("playing");
}

## Key Mappings
A – Clap  
S – Hi-hat  
D – Kick  
F – Open-hat  
G – Boom  
H – Ride  
J – Snare  
K – Tom  
L – Tink  

## Technologies Used
HTML5  
CSS3 (Flexbox, Transitions)  
JavaScript (DOM Manipulation, Key Events)

## Learning Outcomes
- Understanding keyboard events in JavaScript
- Using data attributes to connect HTML and JavaScript
- Handling audio playback
- Adding and removing CSS classes dynamically
- Improving DOM manipulation skills

## Project Status
Completed

## Author
Yaswanth Bammidi
