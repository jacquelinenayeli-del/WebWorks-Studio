# Week 11: Southtown Community Arts Design Handoff

## Project Overview

**Client:** Southtown Community Arts  
**Role:** Junior Web Designer  
**Week:** 11 — Design Sprint

For this project, I created three website designs in Figma using the provided client brief. I focused on creating a welcoming website that helps visitors learn about the organization, compare programs, and find ways to participate.

---

# Brief-to-Design Decisions

## Decision 1 — Homepage Primary Action

**Client Need:**  
New visitors need to understand what Southtown offers and how they can participate.

**Design Response:**  
I placed the Explore Programs button underneath the hero introduction and used the teal brand color to make it stand out.

**Where It Appears:**  
Desktop and mobile homepage hero sections.

## Decision 2 — Program Comparison

**Client Need:**  
Visitors need to easily understand the differences between the three programs.

**Design Response:**  
I used three cards with consistent image sizes, headings, descriptions, and buttons. I also created a two-column layout on the Programs page to show more detailed information about each program.

**Where It Appears:**  
Desktop homepage and Programs page.

## Decision 3 — Mobile Use

**Client Need:**  
Visitors need to easily access the website on smaller screens.

**Design Response:**  
I used a single-column layout and replaced the desktop navigation with a hamburger menu. I placed the hero text and button above the image to create a clear reading order.

**Where It Appears:**  
Mobile homepage.

---

# Visual System

## Color Palette

- Southtown Deep (#17313F): Header, footer, headings, and body text.
- Southtown Teal (#2B7A70): Buttons and brand accents.
- Southtown Warm (#C7855A): Decorative accents and active navigation.
- Southtown Soft (#EEF5F3): Hero background, program cards, and callouts.
- Southtown Paper (#FFFFFF): Main background and button text.

## Typography

**Heading Font:** Inter Bold

**Body Font:** Inter Regular

I chose Inter because it has a clean appearance and is easy to read. I used larger headings and smaller body text to help separate the information.

## Spacing

I used 80px side margins on desktop and 24px side margins on mobile. I kept the spacing between the program cards consistent.

## Primary Button Style

- Background: #2B7A70
- Text: #FFFFFF
- Font: Inter Semi Bold
- Font size: 16px
- Corner radius: 8px

---

# Accessibility & Responsive Design

## Contrast Check

**Foreground:** #FFFFFF

**Background:** #2B7A70

**Contrast Ratio:** Approximately 5.1:1

**Result:** Passes WCAG AA for normal text.

I used this color combination for the buttons to make sure the text is readable.

## Mobile Layout

I changed the desktop layout into a single-column layout for mobile. The program cards and closing callout will stack vertically, and the buttons will have more width for easier use on smaller screens.

---

# Content Architecture

## Pages

- **Home:** Introduces the organization and provides an overview of its programs.
- **Programs:** Provides detailed information about each program.
- **About:** Explains the organization's mission and values.

## Post

**News Post:** Fall Workshop Registration Opens September 3

This content will belong as a Post because it is an announcement that may change over time. Staff will be able to publish additional announcements without changing the main Pages.

---

# Reusable Pattern

**Pattern Name:**  
Southtown - Program Callout

**Used For:**  
The closing callout on the Programs and About pages.

**Why a Pattern Is Appropriate:**  
Using a reusable layout will help keep both pages consistent while allowing each page to have different text and button destinations.

The Programs callout will lead to News, and the About callout will lead to Programs.

---

# Site-Wide Structure

**Global Elements:**  
Header, navigation, footer, colors, typography, and button styles.

**Navigation Order:**  
Home, Programs, News, About.

**Why These Belong at the Site Level:**  
Keeping these elements consistent across the website will make it easier for visitors to navigate and for staff to maintain the website.

---

# Editable Content

Staff should be able to update:

- Program descriptions
- Program photographs
- Program availability
- News and announcements
- Callout text and links

I want staff to be able to make routine content updates without having to change the overall website layout.

---

# Image Credits

| Image Placement     | Source                    |
| ------------------- | ------------------------- |
| Homepage Hero       | Instructor-provided image |
| Community Workshops | Instructor-provided image |
| Youth Art Studio    | Instructor-provided image |
| Open Studio Nights  | Instructor-provided image |

I used the provided images and kept their sizing and placement consistent. I adjusted the image crops to fit the different layouts.

The original images will be retained for the Module 12 WordPress build.

---

# Design Evidence

## Home — Desktop

![Desktop homepage design](design/home-desktop.png)

## Home — Mobile

![Mobile homepage design with stacking annotation](design/home-mobile.png)

## Programs — Desktop

![Desktop Programs design with reusable layout annotation](design/programs-desktop.png)

# Developer Handoff

## CMS Choice

WordPress will be an appropriate solution because Southtown staff will need to update program information and publish announcements. It will allow them to manage content without needing to know how to code.

## Reusable Structure

I plan to reuse the header, navigation, footer, and callout layout to keep the website consistent across different pages.

## Client Protection

Keeping the global design separate from editable content will help staff make updates without accidentally changing the overall website design.

## Module 12 Implementation

I will use my completed Figma designs as a reference when building the website in WordPress. I will carry over the visual system, layouts, and responsive design decisions.

---

# Final Handoff Check

- [ ] Desktop Home design is complete.
- [ ] Mobile Home design is complete.
- [ ] Desktop Programs design is complete.
- [ ] Three brief-to-design decisions are documented.
- [ ] Visual system is documented.
- [ ] Contrast check is documented.
- [ ] CMS and reusable pattern plans are documented.
- [ ] Image credits are included.
- [ ] All three design exports display correctly.
- [ ] Original photographs are retained for Module 12.
- [ ] I committed and pushed the Module 11 design handoff.
