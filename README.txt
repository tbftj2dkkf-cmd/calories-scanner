Calories Scanner (offline edition)

What works with no internet: meals (manual logging with a built-in Malaysian food list), workouts, steps, water, weight and waist, body fat, targets, history and backup.
What does not: AI photo and text analysis (it needs Claude).

HOW TO USE ON IPHONE AND ANDROID
1. Put this whole folder on a free web host, once. Easiest: drag the folder onto https://app.netlify.com/drop (no account needed to try), or use GitHub Pages or Cloudflare Pages.
2. On the phone, open the https link. Let the page finish loading once while online.
3. iPhone (Safari): Share, then Add to Home Screen.
   Android (Chrome): menu, then Install app or Add to Home screen.
4. Open it from the new icon. After that it works offline.

NOTES
- Each phone keeps its own data, stored on that phone only. Use History, then Copy backup now and then.
- Clearing browser data or removing the icon deletes the data.
- To release an update, change the file, bump CACHE in sw.js (v1 to v2), and upload again.

OPTIONAL AI SCANNING (needs internet)
In the Me tab, open "AI scanning", choose Google Gemini or Anthropic Claude, paste your own API key, and tap Save and test. The key is stored only on that phone and the photo is sent to the provider you chose. Free keys from Google AI Studio have small daily limits; Claude API use is billed per scan. If the test fails, check the model name (providers rename models) and type a current one in the Model box.
