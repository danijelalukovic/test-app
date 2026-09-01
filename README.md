# Quiz CLI

## Project Description

`quiz-cli` is a small interactive Node.js command-line quiz game designed to help users practice JavaScript, Node.js, and general programming concepts.

The application runs entirely in the terminal and uses:
- **Node.js ES modules**
- **Built-in `readline`** for interactive prompts
- **Built-in `fs/promises`** for loading quiz data
- **ANSI color helpers** for styled terminal output

The quiz workflow is:
1. Load question data from JSON
2. Let the user select a category
3. Let the user choose how many questions to answer
4. Run the quiz interactively
5. Show a final score, review answers, and explanations
6. Offer a restart option

## Key Features

- Interactive command-line quiz experience
- Category selection across:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Selectable question count before starting a quiz
- Randomized question order using Fisher–Yates shuffling
- Progress tracking during the quiz
- Score tracking and completion state management
- Answer review at the end of the quiz
- Optional explanations for questions
- Terminal-friendly prompts and confirmations
- Colored output helpers for:
  - success
  - error
  - warning
  - info
  - highlight
  - bold and dim formatting
- Restart flow after completing a quiz
- No external npm dependencies

## Requirements

- **Node.js 18+**
- A terminal that supports ANSI colors

The project uses:
- `type: "module"` in `package.json`
- Node built-in modules only

## File Structure

```text
.
├── colors.js
├── index.js
├── input.js
├── package.json
├── questions.json
└── quiz.js
```

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/danijelalukovic/test-app.git
   cd test-app
   ```

2. **Verify your Node.js version**
   ```bash
   node --version
   ```
   Ensure the version is **18.0.0 or newer**.

3. **Install dependencies**
   
   This project does not declare any external dependencies, but running install will still prepare the workspace in the standard Node.js way:
   ```bash
   npm install
   ```

4. **Review the quiz data**
   
   The quiz questions are stored in `questions.json` at the repository root.

## How to Run the Project

### Start the quiz application

Using the npm script:
```bash
npm start
```

Or directly with Node:
```bash
node index.js
```

### Run the test suite

The project includes a test script configured for Node’s built-in test runner:
```bash
npm test
```

## Quiz Data Format

The quiz data is stored in `questions.json` and is organized by category.

### Structure

```json
{
  "categories": {
    "javascript": {
      "name": "JavaScript Basics",
      "questions": [
        {
          "question": "Question text",
          "options": ["A", "B", "C", "D"],
          "answer": 0,
          "explanation": "Optional explanation"
        }
      ]
    }
  }
}
```

### Notes

- `categories` is a map of category keys
- Each category contains:
  - `name`: the display name shown in the UI
  - `questions`: an array of question objects
- Each question includes:
  - `question`: the question text
  - `options`: an array of answer choices
  - `answer`: the zero-based index of the correct option
  - `explanation`: optional text shown in the review section

## Known Issues / Path Assumptions

There are two important path mismatches in the current codebase:

1. **Imports reference a non-existent `src/` directory**
   - `index.js` imports from:
     - `./src/input.js`
     - `./src/quiz.js`
     - `./src/colors.js`
   - However, the repository currently places these files at the root:
     - `input.js`
     - `quiz.js`
     - `colors.js`

2. **Questions are loaded from `data/questions.json`**
   - The entrypoint expects:
     - `data/questions.json`
   - The actual file present in the repository is:
     - `questions.json` at the root

### Recommended fix

To make the application run correctly, either:
- update the imports and data path in `index.js` to match the current file layout, or
- move the source files into a `src/` directory and place `questions.json` inside a `data/` directory.

Example of the current expected-vs-actual mismatch:

- Expected by code:
  - `src/input.js`
  - `src/quiz.js`
  - `src/colors.js`
  - `data/questions.json`
- Present in repo:
  - `input.js`
  - `quiz.js`
  - `colors.js`
  - `questions.json`

## License

This project is licensed under the **MIT License** as declared in `package.json`.
