# AI Summarizer Chrome Extension

A Chrome extension that uses Google's Gemini API to summarize articles on web pages. Users can choose between **brief**, **detailed**, or **bullet-point** summaries. This project demonstrates Chrome extension development, front-end design, and integration with AI APIs.

---

## 🔗 Live Demo
Live Demo Video: https://drive.google.com/file/d/1zJ-SKpPDLb65e3lKR58q-xGsI3lk6w6X/view?usp=sharing

You can explore the extension's interface directly in your browser:

1. **Options Page** – Set your Gemini API key:  
[https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/options.html](https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/options.html)

2. **Popup Interface** – Summarize articles from the current tab:  
[https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/popup.html](https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/popup.html)

> Note: The live demo shows the UI, but full Chrome extension functionality (like accessing active tab content) requires loading the extension in Chrome.

---

## 🛠 Features

- Extracts article text from the current web page.
- Summarizes content using **Google Gemini API**.
- Three summary types:
  - **Brief**: 2-3 sentence summary.
  - **Detailed**: Full detailed summary.
  - **Bullet Points**: 5-7 bullet points.
- Copy summary to clipboard with a single click.
- Responsive and clean UI design.
- Loader animation while generating summaries.

---

## 💻 Installation (Chrome Extension)

1. Clone this repository:
   ```bash
   git clone https://github.com/aryanarvii/AI-Summarizer-Chrome-Extension.git

2. Open Chrome → Extensions → Developer Mode → Load unpacked.

3. Select the cloned project folder.

4. Set your Gemini API Key in the options page.

5. Click the extension icon to summarize articles on any web page.


# 📝 Technologies Used

HTML, CSS, JavaScript for front-end.

Chrome Extension APIs: storage, tabs, activeTab.

Google Gemini API for content summarization.

GitHub Pages for live UI demo.

# 🔗 Links

GitHub Repository: https://github.com/aryanarvii/AI-Summarizer-Chrome-Extension

Options Page: https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/options.html

Popup Page: https://aryanarvii.github.io/AI-Summarizer-Chrome-Extension/popup.html

# 📌 Notes

This project is primarily for demonstration purposes.

To fully test the extension features (accessing tabs, sending messages), you need to load it in Chrome as an unpacked extension.