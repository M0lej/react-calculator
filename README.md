# React Calculator

A modern calculator application built with **React**, **TypeScript**, and **Vite**. The project provides a clean, responsive calculator interface, support for basic arithmetic operations, and the ability to perform calculations using either the on-screen buttons or a physical keyboard.

The application was designed as a practical example of building an interactive user interface with React components, state management, and SASS styling.

## Live Demo

[View the application online](https://react-calculator-molej.vercel.app/)

## Features

### Basic Arithmetic Operations

- Addition.
- Subtraction.
- Multiplication.
- Division.
- Decimal number input.
- Percentage calculation.
- Switching a number to its opposite value using the `+/-` button.
- Displaying the current result and previous operation.

### Keyboard and Buttons

- All main buttons can be activated by clicking.
- Numeric keys and the `+`, `-`, `*`, `/`, and `.` characters can be entered using a physical keyboard.
- The `Enter` key calculates the result, just like the `=` button.
- The `c` key clears the current input and resets the calculator.

### Interactive Interface

- Clear preview of the current operation.
- Particle effect animation when a button is clicked.
- Flexible, centered layout that adapts to the screen height and width.
- Custom Trueno font.
- An `Error` message for invalid operations, such as division by zero.

## Technologies

The project was developed using:

- React 19
- TypeScript
- Vite
- SASS
- ESLint
- Trueno font

## Getting Started

### Requirements

- Node.js
- npm

### Installation

```bash
npm install
```

### Development Mode

```bash
npm run dev
```

After startup, open the address displayed by Vite, usually `http://localhost:5173`.

### Production Build

```bash
npm run build
```

The production-ready application will be generated in the `dist` directory.

### Preview the Production Build

```bash
npm run preview
```

### Run the Linter

```bash
npm run lint
```

## Project Structure

- `src/Calculator.tsx` - Main calculator logic, button handling, and keyboard event handling.
- `src/main.tsx` - React application entry point.
- `src/styles/main.sass` - Calculator appearance, responsiveness, and animations.
- `src/assets/fonts/` - Font resources used by the interface.
- `public/` - Public files available directly through the application.
- `vite.config.ts` - Vite configuration and React integration.
- `package.json` - Project dependencies and npm scripts.

## Project Goals

This project was created for educational purposes and as part of a portfolio. The main focus is:

- A clear and responsive user interface.
- Simple, modular React component logic.
- State management for input values.
- Supporting interactions through both a mouse and keyboard.
- Using TypeScript to improve code safety and readability.
- Combining modern frontend tools with the core experience of a calculator.

## License

This project was created for educational and presentation purposes.

## Resource Credits

The interface uses the Trueno font, distributed under the SIL Open Font License (OFL).
