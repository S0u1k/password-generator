# Password Generator

A customizable Password Generator web application built with HTML, CSS, and vanilla JavaScript.

## Live Demo

- [Live Demo on GitHub Pages](https://s0u1k.github.io/password-generator/)

## Features

- **Customizable Password Length**: Adjust the slider from 3 to 20 characters with real-time length readout.
- **Selectable Character Types**: Include or exclude uppercase letters, lowercase letters, numbers, and symbols.
- **Guaranteed Character Inclusion & Shuffle**: Guarantees at least one character from each selected category and shuffles the output using Fisher-Yates shuffle.
- **Password Strength Indicator**: Color-coded indicator updates dynamically based on password length and selected character sets.
- **One-Click Copy to Clipboard**: Copies the generated password with visual tooltip confirmation.

## How to Use

1. Open the [Live Demo](https://s0u1k.github.io/password-generator/) or open `index.html` in your browser.
2. Adjust the **Password Length** slider to your desired length.
3. Select the character types to include (Uppercase, Lowercase, Numbers, Symbols).
4. Click **Generate Password** to create a randomized password and inspect the strength indicator.
5. Click the copy icon next to the password display to copy it to your clipboard.

## Project Structure

- `index.html` — Application markup, length slider, checkboxes, and strength indicator
- `style.css` — Violet-accented dark theme styling, custom slider/checkbox styles, and responsive layout
- `script.js` — Random character generation, Fisher-Yates shuffling, strength evaluation, and clipboard copy logic
- `assets/copy.svg` — Clipboard copy icon
