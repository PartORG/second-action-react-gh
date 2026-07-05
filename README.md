# Second Action React GH

A learning project focused on GitHub Actions, specifically tailored for a React application using Vite as the build tool and Vitest for testing components and utilities.

[![JavaScript](https://img.shields.io/badge/javascript-%23311B97.svg?style=for-the-badge&logo=javascript&logoColor=%23FFD700)] [![React](https://img.shields.io/badge/react-61DAFB.svg?style=for-the-badge&logo=react&logoColor=white)] [![Vite](https://img.shields.io/badge/vite-%23646cff.svg?style=for-the-badge&logo=vitejs&logoColor=white)] [![License](https://img.shields.io/github/license/PartORG/second-action-react-gh?style=for-the-badge)] [![GitHub Actions](https://img.shields.io/github/actions/workflow/status/PartORG/second-action-react-gh/deployment.yml?branch=main&style=for-the-badge)] [![GitHub Actions](https://img.shields.io/github/actions/workflow/status/PartORG/second-action-react-gh/output.yml?branch=main&style=for-the-badge)]

## Introduction

Welcome to Second Action React GH! This repository is a learning project focused on GitHub Actions, specifically tailored for a React application using Vite as the build tool and Vitest for testing components and utilities. The primary language used is JavaScript, with dependencies on React and ReactDOM.

The project includes scripts for development, building, previewing, and testing the application. It demonstrates how to set up a React application with GitHub Actions workflows for deployment and output generation.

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

### GitHub Actions Workflows for Deployment and Output Generation

This project includes two GitHub Actions workflows: `deployment.yml` and `output.yml`. The `deployment.yml` workflow is responsible for deploying the application, while the `output.yml` workflow generates output based on certain conditions.

### React Application with Vite as the Build Tool

The project uses Vite as its build tool to create a modern React application. Vite provides a fast development server and efficient build process, making it an excellent choice for modern web applications.

### Testing Setup Using Vitest and React Testing Library

This project includes a testing setup using Vitest and React Testing Library. Vitest is a lightweight test runner that can run tests in parallel, while React Testing Library helps to write more accessible and maintainable tests by focusing on the user's perspective.

## How It Works

The project follows a typical React application workflow:

1. **Development**: Run `npm run dev` to start the development server.
2. **Building**: Run `npm run build` to create a production-ready build of the application.
3. **Previewing**: Run `npm run preview` to serve the built application for preview.
4. **Testing**: Run `npm run test` to execute the tests.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| React      | JavaScript library for building user interfaces |
| ReactDOM   | Library for rendering React components in the browser |
| Vite       | Build tool that provides a fast development server and efficient build process |
| Vitest     | Test runner that can run tests in parallel |
| React Testing Library | Library for writing more accessible and maintainable tests by focusing on the user's perspective |

## Requirements

- Node.js (>= 14.0.0)
- npm (>= 6.0.0)

## Installation

To install the project dependencies, run:

```sh
npm install
```

## Configuration

The project does not require any specific configuration files or environment variables.

## Quick Start

To get started with the project, follow these steps:

1. Clone the repository:
   ```sh
   git clone https://github.com/PartORG/second-action-react-gh.git
   cd second-action-react-gh
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Start the development server:
   ```sh
   npm run dev
   ```

## Usage

To use the project, you can run the following commands:

- **Development**: `npm run dev`
- **Building**: `npm run build`
- **Previewing**: `npm run preview`
- **Testing**: `npm run test`

## Project Structure

```
.
├── .github
│   └── workflows
│       ├── deployment.yml
│       └── output.yml
├── .gitignore
├── index.html
├── package-lock.json
├── package.json
├── public
│   └── vite.svg
├── src
│   ├── assets
│   │   └── images
│   │       └── logo.png
│   ├── components
│   │   ├── HelpArea.css
│   │   ├── HelpArea.jsx
│   │   ├── HelpBox.css
│   │   ├── HelpBox.jsx
│   │   └── MainContent.jsx
│   │       └── MainContent.test.jsx
│   ├── index.css
│   ├── main.jsx
│   └── test
│       └── setup.js
├── vite.config.js
└── yarn.lock
```

- **.github/workflows**: Contains the GitHub Actions workflows for deployment and output generation.
- **public/vite.svg**: The Vite logo used in the project.
- **src/assets/images/logo.png**: A placeholder image used in the project.
- **src/components**: Contains React components used in the application.
- **src/index.css**: Global styles for the application.
- **src/main.jsx**: The entry point of the React application.
- **src/test/setup.js**: Setup file for Vitest tests.

## Development

The development workflow is straightforward:

1. Clone the repository and navigate to the project directory.
2. Install dependencies using `npm install`.
3. Start the development server using `npm run dev`.

## Testing

To run the tests, use the following command:

```sh
npm run test
```

This will execute the tests using Vitest.

## Limitations

- The project is a learning project and may not be suitable for production use.
- GitHub Actions workflows are specific to this repository and may need adjustments for other projects.

## License

This project is licensed under the [MIT License](LICENSE).