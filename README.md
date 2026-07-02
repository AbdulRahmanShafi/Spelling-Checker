# Spelling Checker

A simple command-line spelling checker built with Python and `pyspellchecker`.

## Overview

This project reads text from the terminal, checks each word against a dictionary, and prints corrected output when a better spelling is found. It is designed as a lightweight interactive app for quick spelling checks.

## Features

- Interactive command-line interface
- Automatic spelling suggestions using `pyspellchecker`
- Displays only the words that were corrected
- Keeps unchanged words in the final output
- Exit cleanly by typing `exit`

## Requirements

- Python 3.10 or later
- `pyspellchecker`

## Installation

1. Clone or download this project.
2. Install the dependency:

```bash
pip install pyspellchecker
```

## Usage

Run the application with:

```bash
python app.py
```

Example session:

```text
Spell Checker Application
Enter text to check (or type "exit" to quit): teh quick brown fox
Corrected "teh" to "the"
Corrected Text: the quick brown fox
```

To stop the program, type:

```text
exit
```

## How It Works

- The app splits the input text into words.
- Each word is checked with `SpellChecker.correction()`.
- If a word changes, the app prints the correction message.
- The final corrected sentence is shown after processing all words.

## Project Structure

```text
app.py
README.md
```

## Notes

- The app uses `pyspellchecker`, not the separate `spellchecker` package.
- If you enter punctuation attached to a word, results may vary because the input is split by spaces only.

## License

No license has been specified for this project.
