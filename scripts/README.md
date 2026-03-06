# JavaScript Documentation

This folder contains JavaScript files powering the interactive features of the project:

1. **CyberArk Quiz Application** (`cyberark.js`)
2. **WIM Calculator** (`wincalc.js`)

---

## 1. Quiz Application (`cyberark.js`)

### Overview
An interactive quiz engine that loads questions from a JSON file, randomizes order, tracks answers, supports multiple correct answers, and calculates pass/fail results.

### Key Features
- Fetches questions from `/data/questions.json` (semicolon-delimited fields for answers)
- Normalizes data into `{question, answers[], correctIndices[], isMultiple}`
- Shuffles questions and answers independently
- Tracks:
  - **User answers**
  - **Flagged questions** (skipped from grading but available in review)
- Results view:
  - Pass/fail calculation (default threshold: **80%**)
  - Counts of correct, incorrect, and answered questions
- Review mode:
  - Shows flagged/answered questions
  - Marks correct/incorrect answers with visual indicators

### Utilities
- DOM helpers (`$`, `show`, `hide`)
- Randomization (`shuffleArray`)
- Deep clone via `JSON.stringify`/`parse`

---

## 2. WIM Calculator (`wincalc.js`)

### Overview
The **Weekly Individual Measurement Calculator** computes an employee's **office attendance and compliance** for a given week, based on actual entry/exit times, local holidays, and vacation days. Designed for **Portugal**.

### Key Features

#### Input
- **Week selection**: Pick any date to load its Monday–Friday range
- **Automatic holiday detection**: Fetches Portuguese holidays via [Nager.Date API](https://date.nager.at/)
- **Manual vacation selection**: Mark individual days as vacation
- **Work hours entry**: Specify daily entry/exit times (07:00–19:00 window)
  - Hours outside window are ignored
  - 1-hour lunch break auto-deducted for days > 4h

#### Processing
- Fetches and filters holidays (national weekday holidays only)
- Blocks entry fields for holidays
- Disables vacation checkbox on holidays
- Calculates:
  - Total valid office hours
  - Days present in office
  - Vacation days
  - Available workdays

#### Compliance Evaluation
Compares total hours against required thresholds:

| Requirement | Non-Compliant (Red) | Warning (Yellow) | Compliant (Green) |
|-------------|---------------------|------------------|-------------------|
| **2 days / 16h** | <16h | ≥16h & <18h | ≥18h |
| **3 days / 24h** | <24h | ≥24h & <27h | ≥27h |

#### Visual Indicators
- Holiday rows: orange background
- Vacation rows: blue background
- Compliance colors: red, yellow, green per rule
- Week range with ISO week number

### Utilities
- `contarDiasDeSemana()` – counts weekdays in a month
- `monthNames[]` – Portuguese month names

---

## Requirements

- Runs in any modern browser (no external libraries needed)
- Requires internet access for **holiday API** (WIM Calculator)

---

## Usage

1. Open the HTML page including the desired script
2. Ensure elements with expected IDs exist in the HTML
3. For the quiz: Place `questions.json` in `/data/`
4. For WIM Calculator: Select a date, input attendance, view compliance
