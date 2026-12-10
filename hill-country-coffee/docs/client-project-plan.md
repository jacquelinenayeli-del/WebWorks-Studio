# Hill Country Coffee — Client Project Plan

**WebWorks Studio**  
**Week 13: Kick Off the Client Project — Discovery & Planning**

**Student:** Jacqueline Perez  
**Date:** 12/10/2026

> Complete this document using evidence from the supplied client brief, personas, approved content, and course requirements. Do not invent missing client facts.

> **Week 13 boundary:** This is a discovery and planning document. You are deciding what the site needs to accomplish, how its content should be organized, and how production should proceed. **Do not create wireframes, visual comps, or production pages in this document.**

---

# 1. Client & Project Summary

Hill Country Coffee is an independent regional coffee company based in Central Texas that focuses on quality coffee, hospitality, community, and creating welcoming café experiences. The company needs a modern, responsive website because its current web presence is inconsistent and makes important customer information difficult to find, especially on mobile devices.

The website will serve local regular customers, visitors exploring the Texas Hill Country, and customers who prefer to review menu options before planning a visit.

## The main challenge for WebWorks Studio is to organize the client's information into a clear, accessible, and easy-to-navigate website. The project will prioritize location information, menu offerings, and brand awareness while maintaining a warm and welcoming experience that reflects the company's connection to Central Texas.

# 2. Prioritized Business Goals

Identify the three most important business goals.

## Goal 1 — Highest Priority

**Goal:**  
Make café locations, opening hours, and visit information easy to find across devices.

**Why it matters:**  
Customers need practical information to plan their visits without searching through multiple pages or calling the café.

**Evidence from the brief:** The client emphasizes mobile usability and identifies location and hours information as a primary concern.

## Goal 2

**Goal:** Make coffee, beverage, and food offerings easy for customers to explore.

**Why it matters:** Customers should be able to review available menu categories before deciding to visit.

**Evidence:** The client identifies an easy-to-scan menu as a priority and has supplied approved beverage and food categories.

## Goal 3

**Goal:** Communicate Hill Country Coffee's brand identity and connection to Central Texas.

**Why it matters:** New and returning customers should understand what makes the business distinctive without unnecessary promotional content interfering with important information.

**Evidence:** The client wants a warm, welcoming, contemporary website that reflects quality, hospitality, community, and local connection.

---

# 3. Target Users & User Needs

## Maya — Mobile Regular

**Context:**  
A local customer who regularly visits the café and primarily accesses the website from her phone while she is out.

**Primary goal:** Quickly find practical information before visiting.

**Important information/tasks:** Opening hours, café locations, and familiar menu offerings.

**Likely friction:** Hidden hours, unclear navigation, excessive promotional content, and menus that are difficult to scan on mobile devices.

**Design/accessibility implication:** Provide readable text, clear navigation, touch-friendly controls, and a content hierarchy that supports quick scanning.

## Daniel — Hill Country Visitor

**Context:** A first-time visitor exploring Central Texas who uses both mobile and desktop devices to plan a trip.

**Primary goal:** Understand the business and determine whether it fits his travel plans.

**Important information/tasks:** Location information, general menu offerings, company description, and café atmosphere.

**Likely friction:** Unclear navigation labels, incomplete location information, and important content displayed only through images.

**Design/accessibility implication:** Use descriptive navigation, concise introductory content, meaningful image alternatives, and accessible HTML text.

## Renee — Deliberate Planner

**Context:** A customer who enjoys meeting friends at local cafés and prefers to review information before choosing a location. She uses both desktop and mobile devices and may enlarge text.

**Primary goal:** Make an informed decision before planning a café visit.

**Important information/tasks:** Food and beverage categories, business values, visit information, and information that can be shared with friends

**Likely friction:** Small text, low contrast, unclear links, image-based menus, and layouts that break when text is enlarged.

**Design/accessibility implication:** Use readable contrast, logical headings, descriptive links, responsive layouts, and text-based menu content that remains accessible when enlarged.

---

# 4. User-Need Statements

Use:

> [User] needs a way to [need] so that [desired outcome].

## Maya

Maya needs a way to quickly access café locations, opening hours, and menu information so that she can plan a visit while she is already out.

## Daniel

Daniel needs a way to understand Hill Country Coffee's offerings, atmosphere, and location information so that he can decide whether the café fits his travel plans.

## Renee

