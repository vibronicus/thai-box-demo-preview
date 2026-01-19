# 🥊 Landing Page Spec: Natanel Thai Boxing
**Version:** 3.0 (Aligned with Design Guide)
**Status:** Ready for Development

## 1. Core Concept & Strategy
Based on "Combat Sports Landing Page Design Guide", this project aims to build a **High-Conversion Ecosystem**, not just a brochure.
*   **Visual Archetype:** Hybrid of "Premium Authority" (Evolve MMA) and "Authentic Energy" (Tiger Muay Thai).
*   **Primary Goal:** Generate WhatsApp leads.
*   **Key UX Strategy:** **Bifurcated Funnel** (Segmenting users immediately into "Beginners" vs "Fighters").

## 2. Design System
*   **Vibe:** Dark, Gritty, Premium, Energetic.
*   **Color Palette:**
    *   **Background:** Deep Charcoal / Carbon (`#121212` or `#0F0F0F`) - *Dark Mode is mandatory.*
    *   **Text:** White (Headings), Light Gray (Body).
    *   **Accents:** "Fire & Ice" – Neon Red (`#FF3B30`) & Icy Blue (`#5AC8FA`).
    *   **CTA:** High visibility Gold (`#FFD700`) or Neon Red.
*   **Typography:** Bold, Sans-Serif, Modern (Heebo or Rubik for Hebrew support).

## 3. Page Structure & Content

### A. Hero Section (The "Hook")
*   **Background:** **Silent Video Loop** (Auto-play, muted).
    *   *Content:* Slow-motion pad work, sweat, intensity, smiling students.
    *   *Overlay:* Heavy vignette to ensure text readability.
*   **Content (Hebrew):**
    *   **H1:** להפוך לגרסה הכי חזקה של עצמך.
    *   **H2:** איגרוף תאילנדי עם נתנאל | בניית ביטחון, כושר קרבי ומנטליות של לוחם.
*   **Conversion (Bifurcated Funnel):**
    *   Instead of one button, use two distinct paths:
    *   **Button 1 (Primary - Beginners):** "אני רוצה להתחיל" (I want to start) -> Scrolls to "About/Services".
    *   **Button 2 (Secondary - Fighters):** "אני לוחם מנוסה" (I am an experienced fighter) -> Scrolls to specific "Pro" details.

### B. Social Proof (The "Trust" Bar)
*   *Placement:* Immediately below Hero.
*   **Element:** **Live Google Reviews Widget** placeholder (or static mock for MVP).
*   **Content:** "5 Stars on Google" badge + logos of relevant affiliations (if any).

### C. About The Coach (Authority & Lineage)
*   **Layout:** Image/Video on one side (Approachable but strong), Text on the other.
*   **Key Signal:** Explicitly mention **Lineage** (Who trained Natanel?).
*   **Content (Hebrew):**
    *   **Headline:** המאמן שלך בזירה.
    *   **Body:**
        *   "נעים להכיר, נתנאל."
        *   "9 שנות ניסיון, מתוכן 6 שנים כמתחרה פעיל באליפויות בארץ ובתאילנד."
        *   "מדריך מוסמך (המכללה הישראלית לספורט)."
        *   "הגישה שלי: אני מאמין שאיגרוף הוא כלי חינוכי. אנחנו בונים כאן לא רק גוף חזק ויכולת הגנה עצמית, אלא גם משמעת, כבוד וביטחון שעוזרים בכל תחום בחיים."

### D. Services & Pricing (Clear & Segmented)
*   **Layout:** Two distinct Cards. High contrast borders (Neon glow on hover).
*   **Card 1: Personal Training (VIP)**
    *   **Title:** אימון אישי (1 על 1)
    *   **Price:** 175 ₪ / לאימון (50 דק')
    *   **Features:**
        *   ✔ יחס אישי צמוד ומקצועי.
        *   ✔ בניית תוכנית מותאמת אישית.
        *   ✔ מיקוד מלא בטכניקה.
        *   ✔ מיקום: בחוץ (הרצליה) או בבית הלקוח*.
*   **Card 2: Group Training (Community)**
    *   **Title:** אימון קבוצתי
    *   **Price:** 300 ₪ / לחודש
    *   **Features:**
        *   ✔ פעמיים בשבוע.
        *   ✔ אווירה קבוצתית מרימה.
        *   ✔ שיפור כושר גופני וטכניקה.
*   *Note:* *הגעה לבית הלקוח בתוספת 45 ₪ (באזור המרכז).

### E. Why Choose Us? (Benefits)
*   **Layout:** 3 Columns with minimalist icons (White/Neon style).
*   **Items:**
    1.  **Icon:** Shield -> **Title:** ביטחון עצמי לפני הכל -> **Text:** חיזוק תחושת המסוגלות.
    2.  **Icon:** Target -> **Title:** מקצועיות ללא פשרות -> **Text:** ללמוד מלוחם פעיל.
    3.  **Icon:** Lightning -> **Title:** אנרגיות גבוהות -> **Text:** אווירה טובה בגובה העיניים.

### F. FAQ (Objection Handling)
*   **Style:** Accordion (Clean UI).
*   **Q1:** האם האימון מתאים למי שלא עשה ספורט מעולם? -> **A:** בהחלט...
*   **Q2:** האם זה מסוכן או אלים לילדים? -> **A:** ממש לא...
*   **Q3:** מה צריך להביא לאימון הראשון? -> **A:** רק בגדי ספורט, מים ומגבת...

### G. Footer & Locations
*   **Visual:** Map integration or Stylized Location Cards (Park / Beach / Home).
*   **Content:** "אימוני פארק / חוף הים / בית הלקוח (הרצליה והסביבה)."
*   **Social:** Links to Instagram/TikTok.

## 4. Technical Requirements (Performance First)

### Mobile Experience (Critical)
*   **Sticky Bottom CTA:** A persistent bar on mobile screens with a "תיאום אימון חינם" (WhatsApp) button. *Must be visible after scrolling past the Hero.*
*   **Thumb-Friendly:** All touch targets min 44px height.

### Performance Metrics
*   **Core Web Vitals:** LCP < 2.5s.
*   **Images:** Must use WebP format + Lazy Loading.
*   **Video:** Heavily compressed background video (mute, loop) for Hero.

### Integration
*   **WhatsApp:** Direct "Click-to-Chat" link with pre-filled message: "היי נתנאל, אשמח לשמוע פרטים על אימון ניסיון חינם".