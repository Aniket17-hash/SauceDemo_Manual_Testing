# SauceDemo Manual Testing Project

## Overview
Beginner-level manual / black-box testing practice project for https://www.saucedemo.com/.

- **Recorded environment:** Google Chrome, Windows 11
- **Test cases:** 30
- **Scope:** Login, validation, browser navigation, logout/access control, product sorting and cart interaction.

## Execution summary

| Result | Count |
|---|---:|
| PASS | 22 |
| FAIL | 5 |
| INCONCLUSIVE | 2 |
| Resolved observation (TC18) | 1 |
| Not executed | 0 |
| **Total** | **30** |

TC13 and TC16 are marked FAIL against expected behaviours not confirmed as formal requirements; they are not confirmed defects. TC20–TC21 remain inconclusive.

## Potential defect: DEF-001
**Title:** Alternative product sorting options may not be applied.  
**Related test cases:** TC27, TC28, TC29  
**Status:** Open / provisional  
**Severity / priority:** Medium / High (provisional)

The tester reported that Name (Z to A), Price (low to high), and Price (high to low) did not change the selected sort value or product order. The Evidence folder contains the tester-supplied Incognito recording and four screenshots.

**Evidence limitation:** The recording shows alternative options highlighted while the active field continues to display Name (A to Z). Highlighting may only indicate focus/hover. It does not conclusively prove that the option was committed. Confirm by committing an option using a mouse click or Enter, closing the dropdown, and verifying the active label and product order.

## Repository structure
```text
SauceDemo-Manual-Testing/
├── README.md
├── Documentation/
│   ├── SauceDemo_Final_Manual_Testing_Documentation.xlsx
│   └── SauceDemo_Final_Test_Plan_and_Reports.docx
└── Evidence/
    ├── DEF-001_Sorting_Dropdown_Incognito_Recording.mp4
    ├── Sorting_Dropdown_Screenshot_01.webp
    ├── Sorting_Dropdown_Screenshot_02.webp
    ├── Sorting_Dropdown_Screenshot_03.webp
    ├── Sorting_Dropdown_Screenshot_04.webp
    └── README.txt
```

## Skills practised
Test case design, positive/negative testing, input validation, expected-versus-actual comparison, execution tracking, defect/observation reporting and test closure.

## Evidence integrity
Test outcomes are based on tester-reported observations. Supplied screenshots and recording are included as received. No test evidence has been fabricated. This is a practice portfolio project.