Renee needs a way to review clearly organized menu and café information so that she can confidently plan a visit with friends without needing to call for basic information.

---

# 5. Priority User Tasks

Rank the most important things visitors need to accomplish.

| Priority | User Task                                                | Primary Persona(s)  | Why It Matters                                                      |
| -------- | -------------------------------------------------------- | ------------------- | ------------------------------------------------------------------- |
| 1        | Find café location information                           | Maya, Daniel, Renee | Helps customers determine where to visit.                           |
| 2        | Check opening hours                                      | Maya, Daniel, Renee | Helps customers plan when to visit.                                 |
| 3        | Explore beverage and food offerings                      | Maya, Daniel, Renee | Helps customers review menu options before visiting.                |
| 4        | Understand the company and café experience               | Daniel, Renee       | Helps customers decide whether the business fits their preferences. |
| 5        | Navigate and access important information across devices | Maya, Daniel, Renee | Supports a convenient and accessible browsing experience.           |

---

# 6. Content Inventory & Organization

Identify the content the client has supplied, what is still missing, and how related information should be grouped.

At this stage, focus on **content and purpose**, not page layout.

| Content / Proposed Section   | Primary Purpose                                                    | Primary User Task                                            | Supplied Content / Assets                                      | Missing / Needed                                         | MVP or Future |
| ---------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------------- | -------------------------------------------------------- | ------------- |
| Home / introductory content  | Introduce the business and guide visitors to important information | Understand the business and access the menu or locations     | Company description, brand statement, approved calls to action | Approved logo and photography, if supplied               | MVP           |
| Menu — Espresso & Coffee     | Present coffee offerings                                           | Review coffee and espresso options                           | Approved coffee and espresso list                              | Prices and detailed descriptions                         | MVP           |
| Menu — Tea & Other Drinks    | Present alternative beverage options                               | Explore available beverage categories                        | Approved tea and beverage list                                 | Prices and detailed descriptions                         | MVP           |
| Menu — Café Food             | Present food offerings                                             | Review breakfast, lunch, and bakery options                  | Approved café food categories                                  | Prices, detailed descriptions, and dietary information   | MVP           |
| Locations                    | Provide practical visit information                                | Find café locations and opening hours                        | Client requirements and approved visit-related calls to action | Instructor-approved location details and hours           | MVP           |
| About                        | Communicate the company's identity and values                      | Learn about the business and its connection to Central Texas | Company description, brand statement, and company values       | Approved supporting photography, if supplied             | MVP           |
| Shared navigation and footer | Provide consistent access to important pages                       | Navigate between pages                                       | Approved action language and proposed page organization        | Confirmed social links, if included                      | MVP           |
| Additional menu details      | Provide more detailed product information                          | Review prices, ingredients, and dietary information          | General menu categories                                        | Confirmed prices, descriptions, and allergen information | Future        |

## Content Grouping Notes

I organized the website content into four primary pages: Home, Menu, Locations, and About. The homepage introduces Hill Country Coffee and directs visitors toward important information. All food and beverage offerings will be grouped on one Menu page and separated into three categories to make scanning easier. Location and opening-hour information will be grouped together to support visit planning. The About page will contain the company story, values, and connection to Central Texas. This organization keeps navigation simple and supports the needs of all three personas.

Add rows if necessary.

# 7. Functional Requirements

Write testable statements beginning with **The site must...**

1. The site must provide four accessible primary pages: Home, Menu, Locations, and About.
2. The site must provide consistent primary navigation that allows visitors to reach all four pages using keyboard or pointer input.
3. The site must display approved coffee, beverage, and food offerings as readable HTML text organized into three menu categories.
4. The site must provide a dedicated Locations page containing instructor-approved café and opening-hour information once supplied.
5. The site must communicate the company's brand identity, values, and connection to Central Texas using approved client content.
6. The site must adapt to narrow, intermediate, and wide viewport sizes without layout-caused horizontal scrolling or overlapping content.
7. The site must provide descriptive calls to action that direct visitors to the appropriate Menu and Locations pages.
8. The site must use consistent navigation, typography, spacing, and reusable interface patterns across all required pages.
9. The site must be published through GitHub Pages with working navigation, links, and required assets.

---

# 8. Accessibility Requirements

## Semantic Structure

Use semantic HTML elements such as header, nav, main, section, and footer to create a meaningful page structure.

## Heading Structure

