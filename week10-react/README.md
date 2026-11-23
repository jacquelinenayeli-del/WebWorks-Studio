# Week 10: Meet React — Component-Based Web Development

## Project Overview

**Role:** Junior Front-End Developer  
**Project:** Community Connect React Service Directory

For this project, I worked on making the service directory easier to manage using React. Instead of repeating the same HTML for every service, I created one component that could be reused. I also added filter buttons so users can choose which services they want to see.

---

# React Decisions

## Decision 1

**React Concept:** Components and Props

**Used For:** I created a ServiceCard component to show the service name, category, description, and details.

**Why It Helps:** I didn't have to keep writing the same HTML for every card. I could use the same component and just change the information using props.

## Decision 2

**React Concept:** List Rendering with map() and Keys

**Used For:** I used map() to go through the services array and display all six service cards. I also used each service's ID as its key.

**Why It Helps:** This made it easier to display all the services without writing each card separately. If I needed to add another service, I could add it to the array instead of creating another card from scratch.

## Decision 3

**React Concept:** State and Event Handling

**Used For:** I used useState() to keep track of which filter was selected. I also used onClick and filter() to change which cards showed up when a button was clicked.

**Why It Helps:** The user can click on a category and only see the services that match it. I also added aria-pressed so the selected button has an accessible state.

---

# React Reflection

React was a little different from what I worked on in Week 8. Before, I was using JavaScript to find elements on the page and change them directly. With React, I learned how to use components and state to update what shows on the page. I liked that I could reuse one component instead of writing the same code multiple times. The confusing part for me was learning how props, map(), and curly braces worked together. I'm still getting used to React, but I understand why it can make organizing a website easier.

---

# Testing Notes

- [x] `npm install` completed successfully
- [x] `npm run dev` runs the project
- [x] ServiceCard is reusable
- [x] Services render from the supplied array
- [x] Every rendered service uses a stable key
- [x] All filter works
- [ ] Health filter works
- [x] Housing filter works
- [ ] Community filter works
- [x] Active filter is visually clear
- [x] Active filter uses an accessible programmatic state
- [ ] Keyboard interaction works
- [ ] Browser console has no unresolved warnings/errors
- [x] `npm run build` completes successfully

---

# Final Handoff Check

- [x] My project folder is named `week10-react`
- [x] I used the supplied React/Vite project
- [x] `ServiceCard.jsx` exists
- [x] I used props
- [x] I used `map()`
- [x] I used stable keys
- [x] I used `useState()`
- [x] I used React event handling
- [x] I used native buttons for filters
- [ ] `node_modules` is not committed
- [x] My README is complete
- [ ] I committed and pushed the completed project
