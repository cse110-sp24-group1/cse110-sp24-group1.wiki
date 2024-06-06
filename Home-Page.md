# Home Page

## Table of Contents
- [Features](Features)
- [Usage](Usage)
- [Development](Development)

## Features

### Note Management
- Create, edit, delete, and organize notes.
- Use Markdown for rich text formatting.

### Folder Management
- Create folders to organize notes.
- Nested folders support.

### Search Functionality
- Filter notes and folders by title using the search bar.

### Dark/Light Mode
- Toggle between dark and light themes for better accessibility.

### Accessibility
- Keyboard navigable and screen reader friendly.
- Focusable elements for better user experience.

## Usage 

### Creating a Note
1. Click the "New Note" button on the top right.
2. Enter a title and content for your note.
3. Click "Create" to save the note.

### Creating a Folder
1. Click the "New Folder" button on the top right.
2. Enter a name for your folder.
3. Click "Create" to save the folder.

### Searching Notes and Folders
- Use the search bar at the top to filter notes and folders by title.

### Dark/Light Mode
- Toggle the switch on the navigation bar to switch between dark and light modes.

### Editing a Note
1. Click on an existing note to open the edit modal.
2. Make your changes and click "Save" to update the note.

### Deleting a Note or Folder
1. Click the "×" button on a note or folder to open the confirmation modal.
2. Confirm the deletion by clicking "Yes".

## Development

### Project Structure

src/
│
├── assets/icons
│
│
├── scripts/
│   ├── data-storage.js
│   ├── global.js
│   └── home.js
│
├── styles/
│   ├── global.css
│   └── home.css
│
├── index.html
└── tasks.html

### Scripts
- **data-storage.js:** Handles data storage and retrieval.
- **global.js:** Manages global settings like theme toggling.
- **home.js:** Main script for managing notes and folders.

### CSS
- **global.css:** Styles for global elements such as the navigation bar.
- **home.css:** Styles specific to the home page elements.

### HTML
- **index.html:** The main page for the journal.
- **tasks.html:** The page for task management.

### Dependencies
- **SimpleMDE:** Markdown editor used for note creation and editing.
- **Highlight.js:** Syntax highlighting for code snippets within notes.

### Running Tests
To run tests, 
1. Clone the GitHub repository locally: 
```sh
git clone https://github.com/cse110-sp24-group1/cse110-sp24-group1.git
2. Start the live server: Ensure the live server is running and the application is accessible.
3. Run the tests: Execute the test suite using Jest.
```sh
npm test -- notes.test.js
```sh
npm test -- folders.test.js





