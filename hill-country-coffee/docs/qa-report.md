# Hill Country Coffee — QA Report

**WebWorks Studio**  
**Week 15: Test, Refine & Deliver — Quality Assurance**

**Student:** Jacqueline Perez  
**Test Date:** December 10, 2026  
**Live Site URL:** https://jacquelinenayeli-del.github.io/WebWorks-Studio/hill-country-coffee/index.html  
**Repository URL:** https://github.com/jacquelinenayeli-del/WebWorks-Studio/tree/main/hill-country-coffee

---

# 1. Release Candidate Summary

The Hill Country Coffee website includes four completed MVP pages: Home, Menu, Locations, and About. The website includes consistent navigation, responsive layouts, brand styling, illustrative photography, and approved client content. Location details remain pending with instructor approval. The website is feature complete within the agreed MVP scope.

---

# 2. Test Environment

## Browsers Tested

| Browser       | Version      | Device / OS | Result |
| ------------- | ------------ | ----------- | ------ |
| Google Chrome | Not recorded | Mac / macOS | Pass   |
| Safari        | Not recorded | Mac / macOS | Pass   |

## Representative Viewports

| Viewport             | Approximate Width | Result |
| -------------------- | ----------------: | ------ |
| Narrow / phone       |             375px | Pass   |
| Medium / tablet-like |             768px | Pass   |
| Wide / desktop       |            1440px | Pass   |

Testing included representative viewport sizes and gradual browser resizing.

---

# 3. Definition of Done Review

## Content

- [x] Required MVP content is present.
- [x] Client facts have not been invented.
- [x] Content has been proofread.
- [x] Required pages are complete.

**Notes:**  
All four required pages are complete within the approved scope. Location information remains pending with instructor approval. Original photography and AI-generated illustrative imagery were incorporated with permission.

## Responsive Design

- [x] Required pages work at narrow widths.
- [x] Required pages work at medium widths.
- [x] Required pages work at wide widths.
- [x] No layout-caused horizontal scrolling occurs.
- [x] Content order remains understandable.

**Notes:**  
The website was tested at mobile, tablet, and desktop widths. Navigation adjusts to smaller screens, cards stack appropriately, and images remain responsive. Gradual resizing did not reveal layout problems.

## Functionality

- [x] Primary navigation works.
- [x] Required links work.
- [x] Required calls to action work.
- [x] Required interactions work.
- [x] No obvious unresolved JavaScript errors remain.

**Notes:**  
Navigation and calls to action successfully connect users to the appropriate pages. No additional custom interactions were required for the MVP. The Chrome DevTools Console was reviewed on all four pages, and no unresolved errors were identified.

## Accessibility

- [x] Semantic HTML reviewed.
- [x] Heading structure reviewed.
- [x] Keyboard operation tested.
- [x] Visible focus verified.
- [x] Focus order reviewed.
- [x] Color contrast reviewed.
- [x] Alternative-text decisions reviewed.
- [x] Link/button labels reviewed.
- [x] Responsive reflow / enlarged text reviewed.
- [x] Custom interactive states/labels reviewed, if applicable.

**Notes:**  
All four pages received a Lighthouse accessibility score of 100. Manual testing included keyboard navigation, visible focus, heading structure, alternative text, readable contrast, and 200% browser zoom. No additional custom interactive components were required.

## GitHub & Handoff

- [x] Latest source is pushed.
- [x] Live GitHub Pages site reflects the latest source.
- [ ] README is current.
- [x] Discovery plan remains in `docs/`.
- [x] QA report is saved in `docs/`.

**Notes:**  
The published website was checked against the latest website changes. The original discovery plan remains in the project documentation folder. The README will be finalized with the QA report link before the final handoff.

---

# 4. Functional Testing

| Test ID | User Task / Feature         | Expected Result                        | Actual Result                         | Pass / Fail | Defect ID if Failed |
| ------- | --------------------------- | -------------------------------------- | ------------------------------------- | ----------- | ------------------- |
| F-01    | Primary navigation          | All four pages are accessible          | All navigation links work             | Pass        | N/A                 |
| F-02    | Home page primary CTA       | Opens the Menu page                    | Correct page opens                    | Pass        | N/A                 |
| F-03    | Menu access                 | Menu categories and items are readable | All categories display correctly      | Pass        | N/A                 |
| F-04    | Location information access | Opens Locations page                   | Approved pending information displays | Pass        | N/A                 |
| F-05    | About / brand information   | Company story and values display       | Content displays correctly            | Pass        | N/A                 |
| F-06    | Required interaction        | Navigation and links respond correctly | Links respond correctly               | Pass        | N/A                 |
| F-07    | Image loading               | Images display without broken assets   | All photographs load                  | Pass        | N/A                 |
| F-08    | About page CTAs             | Buttons open the correct pages         | Both buttons work                     | Pass        | N/A                 |
| F-09    | Browser console             | No unresolved errors                   | No unresolved errors identified       | Pass        | N/A                 |

