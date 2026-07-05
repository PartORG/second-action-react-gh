# Second Action React GH

A simple React application to demonstrate GitHub Actions integration and best practices.

[![JavaScript](https://img.shields.io/badge/javascript-%23311B97.svg?style=for-the-badge&logo=javascript&logoColor=%23FFD700)] [![React](https://img.shields.io/badge/react-61DAFB.svg?style=for-the-badge&logo=react&logoColor=white)] [![License](https://img.shields.io/github/license/PartORG/second-action-react-gh)] [![GitHub Actions](https://github.com/PartORG/second-action-react-gh/workflows/deployment/badge.svg)] [![Vite](https://img.shields.io/badge/vite-%23646cff.svg?style=for-the-badge&logo=vite&logoColor=white)]

## Introduction

Welcome to Second Action React GH! This project is a simple React application designed to help you understand how to integrate GitHub Actions into your development workflow. It showcases best practices for testing, building, and deploying a React app using Vite.

The primary workflow of this project includes:

1. **Development**: Running the application locally.
2. **Testing**: Ensuring the codebase is free from bugs.
3. **Building**: Preparing the application for production.
4. **Previewing**: Serving the built application locally.
5. **Deployment**: Automating deployment using GitHub Actions.

This project aims to provide a solid foundation for building and maintaining modern React applications with continuous integration and delivery (CI/CD) pipelines.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Testing](#testing)
- [Limitations](#limitations)
- [License](#license)

## Features

### Development

- **Local Development**: Run the application locally using `npm run dev`.

### Testing

- **Unit Tests**: Automated unit tests for React components.
- **Integration Tests**: Ensure components interact correctly.

### Building

- **Production Build**: Prepare the application for production with `npm run build`.

### Previewing

- **Local Preview**: Serve the built application locally with `npm run preview`.

### Deployment

- **GitHub Actions**: Automate deployment to a staging environment using GitHub Actions.

## How It Works

This project uses Vite as the build tool, which provides a fast development server and efficient production builds. The React app is structured into components, each with its own test file for unit testing.

The GitHub Actions workflows are defined in `.github/workflows/`. The `deployment.yml` workflow handles deploying the application to a staging environment, while the `output.yml` workflow outputs build information.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **React** | JavaScript library for building user interfaces. |
| **Vite** | Build tool that aims to provide a faster and leaner development experience for modern web projects. |
| **Jest** | Testing framework for JavaScript applications. |
| **@testing-library/react** | Testing utilities for React components. |

## Requirements

- Node.js (>= 14.x)
- npm (>= 7.x)

## Installation

To install the dependencies, run:

```sh
npm install
```

## Configuration

No additional configuration is required beyond what's defined in `package.json`.

## Quick Start

To get started with the project, follow these steps:

1. **Install Dependencies**:
   ```sh
   npm install
   ```

2. **Run Development Server**:
   ```sh
   npm run dev
   ```

3. **Build for Production**:
   ```sh
   npm run build
   ```

4. **Preview the Build**:
   ```sh
   npm run preview
   ```

5. **Run Tests**:
   ```sh
   npm run test
   ```

## Usage

### Development

To start the development server, use:

```sh
npm run dev
```

This will open the application in your default browser at `http://localhost:3000`.

### Testing

To run unit tests, use:

```sh
npm run test
```

### Building

To build the application for production, use:

```sh
npm run build
```

The built files will be located in the `dist` directory.

### Previewing

To serve the built application locally, use:

```sh
npm run preview
```

This will start a local server at `http://localhost:3000`.

## Project Structure

```
.
├── .github/
│   └── workflows/
│       ├── deployment.yml
│       └── output.yml
├── .gitignore
├── index.html
├── package-lock.json
├── package.json
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   │   └── images/
│   │       └── logo.png
│   ├── components/
│   │   ├── HelpArea.css
│   │   ├── HelpArea.jsx
│   │   ├── HelpBox.css
│   │   ├── HelpBox.jsx
│   │   └── MainContent.jsx
│   │       └── MainContent.test.jsx
│   ├── index.css
│   ├── main.jsx
│   └── test/
│       └── setup.js
├── vite.config.js
└── yarn.lock
```

- **`.github/workflows/`**: Contains GitHub Actions workflows.
- **`index.html`**: The entry point for the React application.
- **`package.json`**: Project dependencies and scripts.
- **`src/`**: Source code directory containing components, assets, and tests.

## Development

The development workflow is managed by Vite. To start the development server, run `npm run dev`. This will hot-reload the application as you make changes to the source files.

## Testing

Unit tests are written using Jest and @testing-library/react. To run all tests, use `npm run test`.

## Limitations

- **GitHub Actions**: The deployment workflow is configured for a specific GitHub repository. Adjustments may be needed for other environments.
- **Local Development**: Ensure Node.js and npm are installed on your machine.

## License

This project is licensed under the [MIT License](LICENSE).