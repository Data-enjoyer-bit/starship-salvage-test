# Starship Salvage — Game QA Testing Portfolio

![Project](https://img.shields.io/badge/Project-Game%20QA-blue)
![Testing](https://img.shields.io/badge/Testing-Manual%20QA-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Project Overview

**Starship Salvage** is a small 2D browser-based arcade game created as a controlled environment for practising manual Quality Assurance (QA) testing.

The objective is to collect five crystals while avoiding asteroids before the timer expires.

This project demonstrates practical knowledge of software testing processes, including test planning, test case design, defect identification, bug reporting, test execution and documentation.

## Project Objectives

The purpose of this project is to demonstrate the ability to:

- Design structured manual test cases.
- Identify functional and gameplay defects.
- Reproduce and document software bugs.
- Classify defects by category and severity.
- Perform regression and retesting.
- Capture screenshots and other test evidence.
- Prepare professional test execution reports.

## Game Features

- 2D arcade gameplay.
- Keyboard-based player movement.
- Collectible objectives.
- Asteroid collision detection.
- Countdown timer.
- Pause and resume functionality.
- Restart functionality.
- Win and game-over states.

### Controls

| Key | Action |
|---|---|
| W / Up Arrow | Move up |
| A / Left Arrow | Move left |
| S / Down Arrow | Move down |
| D / Right Arrow | Move right |

## Testing Scope

The project focuses on the following testing areas:

| Testing Area | Description |
|---|---|
| Functional Testing | Verifying that game features work correctly |
| UI Testing | Checking interface elements and displayed information |
| Input Testing | Verifying keyboard controls |
| Game State Testing | Checking pause, restart, win and loss states |
| Timing Testing | Verifying countdown behaviour |
| Boundary Testing | Checking player movement near game boundaries |
| Regression Testing | Checking existing functionality after changes |

## Repository Structure

```text
starship-salvage-qa/
│
├── game/
│   └── index.html
│
├── 01-test-plan/
│   └── test-plan.md
│
├── 02-test-cases/
│   └── test-cases.csv
│
├── 03-bug-reports/
│   ├── README.md
│   └── bug-report-template.md
│
├── 04-test-execution/
│   └── execution-log.csv
│
├── 05-evidence/
│   └── README.md
│
├── 06-test-summary/
│   └── test-summary.md
│
└── README.md
```

## Defect Classification

Identified defects are documented using structured bug reports.

The project uses the following categories:

- **Functional:** Incorrect feature behaviour.
- **Gameplay:** Problems affecting game mechanics.
- **Input:** Keyboard or controller issues.
- **UI:** Interface and display problems.
- **Timing:** Incorrect timer behaviour.
- **State Management:** Incorrect game states or transitions.
- **Performance:** Lag, freezes or slow response.
- **Compatibility:** Issues across browsers or devices.

Defects are also classified by severity and priority.

## Testing Workflow

1. Review the game requirements and test plan.
2. Execute documented test cases.
3. Compare actual results with expected results.
4. Record PASS, FAIL, BLOCKED or NOT RUN.
5. Reproduce and document confirmed defects.
6. Capture supporting evidence.
7. Retest after fixes.
8. Perform regression testing.
9. Prepare a final test summary.

## Test Environment

The testing environment will be documented for each testing session.

- Operating System: [Add your OS]
- Browser: [Add browser and version]
- Screen Resolution: [Add resolution]
- Input Device: Keyboard
- Game Version: 1.0

## Project Status

**Current stage:** Initial QA testing and portfolio development.

Test results and defect reports will be updated as testing progresses.

All reported defects must be personally reproduced and supported by documented evidence.

## About This Project

This is an independent learning project developed to practise manual software testing and build a beginner QA portfolio.

It is not professional employment experience. Its purpose is to demonstrate practical testing knowledge, structured documentation and an understanding of the software QA lifecycle.