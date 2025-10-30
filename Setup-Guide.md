# 🧪 [Setup Guide](https://github.com/lukeponga-dev/mobilerotaryai.wiki.git)

1. Install dependencies
   `bash
   npm install
   `

2. Add Gemini API key
   `bash
   echo "GEMINIAPIKEY=yourkeyhere" > .env.local
   `

3. Run the app locally
   `bash
   npm run dev
   `

4. Optional: Configure AdMob
   - Add your AdMob App ID and banner unit ID to .env.local
   - Ensure partner bidding is enabled in your AdMob dashboard

---

# 🖼️ Features & Screenshots

🔍 Core Features
- Diagnose RX-7 and RX-8 fault codes using Gemini AI
- Track session history and engine status
- Display intelligent suggestions for repairs and maintenance
- Support dark mode and mobile-first UI
- Integrate AdMob banners for monetization

📸 Screenshots (suggested layout)
- Home Screen: Fault code input and engine status
- Diagnosis View: AI-generated suggestions
- Session History: Timeline of previous scans
- Dark Mode UI: Mobile-first layout preview

Let me know if you'd like help generating mockups or styling screenshots for presentation.

---

# 🛠️ Troubleshooting

| Issue                              | Solution                                                   |
|-----------------------------------|------------------------------------------------------------|
| Gemini API not responding         | Check .env.local for correct GEMINIAPIKEY format     |
| AdMob banners not showing         | Confirm App ID and Unit ID match your AdMob dashboard      |
| UI not rendering properly         | Clear cache and restart dev server (npm run dev)         |
| Fault code returns empty result   | Validate input format and retry with known RX-series codes |

---

## 💰 AdMob Integration

- Setup:
  - Add your AdMob App ID and Banner Unit ID to .env.local
  - Example:
    `env
    ADMOBAPPID=ca-app-pub-xxxxxxxx~yyyyyyyy
    ADMOBBANNERID=ca-app-pub-xxxxxxxx/zzzzzzzz
    `

- Features:
  - Partner bidding enabled
  - Banner placement in footer or session history view
  - Responsive layout with fallback handling

- Tips:
  - Test with Google-provided test IDs during development
  - Monitor impressions and click-through rates via AdMob dashboard

---

# 🚀 Deployment Notes

- Platform: Render (mobile-first optimized)
- Build Command: vite build
- Start Command: vite preview or npm run dev for local
- Environment Variables:
  - GEMINIAPIKEY
  - ADMOBAPPID
  - ADMOBBANNERID

- Best Practices:
  - Use .env.local for secrets (never commit to Git)
  - Enable logging for API responses and diagnostics
  - Monitor performance via Render dashboard 