---

# 5. Responsive Testing

| Test ID | Page / Component          | Narrow | Medium | Wide | Notes / Defect ID                       |
| ------- | ------------------------- | ------ | ------ | ---- | --------------------------------------- |
| R-01    | Header / navigation       | Pass   | Pass   | Pass | Navigation remains readable             |
| R-02    | Home hero                 | Pass   | Pass   | Pass | Text and photography adjust correctly   |
| R-03    | Repeated cards / sections | Pass   | Pass   | Pass | Cards adapt to available space          |
| R-04    | Menu content              | Pass   | Pass   | Pass | Menu items remain readable              |
| R-05    | Locations content         | Pass   | Pass   | Pass | Content remains accessible              |
| R-06    | Footer                    | Pass   | Pass   | Pass | Footer displays correctly               |
| R-07    | About page                | Pass   | Pass   | Pass | Values and photography adjust correctly |
| R-08    | Horizontal scrolling      | Pass   | Pass   | Pass | No layout-caused horizontal scrolling   |
| R-09    | Text and buttons          | Pass   | Pass   | Pass | Text and buttons remain usable          |

Gradual resizing was also completed without identifying additional layout defects.

---

# 6. Cross-Browser Testing

| Test ID | Feature / Page       | Chrome | Safari | Notes / Defect ID                              |
| ------- | -------------------- | ------ | ------ | ---------------------------------------------- |
| B-01    | Home page            | Pass   | Pass   | Layout and photograph display correctly        |
| B-02    | Navigation           | Pass   | Pass   | All links work                                 |
| B-03    | Menu page            | Pass   | Pass   | Content and images display correctly           |
| B-04    | Locations page       | Pass   | Pass   | Approved content displays                      |
| B-05    | Required interaction | Pass   | Pass   | Navigation and CTAs work                       |
| B-06    | About page           | Pass   | Pass   | Content and photograph display correctly       |
| B-07    | Visual consistency   | Pass   | Pass   | Typography, colors, and spacing are consistent |

Browser versions were not recorded. No cross-browser defects were reported during the completed checks.

---

# 7. Accessibility Testing

## Tool-Assisted Check

**Tool Used:**  
Google Lighthouse through Chrome Developer Tools, using the mobile accessibility audit.

**Pages Checked:**

| Page      | Accessibility Score |
| --------- | ------------------: |
| Home      |             100/100 |
| Menu      |             100/100 |
| Locations |             100/100 |
| About     |             100/100 |

**Important Findings:**  
All four published pages received a score of 100, indicating that the scored automated accessibility checks passed. Manual testing was also completed because automated tools cannot identify every accessibility issue.

## Keyboard Test

- [x] Skip link works, if present.
- [x] Primary navigation is reachable.
- [x] All links/buttons are reachable.
- [x] Required interaction works.
- [x] Focus remains visible.
- [x] Focus order is logical.
- [x] No keyboard trap occurs.

**Notes:**  
The website was tested using Tab, Shift + Tab, and Enter. Navigation links and calls to action were reachable and functional. Focus indicators remained visible, and the skip link provided access to the main content.

## Headings & Landmarks

**Findings:**  
The website uses semantic HTML elements, including header, navigation, main, section, article, and footer. Heading levels provide a logical structure for the content.

## Alternative Text

**Findings:**  
Informative photographs include alternative text. During initial keyboard testing, I noticed that image descriptions were not announced. Additional verification confirmed that the image descriptions were successfully communicated. This was not a confirmed website defect, and no code change was required.

## Links & Buttons

**Findings:**  
Navigation links and calls to action use descriptive labels, including View the Menu and Find a Location. Links are keyboard-accessible and direct users to the appropriate pages.

## Contrast

**Findings:**  
The website uses dark brown text, cream backgrounds, and olive green buttons. Visual review and Lighthouse testing did not identify contrast problems in the completed checks.

## Reflow / Enlarged Text

