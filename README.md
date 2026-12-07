# Registration Page

A sign-up page for a fictional business banking product called Winden, built with React as a learning project.

The page is split in two. The left side has the logo, a headline and a customer testimonial. The right side has a registration form that collects first name, last name, email, company name and phone number.

## Work in progress

I'm still learning React, so this project is unfinished and I'm improving it as I learn.

**What I'm working on right now**

- The `useState` hook, which stores each form field's value
- Event handlers, such as `onChange` for the inputs and `onSubmit` for the form

**What I've practiced so far**

- Building controlled inputs, where each input's value comes from state and updates through `onChange`
- Preventing the default form reload with `e.preventDefault()`
- Splitting a page into components (`Lefttop`, `RightTop`) and importing them into `App`
- Styling with separate CSS files for each component

**What I still want to learn**

- Other hooks: `useEffect`, `useRef`, `useContext`, `useReducer`, `useMemo` and `useCallback`
- Form validation and showing error messages
- Sending form data to a backend or API
- React Router for multi-page flows
- Custom hooks
- Other core React concepts, like lifting state up, conditional rendering and component lifecycle

## Project structure

```
src/
├── App.jsx
├── App.css
└── components/
    ├── left/
    │   ├── Lefttop.jsx
    │   └── Lefttop.css
    └── right/
        ├── RightTop.jsx
        └── RightTop.css

```

## Current behavior

- Submitting the form logs the entered values to the browser console. It doesn't send them anywhere yet.
- First name, last name, email and company name are required. Phone number is optional.

## Notes

- File names are case-sensitive on some systems, so imports must match the file name exactly (`RightTop`, not `righttop`).
- `Lefttop.css` and `RightTop.css` rely on the `.panel-left` and `.panel-right` wrappers in `App.jsx`, so keep the components inside them.
