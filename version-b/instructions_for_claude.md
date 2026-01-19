# Instructions for Claude: Natanel Thai Boxing Landing Page

**Role:** Junior Frontend Developer
**Supervisor:** Lead Frontend Architect
**Status:** Ready for Implementation

## 1. Project Overview
We are building a high-conversion, single-page website for a professional Muay Thai coach (Natanel).
**Primary Goal:** Generate WhatsApp leads via a "Bifurcated Funnel" (splitting Beginners vs. Fighters).

**Visual Style:** "Hybrid Authority" — combining the premium polish of Evolve MMA with the raw energy of Tiger Muay Thai.
*   **Vibe:** Dark, Gritty, Premium, Energetic.
*   **Language:** Hebrew (RTL).

## 2. Tech Stack & Setup
*   **Core:** HTML5 (Semantic).
*   **Styling:** TailwindCSS (via CDN for rapid prototyping).
*   **Icons:** FontAwesome (CDN) or Heroicons (SVG).
*   **Fonts:** Google Fonts (`Heebo` or `Rubik` for Hebrew support).
*   **Logic:** Vanilla JS (minimal, only for mobile menu/accordion/sticky header).

## 3. Design System (Tailwind Configuration)
You must configure the Tailwind theme to match the **Spec** exactly. Use the following extension in your script tag:

```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        background: '#0F0F0F', // Deep Charcoal/Carbon
        surface: '#1E1E1E',    // Slightly lighter for cards
        primary: '#FF3B30',    // Neon Red (Accents, Borders)
        secondary: '#5AC8FA',  // Icy Blue (Secondary Accents)
        gold: '#FFD700',       // Gold (Primary CTA Buttons only)
        text: {
          main: '#FFFFFF',
          muted: '#D1D5DB',
        }
      },
      fontFamily: {
        sans: ['Heebo', 'sans-serif'],
      },
      boxShadow: {
        'neon-red': '0 0 10px rgba(255, 59, 48, 0.5)',
        'neon-blue': '0 0 10px rgba(90, 200, 250, 0.5)',
      }
    }
  }
}
```

**Global Styles:**
*   Body background: `bg-background`
*   Text color: `text-text-main`
*   **RTL Support:** Ensure `<html dir="rtl" lang="he">`.

## 4. Section-by-Section Implementation Guide

### A. Sticky Mobile CTA (Critical Feature)
*   **Spec:** A persistent bar fixed to the bottom of the screen on mobile devices.
*   **Content:** Button "תיאום אימון חינם" (WhatsApp Link).
*   **Implementation:** `fixed bottom-0 w-full z-50 bg-surface border-t border-primary p-4 md:hidden`.

### B. Hero Section (The Hook)
*   **Background:** Full screen (`h-screen`). Use a placeholder video or dark image with a heavy black overlay (`bg-black/60`) to ensure text readability.
*   **Typography:** Huge H1. Bold H2.
*   **Bifurcated CTAs:**
    *   Button 1 (Beginner): `bg-gold text-black` -> Anchors to `#about`.
    *   Button 2 (Fighter): `border-2 border-white text-white hover:bg-white hover:text-black` -> Anchors to `#services`.
*   **Vibe:** Cinematic, aggressive but premium.

### C. Social Proof
*   **Layout:** Narrow strip immediately below Hero.
*   **Content:** "5 Stars on Google" badge (Use star icons) + text "המאמן המוביל בהרצליה".
*   **Style:** Minimalist, trustworthy.

### D. About The Coach (Authority)
*   **Layout:** 2-Column Grid (Image Left / Text Right on Desktop).
*   **Visual:** "Lineage" focus.
*   **Image:** Placeholder for Coach Natanel (Use a high-contrast black/white style placeholder).
*   **Text:** Focus on experience (9 years, 6 years competing).

### E. Services & Pricing (The Product)
*   **Layout:** 2 Card Grid.
*   **Design:** "Cyberpunk Bento Grid" style. Dark cards (`bg-surface`) with subtle borders.
*   **Interactivity:** Hover state MUST trigger a `shadow-neon-red` glow and border color change to `primary`.
    *   **Card 1 (VIP):** 175 ₪ - Highlight "Personal Attention".
    *   **Card 2 (Group):** 300 ₪ - Highlight "Atmosphere".

### F. Why Choose Us (Benefits)
*   **Layout:** 3 Columns.
*   **Icons:** Use large, thin-line icons (Shield, Target, Lightning).
*   **Colors:** Tint icons with `text-primary` (Red) or `text-secondary` (Blue).

### G. FAQ (Objections)
*   **Component:** Accordion.
*   **Style:** Clean borders between items.
*   **Behavior:** Clicking a question expands the answer smoothly.

### H. Footer
*   **Content:** Links to Socials, Locations (Text), Copyright.
*   **Style:** Simple, centered.

## 5. Execution Steps
1.  Create `index.html`.
2.  Setup HTML structure with `dir="rtl"`.
3.  Import Tailwind via CDN.
4.  Import Google Fonts (Heebo).
5.  Implement sections A through H sequentially.
6.  **Verify:** Check mobile responsiveness. The Sticky CTA must not overlap footer content excessively (add padding-bottom to body if needed).

**Constraint:** Do not invent new content. Use the Hebrew copy provided in `spec.md` strictly.