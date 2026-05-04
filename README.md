# IT3040 – ITPM Assignment 1 | Playwright Automation

This repository contains the automated test script for **Assignment 1 – Option 2** of the IT3040 IT Project Management module. The test automates the verification of the **image preview functionality** of the **Image Format Conversion** feature on [pixelssuite.com](https://www.pixelssuite.com/convert-to-png) using a PNG image file.

---

## What the test does

1. Opens a Chrome browser and navigates to `https://www.pixelssuite.com/convert-to-png`
2. Uploads `sample.png` (a valid PNG file) using the file upload input
3. Waits and checks whether a preview section with a visible image appears on the page
4. Records the result as **PASS** or **FAIL**
5. Takes a screenshot of the final page state
6. Saves all results to `execution_results.csv`

---

## Project structure

```
test_automation_ui/
├── image_preview_test.py   # Main Playwright test script
├── execution_results.csv   # Test results (generated after running)
├── sample.png              # Sample PNG image used for upload
├── results/                # Screenshots saved here after test run
└── README.md               # This file
```

---

## Prerequisites

Make sure the following are installed on your machine before proceeding:

- **Python 3.11 or 3.12** — [Download here](https://www.python.org/downloads/)
- **Google Chrome** — [Download here](https://www.google.com/chrome/)

---

## Setup instructions

### Step 1 — Save and extract the project

Save the project ZIP file to your **D: drive** and extract it so the folder path is:

```
D:\test_automation_ui\
```

### Step 2 — Open Command Prompt

Press `Win + R`, type `cmd`, and press Enter.

### Step 3 — Navigate to the project folder

```bash
cd /d D:\test_automation_ui
```

### Step 4 — Install dependencies (one-time only)

Run the following three commands one by one:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

## How to run the test

From inside `D:\test_automation_ui`, run:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

The `--slow-mo-ms 2000` option slows down browser actions by 2 seconds so you can watch each step clearly.

---

## Checking results

After the test completes:

1. Open `execution_results.csv` — it should contain one data row with these columns:

| file_type | file_path | preview_detected | status | screenshot |
|-----------|-----------|-----------------|--------|------------|
| PNG | D:\test_automation_ui\sample.png | True | PASS | D:\...\preview_pass.png |

2. Open the `results/` folder — it should contain `preview_pass.png` (a screenshot of the page after the image was uploaded and the preview appeared).

---

## Test scenario being automated

| Field | Details |
|-------|---------|
| **TC ID** | Pos_0015 |
| **Feature** | Image format conversion |
| **Input** | Upload a valid PNG image to the convert-to-png page |
| **Expected output** | The uploaded image is displayed in the preview section |
| **Type** | Positive test case |

---

## Troubleshooting

| Problem | Solution |
|---------|---------|
| `pip` not recognised | Make sure Python is added to PATH during installation |
| `playwright install` fails | Run Command Prompt as Administrator |
| Browser does not open | Ensure Google Chrome is installed |
| Test result is FAIL | The website may have changed its UI — check if a preview appears manually |
