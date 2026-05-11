# HYQ Landing Page

A simple HighQ landing page with client-side signup storage using local browser storage.

## Features

- ✅ **Working countdown timer** to August 1st, 2026
- ✅ **Email validation** and signup form
- ✅ **Signup count persisted locally in the browser**
- ✅ **Responsive design** with Tailwind CSS
- ✅ **Custom logo** and branding
- ✅ **FAQ accordion** functionality

## Setup

1. Open `code.html` directly in your browser.
2. Or use a static file server / Live Server extension if you prefer.

## How it works

- The form validates the email address in the browser.
- Successful signups increment the local signup counter.
- The count is saved in `localStorage` so it persists between page reloads.

## Files

```
├── code.html      # Main landing page
├── README.md      # This documentation
├── .gitignore     # Optional ignore rules
```

## Notes

- No backend is required.
- The signup count is stored in the browser using `localStorage`.
- This page is ready to use as a static HTML landing page.

## Troubleshooting

- If the page is not updating, try refreshing the browser.
- If the count does not persist, make sure browser storage is enabled.
