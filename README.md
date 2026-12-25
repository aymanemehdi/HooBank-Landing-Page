# HooBank Landing Page

HooBank is a modern, responsive banking landing page built with React, Tailwind CSS, and Vite. It showcases a polished fintech UI with reusable components, responsive layouts, business statistics, payment features, testimonials, partner logos, and calls to action.

<p align="center">
  <img src="./public/project-capture.png" alt="HooBank landing page preview" />
</p>

---

## Features

- Modern fintech landing page UI
- Fully responsive layout
- Reusable React component architecture
- Tailwind CSS utility-first styling
- Navigation with mobile menu
- Business statistics and feature highlights
- Billing, card, testimonial, and partner sections
- Fast development and production builds with Vite

---

## Project Structure

```text
├── public/
│   └── hoobank.svg
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Billing.jsx
│   │   ├── Business.jsx
│   │   ├── Button.jsx
│   │   ├── CardDeal.jsx
│   │   ├── Clients.jsx
│   │   ├── CTA.jsx
│   │   ├── FeedbackCard.jsx
│   │   ├── Footer.jsx
│   │   ├── GetStarted.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   ├── Stats.jsx
│   │   └── Testimonials.jsx
│   ├── constants/
│   │   └── index.js
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── style.js
├── SECURITY.md
├── LICENSE
├── index.html
├── README.md
├── package.json
├── postcss.config.cjs
├── tailwind.config.cjs
└── vite.config.js
```

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/aymanemehdi/HooBank-Landing-Page.git
   cd HooBank-Landing-Page
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

---

## Running the Project

```bash
npm run dev
```

The development server runs at **http://localhost:5173** by default.

Open it in your browser and edit files in `src/`. Vite will automatically reload the page when changes are saved.

---

## Building for Production

```bash
npm run build
npm run preview
```

`npm run build` creates the optimized production build, and `npm run preview` serves that build locally.

---

## Tech Stack

| Tool / Library | Description |
|----------------|-------------|
| **Vite** | Fast frontend build tool |
| **React 18** | Component-based UI library |
| **JavaScript (ES Modules)** | Modern JavaScript module system |
| **Tailwind CSS 3** | Utility-first CSS framework |
| **PostCSS** | CSS transformation pipeline |

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Run the development server |
| `npm run build` | Build the project for production |
| `npm run preview` | Preview the production build locally |

---

## Deployment

The easiest way to deploy your app is using [Vercel Platform](https://vercel.com) from the creators of Next.js.

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

---

## Security

Please review our [Security Policy](SECURITY.md) for information about reporting vulnerabilities.

## License

This project is licensed under the [MIT License](LICENSE).

---

**Copyright © Aymane Mehdi**