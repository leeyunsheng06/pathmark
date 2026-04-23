# Pathmark 

**Pathmark** is a lightweight, high-performance Chrome extension designed to help you vault and organize URLs instantly. Whether you are conducting research, saving inspiration, or keeping track of your digital trail, Pathmark provides a clean and focused interface to manage your "paths" on the web.

## Features

* **Save Current Tab:** Instantly capture the URL of your active tab with a single click.
* **Manual Input:** Type or paste specific URLs to save them to your local collection.
* **Persistent Storage:** Your saved links are stored securely in your browser's local storage, so they persist even after closing Chrome.
* **Quick Access:** One-click navigation to any of your saved links in a new tab.
* **Minimalist UI:** A modern, distraction-free interface utilizing a sleek Indigo theme (`#6366F1`).

## Design & Palette

The extension is designed for high visibility and tactile feedback:
* **Main Theme:** Indigo (`#6366F1`)
* **Hover States:** Interactive scaling and smooth transitions to improve user experience.
* **Typography:** Clean sans-serif font stack for readability.

## Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/yourusername/pathmark.git](https://github.com/yourusername/pathmark.git)
    ```
2.  **Open Chrome Extensions:**
    Go to `chrome://extensions/` in your browser.
3.  **Enable Developer Mode:**
    Toggle the switch in the top right corner.
4.  **Load Unpacked:**
    Click "Load unpacked" and select the folder containing the project files.

## Usage

* **SAVE INPUT:** Type a URL into the field and click this button to add it to your list.
* **SAVE TAB:** Click this to automatically fetch and save the URL of the website you are currently viewing.
* **DELETE ALL:** Double-click this button to clear your entire link history.

## Project Structure

* `manifest.json`: Defines the extension's metadata and permissions.
* `index.html`: The structure of the popup interface.
* `style.css`: The styling and Indigo-themed visual identity.
* `main.js`: The core logic handling tab querying and local storage.

## Technical Details

Built with:
* **Vanilla JavaScript:** Using the `chrome.tabs` API for browser interaction.
* **CSS3:** Custom styles featuring `transform` transitions and `active` button states.
* **HTML5:** Structured for a responsive popup experience.