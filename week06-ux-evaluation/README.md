# Week 6 — UX Evaluation Brief
## Hill Country Trail Guide

**Primary User:** Maya Torres — a beginner hiker in San Antonio who usually researches on her phone.  
**Primary Task:** Choose a beginner-appropriate Saturday hike that can be completed in about three hours or less.

---

## Project Overview
Hill Country Trail Guide helps South Texas visitors choose hikes that fit their time, experience, and comfort level. This evaluation examines the supplied existing interface through Maya's needs. The goal is to identify problems, not redesign the site.

## 1. Task Walkthrough
Starting at the home page, Maya would look for an easy trail and try the category filters to narrow the choices. She would then scan the three featured trail cards for difficulty, distance, elevation, and estimated hiking time. The cards show difficulty labels and mileage, but not completion time, and the filters do not actually narrow the list. She would need to follow each “More info” link and read separate paragraphs farther down the page, yet still could not confirm a hike fits her three-hour limit. On a phone-sized screen, the cards stack vertically, making comparison require more scrolling. This walkthrough is based on inspection of the supplied interface; browser interactions should be checked before submission.

---

## 2. Five UX Findings

### Finding 1 — Filters appear usable but do not work
**Observation:** The trail category options look like selectable filters, but they do not change the results.  
**Evidence:** Under “Find a trail,” Easy, Moderate, Hard, Under 5 miles, and Dog friendly are displayed as `span` elements with the `fake-control` class. The page says “Choose a category above to narrow the list,” but there is no filtering behavior.  
**User Impact:** Maya may try “Easy” or “Under 5 miles” and think she has narrowed the options when nothing has changed. This wastes time and makes the results less trustworthy.  
**Principle:** Match between interface expectations and actual behavior; visibility of system status.  
**Priority:** High  
**Recommendation:** Make filtering behavior match the labels and give clear feedback about which results meet the selected criteria.

### Finding 2 — Estimated hiking time is missing
**Observation:** Trail cards show mileage and elevation, but no estimated completion time.  
**Evidence:** Juniper Creek Loop shows “4.8 mi · 620 ft,” Painted Bluff shows “3.2 mi · 840 ft,” and Live Oak Ridge shows “6.1 mi · 410 ft.” None of the cards or detail sections provide a time estimate.  
**User Impact:** Maya's main limit is three hours. Without estimated duration, she cannot confidently decide whether any trail fits her Saturday plans.  
**Principle:** Information visibility and support for decision-making.  
**Priority:** High  
**Recommendation:** Include clear estimated hiking durations in the information people use to compare trails.

### Finding 3 — Difficulty labels are not explained
**Observation:** The words “Easy” and “Moderate” do not explain what a beginner should expect.  
**Evidence:** Juniper Creek Loop is labeled “Easy,” yet its description mentions rocky crossings; Painted Bluff is labeled “Moderate” and mentions loose rock and exposed sections. The site does not define the difficulty categories or explain elevation gain in plain language.  
**User Impact:** Maya has limited trail experience and may misunderstand how challenging a route will feel, even if it has an “Easy” label.  
**Principle:** Match between the system and the real world; plain-language communication.  
**Priority:** High  
**Recommendation:** Explain difficulty with beginner-friendly descriptions of terrain, climbing, and conditions rather than relying on labels alone.

### Finding 4 — Important planning details are scattered or vague
**Observation:** Trail cards leave out information needed to choose confidently, while detail paragraphs contain incomplete practical guidance.  
**Evidence:** “More info” jumps to separate text sections below the cards. Juniper's section says dogs “may be allowed” and fees and gate hours “are subject to change.” The other trail details also omit specific parking, access, and dog information.  
**User Impact:** Maya must scroll and read multiple sections to compare options, and still cannot confirm important details before leaving home. This is especially inconvenient on her phone.  
**Principle:** Recognition rather than recall; information hierarchy and reduced cognitive load.  
**Priority:** Medium  
**Recommendation:** Make essential planning information easier to find and compare, and clearly distinguish confirmed details from information that needs checking.

### Finding 5 — Filter controls create an accessibility barrier
**Observation:** The category chips are styled as controls but are not interactive or keyboard-focusable.  
**Evidence:** The filter options are plain `span` elements rather than buttons or form controls. The CSS gives them a pill appearance but no keyboard interaction or visible focus state. On smaller screens, the filters wrap into multiple rows and trail cards stack vertically.  
**User Impact:** Keyboard users cannot select the apparent filters, and Maya may have difficulty identifying what is actually interactive. The small filter text and compact spacing also deserve a touch-target review on a phone.  
**Principle:** Keyboard accessibility, visible focus, appropriate control semantics, and usable touch targets.  
**Priority:** High  
**Recommendation:** Ensure controls use appropriate interactive elements, can be reached and operated with a keyboard, show visible focus, and provide comfortable mobile targets. Review text contrast and heading structure as part of accessibility testing.

---

## 3. Top Three Priorities

1. **Finding 2 — Missing estimated hiking time (High).** This directly blocks Maya's main requirement: choosing a hike she can finish within three hours. Without duration information, she cannot confidently choose any of the featured trails.
2. **Finding 3 — Unclear difficulty descriptions (High).** Maya is a beginner, so a short difficulty label does not tell her whether the terrain and climbing fit her comfort level. Clear explanations are important to making a safe, informed choice.
3. **Finding 1 — Nonworking filters (High).** The interface promises that Maya can narrow trails by difficulty and distance, but the controls do not respond. Fixing this mismatch would reduce unnecessary searching and help her compare appropriate options.

Finding 5 should be considered alongside Finding 1 when addressing filter behavior, since a working filter must also be keyboard-accessible.

---

## Week 7 Handoff — What Happens Next
In Week 7, these three priorities will become design requirements for helping Maya compare trail time, understand difficulty, and narrow her options. Wireframes and a prototype can explore how to communicate this information clearly on both phone and desktop screens before development begins.