**Method:**  
Browser zoom was increased to 200%. The website was also tested at narrow, medium, and wide viewport sizes.

**Findings:**  
Content remained readable and usable. No overlapping or clipped content was identified during enlarged-text testing.

---

# 8. Content & Link Review

- [x] Client-facing copy proofread.
- [x] No unsupported client facts added.
- [x] All navigation links tested.
- [x] All calls to action tested.
- [x] External links, if any, tested.
- [x] Images/assets load on the published site.
- [x] Page titles are meaningful.
- [x] Basic metadata is present.

**Notes:**  
Client-facing content was reviewed for accuracy and readability. All required internal links and photographs were tested. No additional external client links were required. Each page includes a meaningful title and meta description. Location details remain pending rather than being replaced with invented information.

---

# 9. Defect Log

| ID     | Title                            | Severity | Page / Location     | Steps to Reproduce                                                                     | Expected                                                 | Actual                                                       | Status                | Resolution / Retest Notes                                                |
| ------ | -------------------------------- | -------- | ------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ | --------------------- | ------------------------------------------------------------------------ |
| QA-001 | Potential alternative-text issue | N/A      | Website photography | Navigate through the page using Tab and check whether image descriptions are announced | Image descriptions are available to assistive technology | Images were not announced during initial keyboard navigation | Closed — Not a Defect | Additional verification confirmed that image descriptions work correctly |

No confirmed Critical, High, Medium, or Low severity defects were identified during the completed QA tests.

---

# 10. Retest Record

| Defect ID | Fix Commit / Description | Retest Steps                                                    | Result | Final Status          |
| --------- | ------------------------ | --------------------------------------------------------------- | ------ | --------------------- |
| QA-001    | No code change required  | Verify that image alternative text is communicated successfully | Pass   | Closed — Not a Defect |

No confirmed Critical, High, or Medium defects required corrective commits during this QA phase.

---

# 11. Regression Check

- [x] Navigation still works.
- [x] Responsive behavior remains intact.
- [x] Accessibility behavior remains intact.
- [x] Required interaction still works.
- [x] No unresolved console errors appeared.
- [x] Published GitHub Pages build reflects the current website source.

**Notes:**  
No corrective code changes were required during the formal QA phase. Final verification confirmed that navigation, responsive layouts, accessibility behavior, and published website functionality remained intact.

---

# 12. Final Defect Summary

| Severity | Found | Verified Fixed | Remaining |
| -------- | ----: | -------------: | --------: |
| Critical |     0 |              0 |         0 |
| High     |     0 |              0 |         0 |
| Medium   |     0 |              0 |         0 |
| Low      |     0 |              0 |         0 |

One potential alternative-text concern was investigated and determined not to be a defect.

---

# 13. Release Readiness

- [x] **Ready**
- [ ] **Ready with documented minor issues**
- [ ] **Not ready**

## Release Statement

The Hill Country Coffee website is ready for release within the approved MVP scope. All four required pages are complete, and essential user tasks, including navigating the website, viewing the menu, and accessing location information, work successfully. The website was tested in Chrome and Safari at mobile, tablet, and desktop widths. All four pages received a Lighthouse accessibility score of 100, and manual accessibility testing confirmed keyboard navigation, visible focus, alternative text, and readable content at 200% zoom. No Critical or High severity defects remain. Location information is still pending with instructor approval and should be updated when the client provides the final details.

---

# 14. Remaining Issues

| Issue                  | Severity         | Why It Remains                                      | Recommended Next Step                                                        |
| ---------------------- | ---------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| Final location details | Deferred content | Approved location information has not been provided | Update the Locations page when verified client information becomes available |

No known release-blocking issues remain.

---

# Final QA Handoff Check

- [x] I tested the published site.
- [x] I tested at least two browsers available to me.
- [x] I tested narrow, medium, and wide layouts.
- [x] I ran a tool-assisted accessibility check.
- [x] I completed a keyboard-only test.
- [x] I reviewed headings, labels, alt text, contrast, and reflow.
- [x] I documented and investigated the potential accessibility issue.
- [x] I reviewed defect severity and status.
- [x] No confirmed Critical defects remain.
- [x] No confirmed High-severity defects remain.
- [x] Retesting requirements were reviewed.
- [x] Final functionality was verified.
- [x] Latest website changes are pushed to GitHub.
- [x] The live site reflects the current website source.
- [ ] README links to this QA report and the live site.
- [x] A release-readiness statement is complete.
