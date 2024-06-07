## Overview
The `data-storage.js` module is responsible for handling data storage operations in the backend of our application. It provides functions to interact with the database and perform CRUD (Create, Read, Update, Delete) operations on data.

## Architecture
Our backend structure was designed to use the `localStorage` object of web browsers to store the data users input into the program. Within the local storage, we store data in 3 arrays, `folders`, `notes`, and `tasks`. Using arrays allows for easy storage by keeping the information in a single key that is easy to access. 

### Database Schema
The data is stored in the browser's local storage in JSON format.

#### Folder
- **Attributes**:
  - `id`: Unique identifier for the folder.
  - `name`: Name of the folder.
  - `parentFolderID`: ID of the parent folder.
  - `parentFolderName`: Name of the parent folder.

#### Note
- **Attributes**:
  - `id`: Unique identifier for the note.
  - `folderID`: ID of the parent folder.
  - `title`: Title of the note.
  - `label`: Label of the note.
  - `text`: Content of the note.

#### Task
- **Attributes**:
  - `id`: Unique identifier for the task.
  - `name`: Name of the task.
  - `description`: Description of the task.
  - `check`: Boolean indicating if the task is completed.
  - `dueDate`: Due date of the task.
  - `label`: Label of the task.
  - `color`: Color associated with the task label.


## Usage

### Folder Management
The folder management functions handle creating, reading, updating, and deleting folders.

- **Functions**:
  - `getFolderByID(folderID)`: Returns a folder by its ID.
  - `getFoldersByID(folderID)`: Returns an array of folders with the specified parentFolderID.
  - `saveFolder(folder)`: Saves or updates a folder in local storage.
  - `deleteFolderByID(folderID)`: Deletes a folder and its children by ID.

### Note Management
The note management functions handle creating, reading, updating, and deleting notes.

- **Functions**:
  - `getNotesByFolderID(folderID)`: Returns an array of notes with the specified folderID.
  - `saveNote(note)`: Saves or updates a note in local storage.
  - `deleteNoteByID(noteID)`: Deletes a note by its ID.
  - `deleteNotesByFolderID(folderID)`: Deletes all notes with the specified folderID.

#### Task Management
The task management functions handle creating, reading, updating, and deleting tasks.

- **Functions**:
  - `getTaskList()`: Returns an array of tasks.
  - `saveTask(task)`: Saves or updates a task in local storage.
  - `deleteTask(taskID)`: Deletes a task by its ID.

## Security
Local storage is unsecure, do not store sensitive information in the journal or tasks.

## Testing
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