# AutoCompleteJS 🔍

A fast, real-time autocomplete search application powered by a **Trie (Prefix Tree)** data structure implemented in JavaScript. Built to deliver instant prefix-based word suggestions as the user types.

🔗 **Live Demo:** [View Live Application](https://github.io)

## Key Features
* **Trie Data Structure:** Efficiently stores dictionary words and retrieves matching prefix suggestions in $O(L)$ time complexity (where $L$ is the length of the search prefix).
* **Real-Time Search Suggestions:** Dynamically filters and displays matching results on every keystroke via responsive DOM updates.
* **Clean, Lightweight UI:** Minimalist search interface built with vanilla HTML, CSS, and JavaScript with zero external dependencies.

## Tech Stack
* **Languages:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Data Structure:** Trie (Prefix Tree)
* **Deployment:** GitHub Pages

## Project Structure
* `index.html` — Search bar layout and suggestion dropdown container
* `style.css` — Styling for the search input, dropdown list, and hover states
* `script.js` — Trie node implementation, insertion/prefix-search algorithms, and event listeners