Each page will have a descriptive H1 heading followed by logically organized H2 and H3 headings where appropriate.

## Keyboard Access

All navigation links, buttons, and interactive components must be accessible and operable using a keyboard.

## Visible Focus

Interactive elements must have a visible focus indicator so keyboard users can identify their current position.

## Color Contrast

Text and background combinations must meet WCAG AA contrast requirements, including a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text.

## Images / Alternative Text

Meaningful images must include descriptive alternative text. Decorative images will use empty alternative text when implemented as HTML images. Important information will not be communicated through images alone.

## Links & Buttons

Links and buttons must use clear, descriptive labels such as View the Menu and Find a Location instead of vague wording such as Click Here.

## Responsive Reflow / Zoom

Content must remain readable and usable across screen sizes and when browser text is enlarged. Layouts must support reflow at narrow widths without overlapping content or unnecessary horizontal scrolling.

## Interactive Components / Forms

Forms are not required for the MVP. If a collapsible mobile navigation component is needed, it will use an accessible native button, keyboard operation, and appropriate expanded-state information.

## Accessibility QA

Before final delivery, I will perform manual keyboard testing, review heading structure and alternative text, check color contrast, test responsive reflow and browser zoom, and use an automated accessibility tool such as Lighthouse. Findings will be documented in the Week 15 QA report.

---

# 9. MVP — Must Ship

- [ ] A Home page introducing Hill Country Coffee with approved content and clear calls to action.
- [ ] A Menu page displaying all three approved food and beverage categories.
- [ ] A Locations page containing instructor-approved café and opening-hour information.
- [ ] An About page communicating the company's story, values, and local connection.
- [ ] Consistent, working primary navigation and footer across all four pages.
- [ ] A responsive and consistent visual system using reusable CSS styles.
- [ ] Approved client imagery and assets where supplied, with appropriate alternative-text decisions.
- [ ] Accessible page structure, readable contrast, keyboard navigation, and visible focus.
- [ ] A published GitHub Pages website with tested links and completed project documentation.

**Why this scope is achievable and sufficient:**

## The four-page website addresses the client's primary goals without introducing unnecessary technical complexity. The approved content can be organized using semantic HTML and a shared CSS stylesheet, allowing me to reuse navigation, typography, spacing, and other interface patterns. This scope supports the priority tasks of all three personas and is realistic to complete, test, and deliver within the remaining production sprints.

# 10. Future / Out of Scope

| Idea                                          | Classification       | Why It Is Not in the MVP                                                               |
| --------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------- |
| Detailed menu prices and product descriptions | Future enhancement   | Confirmed information has not been supplied.                                           |
| Dietary and allergen information              | Future enhancement   | Requires verified information from the client.                                         |
| Additional café photography                   | Optional enhancement | Depends on the availability of approved assets.                                        |
| Social media links                            | Optional enhancement | Confirmed account links have not been supplied.                                        |
| Online ordering and e-commerce                | Out of scope         | Requires additional systems and integration not included in the approved requirements. |
| Customer accounts and loyalty programs        | Out of scope         | Requires account management and additional functionality.                              |
| Online reservations and live inventory        | Out of scope         | No requirements or supporting systems have been supplied.                              |
| Newsletter and social media API integrations  | Out of scope         | Requires external services that are not necessary for the primary user tasks.          |

Optional enhancements will only be considered after the required MVP is complete and the necessary client information is available.

---

# 11. Sitemap / Information Architecture

Turn your content groups into a clear site structure.

Your sitemap should show:

- the Home page;
- proposed primary pages;
- any meaningful parent/child relationships;
- the likely primary navigation structure.

You may use an indented text sitemap, a simple diagram, or another clear format approved by your instructor.

**This is not a wireframe.** Do not design headers, cards, columns, buttons, colors, or page layouts here.

## Proposed Sitemap

```text
Hill Country Coffee
│
├── Home
│   ├── Company Introduction
│   ├── Brand Statement
│   └── Menu and Location Links
│
├── Menu
│   ├── Espresso & Coffee
│   ├── Tea & Other Drinks
│   └── Café Food
│
├── Locations
│   ├── Café Information
│   ├── Opening Hours
│   └── Visit Information
│
└── About
    ├── Company Story
    ├── Brand Values
    └── Central Texas Connection

Primary Navigation: Home | Menu | Locations | About
```

## Information Architecture Rationale

