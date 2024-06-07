# My Journal

Welcome to the One and Done My Journal project wiki! This project is a web-based journal and task management application. Here you will find all the necessary documentation to understand, set up, and contribute to this project.

## Table of Contents
- [Features](#features)
- [Getting Started](#getting-started)
- [Development](#development)
- [Contributing](#contributing)

## Features
- **Create and manage notes**
- **Organize notes into folders**
- **Search and filter notes**
- **Toggle between dark and light modes**
- **Edit notes with a Markdown editor**
- **User-friendly UI with keyboard accessibility**

## Getting Started
- To view our deployed website using this link: https://cse110-sp24-group1.github.io/cse110-sp24-group1/src/index.html.
- To view our website locally, follow these steps: 
   1. Clone the GitHub repository locally: 
      ```sh
      git clone https://github.com/cse110-sp24-group1/cse110-sp24-group1.git
   2. Start the live server: Ensure the live server is running and the application is accessible.

## Development

### Project Structure

```markdown
src/
│
├── assets/icons
│
├── scripts/
│   ├── data-storage.js
│   ├── global.js
│   ├── home.js
│   └── tasks.js
│
├── styles/
│   ├── global.css
│   ├── home.css
│   └── tasks.css
│
├── tests/
│   ├── data-schema.test.js
│   ├── folders.test.js
│   ├── notes.test.js
│   └── tasks.test.js
│ 
├── index.html
├── tasks.html
└── test-until-pages.html 
```

### Scripts
- **data-storage.js:** Handles data storage and retrieval.
- **global.js:** Manages global settings like theme toggling.
- **home.js:** Main script for managing notes and folders.
- **tasks.js:** Manages task creation and management.

### CSS
- **global.css:** Styles for global elements such as the navigation bar.
- **home.css:** Styles specific to the home page elements.
- **tasks.css:** Utility page for testing various components.

### HTML
- **index.html:** The main page for the journal.
- **tasks.html:** The page for task management.
- **test-until-pages.html:** IDK WHAT THIS IS FOR??

### Tests
- **data-schema.test.js:** Tests for data schema validation.
- **folder.test.js:** Tests for folder management functionality.
- **notes.test.js:** Tests for note management functionality.
- **tasks.test.js:** Tests for task management functionality.

### Dependencies
- **SimpleMDE:** Markdown editor used for note creation and editing.

### CI/CD Pipeline

Our project uses GitHub Actions for Continuous Integration and Deployment. The pipeline includes:

#### JSDoc

- We used JSDoc Actions to generate our [project documentation](https://cse110-sp24-group1.github.io/cse110-sp24-group1/docs/index.html) from JavaScript Comments. This ensures our documentation is always up to date with the codebase.

#### Superlinter

- We use Superlinter to ensure code quality and adherence to best practices. Superlinter runs a variety of linters (ESLint for JavaScript, stylelint for CSS, etc.) on our codebase to enforce consistent styling and catch potential errors early in the development process.

#### Jest and Puppeteer

- **Jest:** We use Jest for unit testing our JavaScript code. Jest tests are run automatically on every push to the repository, ensuring that all new code is properly tested and existing functionality is not broken.
- **Puppeteer:** For end-to-end testing, we use Puppeteer, a Node library that provides a high-level API to control Chrome or Chromium. This allows us to simulate user interactions with the application and verify that the UI behaves as expected.

To run tests locally, 
1. Clone the GitHub repository locally: 
   ```sh
   git clone https://github.com/cse110-sp24-group1/cse110-sp24-group1.git
2. Start the live server: Ensure the live server is running and the application is accessible.
3. Run the tests: Execute the test suite using Jest.
   ```sh
   npm test -- notes.test.js
   npm test -- folders.test.js
   npm test -- tasks.test.js
   ```

#### Workflow

Our GitHub Actions workflow is defined in a YAML file located in the `.github/workflows` directory of the repository. Here's an overview of the workflow steps:

1. Triggering Events: 
   - The workflow is triggered on `push` and `pull_request` events for the `main` branch.
2. Job Definitions:
   - Build and Test: FIXXX THIS !!!
      - **Setup Node:** Uses the actions/setup-node action to set up the Node.js environment.
      - **Install Dependencies:** Runs npm install to install project dependencies.
      - **Linting:** Runs `npx stylelint ***.css` to execute Superlinter.
      - **Unit Tests:** Runs `npm test` to execute Jest unit tests.
      - **End-to-End Tests:** Runs `npm run test:e2e` to execute Puppeteer tests.
3. Documentation:
   - **Generate Docs:** Runs `npm run docs` to generate JSDoc documentation.
4. Continuous Deployment:
   - **Build:** Builds the project for production.
   - **Deploy:** Deploys the build to GitHub Pages using the peaceiris/actions-gh-pages action.

## Contributing

We welcome contributions to the My Journal project! Please follow these guidelines to contribute.

### How to Contribute
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
   ```sh
   git checkout -b feature-name
3. Commit your changes.
   ```sh
   git commit -m "Description of your changes"
4. Push to your branch.
   ```sh
   git push origin feature-name
5. Open a pull request with a detailed description of your changes.

### Follow Style Guidelines
- Follow the existing code style.
- Write clear, concise commit messages.
- Ensure your code passes all tests and linting checks.
- Code style, font guidelines, style guidelines, and version control guidelines documentation can be found under `/admin/guidelines`.

### Reporting Issues
- Use the GitHub issues page to report bugs or request features.
- Provide detailed information to help us understand and resolve the issue.


