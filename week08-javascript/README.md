# Week 8 — JavaScript Interaction Handoff

## Hill Country Trail Guide

**Primary User:** Maya Torres

## Required Behaviors

1. Accessible trail-difficulty disclosure
2. Hike-planning form validation/submission feedback

---

## JavaScript Decisions

### Decision 1 — DOM Selection

What elements did your script need to select, and why?

I used document.querySelector() to select the
-difficulty button
-explanation panel
-hike planning form
-feedback area.

These elements needed to be selected so JavaScript could respond to user actions and update the page without changing the original HTML structure.

### Decision 2 — Event Handling

What events did you listen for? Why were those events appropriate?

I used addEventListener() to listen for a click on the difficulty button and a submit event on the hike planning form. click event allows users to show/ hide the difficulty explanation, while the submit event responds when users finish their hike plan.

### Decision 3 — State / DOM Update

How did the interface change after user action?

When the difficulty button is clicked, JavaScript checks whether the explanation is hidden and changes its visibility. For the planning form js checks that the required fields are valid before displaying a confirmation message with the user's selected trail, experience level, and available time.

### Decision 4 — Accessibility

How did you preserve or improve keyboard/accessibility behavior?

I kept the existing HTML buttons and form validation so users can interact with the page using a keyboard. I also updated aria-expanded whenever the difficulty explanation opens or closes. The form feedback uses an existing live region so screen readers can announce the confirmation.

---

## Testing Notes

### Difficulty Disclosure

- Mouse:Clicking the button opens and closes the difficulty explanation successfully.
- Keyboard:Enter and Space activate the button when focused.
- `aria-expanded`:Changes between true and false to match the panel's visibility.
- Console errors: no errors

### Planning Form

- Empty/invalid submission: unfinished pop up statement
- Valid submission: confirmation message
- Keyboard: using tab space and space bar to menuvior
- Console errors:

---

## Live Site

[Add GitHub Pages URL here.]
