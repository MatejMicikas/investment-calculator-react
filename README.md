# Investment Calculator – React App

A small React project focused on **clean component structure**, **predictable state updates**, and **separating UI from calculation logic**.

The repository serves as a **portfolio project** demonstrating front-end fundamentals: controlled inputs, state lifting, derived data, and rendering tabular results.

---

## Live Preview

_Add your deployed URL here (e.g. Vercel / Netlify):_

https://your-app-url.vercel.app/

---

## Features

- Investment growth calculation based on:
  - initial investment
  - annual contributions
  - expected annual return (%)
  - duration (years)
- Controlled form inputs with a single state object
- Instant result table rendering (year-by-year breakdown)
- Currency formatting (Intl.NumberFormat)
- Basic validation message (duration must be > 0)

---

## Tech Stack

- **React** (functional components, hooks)
- **Vite**
- **JavaScript (ES6+)**
- **CSS**

---

## Project Structure

```text
src/
├── components/
│   ├── Header.jsx
│   ├── Results.jsx
│   └── UserInput.jsx
├── util/
│   └── investment.js
├── assets/
│   └── investment-calculator-logo.png
├── App.jsx
├── index.jsx
└── index.css
```

**Highlights:**
- Inputs are implemented as **controlled components**
- One `userInput` state object drives the whole UI
- Calculation logic extracted to `util/investment.js`
- Results are rendered as a clean, readable table

---

## Key Concepts Demonstrated

- React component composition
- Lifting state up + passing handlers via props
- Immutable state updates (functional `setState`)
- Derived data (results computed from state)
- Separation of concerns (UI vs. business logic)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/MatejMicikas/investment-calculator-react
cd investment-calculator-react
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

The app will be available at:

```
http://localhost:5173
```

---

## Possible Improvements

- Add input constraints (min/step) and better UX for invalid values
- Add charts (e.g. value over time) for better visualization
- Add unit tests for the calculation module
- Add a currency selector / localization settings

---

## 👤 Author

Matej Micikáš  
Front-end / JavaScript developer  
Interested in clean React architecture and maintainable code

---

## License

This project is open source and available under the [MIT](LICENSE) License.