## Information Architecture Rationale

## I chose a simple four-page structure with clear navigation labels to make important information easy to find. The Menu and Locations pages support the highest-priority user tasks by allowing customers to quickly review food and beverage options, find café information, and check opening hours. The homepage introduces the business and directs visitors to these pages, while the About page provides additional information about the company's values and connection to Central Texas. Consistent navigation across all four pages will help users find information regardless of which page they enter through. This structure supports all three personas while keeping the website organized, accessible, and easy to navigate across devices.

# 12. Technical Approach

## HTML

**Approach:**  
Use semantic HTML5 to create four individual pages: Home, Menu, Locations, and About.

**Reason:**  
Semantic HTML provides a meaningful page structure, supports accessibility, and makes the website easier to maintain.

## CSS

**Approach / framework, if any:**  
Use one shared custom CSS stylesheet with a mobile-first approach, CSS Grid, Flexbox, reusable classes, and media queries.

**Reason:**  
A shared stylesheet will maintain visual consistency across all pages while supporting responsive layouts and reducing repeated code.

## JavaScript

**Needed?** Limited

**Planned use:**  
JavaScript will only be used if a collapsible mobile navigation component is necessary.

**Reason:**  
The website is primarily informational and does not require complex interactions. Limiting JavaScript will reduce unnecessary complexity and support maintainability.

## Libraries / Components

**Needed?** No

**If yes, what and why?**  
No additional libraries are currently required. Native HTML and CSS can support the approved MVP.

## GitHub / Deployment

**Approach:**  
Use Visual Studio Code for development, Git for version control, GitHub for maintaining project files, and GitHub Pages to publish the website. Meaningful commits will document progress throughout planning, production, and QA.

## Technologies Considered but Not Selected

- React — unnecessary for a small informational website without complex application states.
- WordPress — considered as a CMS option, but a static website is sufficient for the approved content and scope.
- Bootstrap and Tailwind CSS — custom CSS provides sufficient flexibility without adding framework dependencies.
- External APIs — no approved functionality requires third-party integrations.

---

# 13. Production Milestones

Plan the major checkpoints for the remaining client-project sprints. Keep these at the milestone level rather than listing every small task.

| Milestone                         | What Should Be True at This Point                                                                               | Key Dependency                                                 |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Production ready — End of Week 13 | Client goals, user needs, requirements, content inventory, sitemap, MVP, and technical approach are documented. | Complete review of supplied client materials and project plan. |

| Core site built — Week 14 | All four MVP pages exist with approved content, working navigation, consistent styling, and responsive layouts. | Completed discovery plan, production starter files, and approved assets. |

| QA / refinement ready — Week 15 | The published website has been tested against requirements. Defects are documented, prioritized, corrected, and retested. | Published production build and completed core functionality. |

## | Final delivery ready — Week 16 | Final documentation, verified website, release status, and portfolio evidence are prepared for delivery. | Completed QA, resolved release-blocking defects, and final project documentation. |

# 14. Risks & Dependencies

Identify at least three.

| Risk / Dependency                                              | Impact | Likelihood | Response / Mitigation                                                                                                                              |
| -------------------------------------------------------------- | ------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Final café locations and opening hours have not been supplied. | High   | High       | Use only instructor-approved placeholder information during production. Document any remaining missing information without inventing client facts. |

| Final logo and photography assets may not be available during production. | Medium | High | Review supplied production assets before implementation. Maintain a functional layout that does not depend on unavailable imagery. |

| Responsive and accessibility issues may affect usability or delay delivery. | High | Medium | Test layouts and keyboard navigation throughout production, prioritize required functionality, and reserve Week 15 for structured QA and corrections. |

---

# 15. Prioritized Sprint Backlog

