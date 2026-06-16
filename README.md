# KaliDiv Prospector — Nigeria 🇳🇬

A premium, high-performance, single-page application (SPA) designed for finding, qualifying, and pitching local businesses in Nigeria. Built with a responsive, modern dark-themed interface using green accents and clean micro-interactions.

## 🚀 Live Demo
Deployable directly on GitHub Pages! Once pushed, access the application at:
**[https://kalidiv.github.io/Kalidiv_Prospect/](https://kalidiv.github.io/Kalidiv_Prospect/)**

---

## ✨ Features

1. **🔍 AI Prospect Search**
   - Direct integration with **Anthropic Claude 3.5 Sonnet** (via client-side API calls).
   - Search by business type and location (states/major cities in Nigeria).
   - Interactive search filters (e.g., has website, has social media, minimum rating).
   - Generates qualified business prospects with contact info, social links, website status, and customized lead score.

2. **📋 CRM Pipeline Tracker**
   - Manage prospects through visual columns: **New**, **Contacted**, **Negotiating**, and **Closed**.
   - Drag/move prospects between columns.
   - Click to view details, delete, or generate customized pitch templates.
   - Dynamic system notifications (toasts) for status changes.

3. **💰 Pricing Calculator**
   - Built-in pricing estimator tailored for Nigerian web design & branding projects.
   - Calculates base cost, optional add-ons (Logo design, Domain registration, Copywriting, SEO setup).
   - Margin-based pricing (enter your cost and target margin, e.g., 40%, to automatically calculate client price & profit).

4. **📖 Sales Playbook & Guide**
   - Comprehensive strategies for closing Nigerian businesses.
   - Overcoming objections (pricing, trust, value).
   - Best practices for cold calling and WhatsApp outreach.

5. **✉️ Outreach Template Generator**
   - Quick-copy customizable templates for **Cold Email**, **WhatsApp Message**, and **Phone Scripts**.

---

## 🛠️ Setup & Usage

Since this is a fully self-contained HTML/CSS/JS application, there are no dependencies or build steps required.

1. **Locally**:
   - Simply open `index.html` in any modern web browser.
2. **Anthropic API Key**:
   - Go to the **AI Search** tab.
   - Enter your Anthropic API Key (`sk-ant-...`) in the API Key input.
   - The key is securely saved locally in your browser's `localStorage` and is never sent to any server other than Anthropic's official API.
3. **CORS Configuration**:
   - When running from `file:///` URLs directly, some browsers restrict fetch requests to external APIs due to CORS. 
   - **Recommended**: Run a simple local server (e.g., `npx serve` or Python's `python -m http.server`) or deploy to GitHub Pages to ensure smooth API communication.

---

## 🎨 Technology Stack
- **Structure**: HTML5 (Semantic elements)
- **Styling**: Vanilla CSS3 (Custom properties, Flexbox/Grid, Glassmorphism, Responsive design)
- **Logic**: Vanilla Javascript (ES6+, asynchronous API requests, LocalStorage persistence)
- **Icons**: FontAwesome 6 (loaded via CDN)

---

## 📄 License
This project is private and proprietary to KaliDiv.
