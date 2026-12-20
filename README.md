# little-lemon-booking-app

🍋

A responsive website for Little Lemon, a family-run Mediterranean restaurant in Chicago. Visitors can browse the menu, order online and reserve a table with a validated booking form. Built with React for the Meta Front-End Developer Capstone.

**Live demo:** [vercel link]

## Features

- Home, About, Menu and Order online pages
- Table booking form with date, time, diners, occasion and name
- Available times change with the chosen date
- Form validation with clear error messages
- Confirmation page after booking
- Mobile-friendly layout with accessible labels and ARIA attributes

## Tech stack

React, React Router, Jest and React Testing Library, CSS

## Getting started

```bash
git clone https://github.com/[your-username]/[repo-name].git
cd [repo-name]
npm install
npm start
```

Open http://localhost:3000.

## Running tests

```bash
npm test -- --watchAll=false
```

## Booking rules

- Date: required, today or later
- Time: must be one of the available times
- Diners: 1 to 10
- Occasion and name: required

The submit button stays disabled until the form is valid.