| Task                                                                   | Priority | Effort | Dependency                           | Status |
| ---------------------------------------------------------------------- | -------- | ------ | ------------------------------------ | ------ |
| Merge production starter files into the continuing project folder      | High     | Small  | Completed Week 13 plan               | To Do  |
| Establish shared typography, colors, spacing, and CSS variables        | High     | Medium | Client brand direction               | To Do  |
| Build shared header, primary navigation, and footer                    | High     | Medium | Approved sitemap                     | To Do  |
| Build Home page with approved introductory content and calls to action | High     | Medium | Shared interface styles              | To Do  |
| Build Menu page with all three approved categories                     | High     | Medium | Approved menu content                | To Do  |
| Build Locations page with approved visit information                   | High     | Small  | Instructor-approved location details | To Do  |
| Build About page with company description and values                   | High     | Small  | Approved company content             | To Do  |
| Add approved imagery and appropriate alternative text                  | Medium   | Small  | Available client assets              | To Do  |
| Test and refine responsive layouts                                     | High     | Medium | All required pages built             | To Do  |
| Review keyboard access, focus, headings, and contrast                  | High     | Medium | Core interface implemented           | To Do  |
| Publish development build and update README                            | High     | Small  | Functional production build          | To Do  |
| Perform functional, responsive, cross-browser, and accessibility QA    | High     | Large  | Published website                    | To Do  |
| Document, prioritize, correct, and retest defects                      | High     | Medium | Completed initial QA                 | To Do  |
| Complete QA report and release-readiness documentation                 | High     | Medium | Verified test results                | To Do  |
| Prepare final handoff and portfolio evidence                           | Medium   | Medium | Completed QA and final release       | To Do  |

---

# 16. Definition of Done

## Content

- [ ] Required MVP content is present.
- [ ] Client facts have not been invented.
- [ ] Content has been proofread.
- [ ] All three approved menu categories are included.
- [ ] Location and opening-hour information uses instructor-approved content.

## Responsive Design

- [ ] Required pages work at narrow, intermediate, and wide viewport sizes.
- [ ] Content reflows without horizontal scrolling caused by the layout.
- [ ] Navigation and menu content remain readable and usable on mobile devices.
- [ ] Layouts remain usable when the browser is gradually resized.

## Functionality

- [ ] Navigation works.
- [ ] Required interactive components work, if implemented.
- [ ] Links are tested.
- [ ] Homepage calls to action lead to the correct pages.
- [ ] All four required pages are accessible through the primary navigation.

## Accessibility

- [ ] Semantic HTML has been reviewed.
- [ ] Heading structure is logical.
- [ ] Keyboard access has been tested.
- [ ] Visible focus is present.
- [ ] Color contrast has been checked.
- [ ] Meaningful images have appropriate alternative text.
- [ ] Links/buttons have understandable labels.
- [ ] Responsive reflow/zoom has been checked.
- [ ] Menu and location information is available as readable HTML text.
- [ ] Automated accessibility findings have been reviewed and documented.

## QA

- [ ] Required pages have been tested.
- [ ] Narrow, intermediate, and wide viewport sizes have been tested.
- [ ] The published website has been tested in at least two modern browsers.
- [ ] Defects have been documented and prioritized by severity.
- [ ] Corrected defects have been retested and relevant regression checks completed.
- [ ] No unresolved Critical or required High-severity defects remain unless an exception is approved where permitted.

## GitHub & Handoff

- [ ] Current source files are pushed to GitHub.
- [ ] README documentation is complete.
- [ ] Final project link works.
- [ ] The published GitHub Pages website loads correctly.
- [ ] The client project plan and QA report are included and linked in the README.
- [ ] Meaningful Git commits document planning, production, and corrections.
- [ ] Final release status and remaining issues are documented.

---

# 17. Open Questions / Assumptions

1. What instructor-approved café location details and opening hours will be available for production?
2. Will final logo files, café photography, or other approved visual assets be supplied before the production sprint?
3. Will additional menu descriptions, pricing, or dietary information be supplied, or should the final website remain limited to the currently approved menu categories?

Until these questions are resolved, the project will use only approved client content and instructor-approved placeholders. Unsupported information will not be invented.

# Final Planning Check

- [x] I used the supplied client brief.
- [x] I used all required personas.
- [x] I identified three prioritized business goals.
- [x] I wrote one user-need statement per persona.
- [x] I prioritized user tasks.
- [x] I completed the content inventory and explained how related content should be organized.
- [x] I wrote testable functional requirements.
- [x] I planned accessibility requirements.
- [x] I clearly separated MVP from future/out-of-scope ideas.
- [x] I created a sitemap / information architecture based on user tasks and content organization.
- [x] I justified my technical approach.
- [x] I identified production milestones.
- [x] I identified at least three risks/dependencies.
- [x] I created a prioritized backlog.
- [x] I created a Definition of Done.
- [x] I documented open questions instead of inventing answers.
- [x] I stopped at planning: I did not create Week 14 interface or production work.
