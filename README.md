# Denver Retail Food License Automation

**Beginner-Friendly User Documentation**

---

## 1. Overview (What This Tool Does)

This automation tool logs into the **City of Denver Accela ePermit system** and helps you manage **Retail Food License applications**.

Using a simple menu, it allows you to:

1. Collect all **Pending Retail Food Licenses**
2. Save them into an **Excel spreadsheet**
3. Enrich licenses with **contact information**
4. Remove licenses that are **no longer pending**
5. Use **AI (Gemini)** to identify and separate **large corporate chains** from small/local businesses (Optional)

You do **not** need to understand or edit the code to use this tool.

---

## 2. What You Need Before Running the Script

### 2.1 Required Software

You must have **Node.js (LTS version)** installed on your computer.

* Watch this video for step-by-step installation instructions: [https://www.youtube.com/watch?v=8FjrJ51fyqo](https://www.youtube.com/watch?v=8FjrJ51fyqo)
* Restart your computer after installing

---

### 2.2 Project Folder Setup

Your first step is to **unzip the project folder** and save it on your Desktop or any folder you prefer. Make sure the folder structure looks like this:

```
denver-license-scraper/
 ├─ scraper.js
 ├─ .env              (optional – only needed for Option 4)
```

Additional files will be created automatically when the script runs.

---

### 2.3 Install Required Packages (One-Time Setup)

Open **Command Prompt (Windows)**
Navigate into the project folder, then run:

```
npm install puppeteer exceljs
```

This only needs to be done once. You can watch my video tutorial to see step-by-step instructions for installing the libraries: [https://www.loom.com/share/654824e80268451195615397db7f096a](https://www.loom.com/share/654824e80268451195615397db7f096a)

---

## 3. Account Registration (IMPORTANT)

Before using this script, you need to have an account on the Denver Accela website. If you have not created an account yet, please register at [https://aca-prod.accela.com/DENVER/CommunityView/account/new](https://aca-prod.accela.com/DENVER/CommunityView/account/new). If you already have an account, you can ignore this step.

---

## 4. Editing the Maximum Pages to Scrape

Before running the script, you can set how many pages the scraper will process:

1. Open **Notepad** (or any text editor).
2. Open the file `scraper.js`.
3. Find the line that says:

```javascript
// Configuration
const MAX_PAGES = 200; // Limit scraping to this many pages (0 for no limitation)
```

4. Change the number `200` to the number of pages you want the scraper to process.

   * Use `0` if you want it to scrape **all available pages**.
5. Save the file.

You can also watch my video tutorial for a step-by-step visual guide on using `scraper.js`: [https://www.loom.com/share/f06cc0c9199f4ae3b7d9e49784b60005](https://www.loom.com/share/f06cc0c9199f4ae3b7d9e49784b60005)

## 5. Starting the Script

From the project folder, run the script by opening your terminal or command prompt and typing:

```
node scraper.js
```

You can also watch my video tutorial for a step-by-step demonstration of how to run the script here: [https://www.loom.com/share/b549446b410c4405ac60afc82056abd3](https://www.loom.com/share/b549446b410c4405ac60afc82056abd3)

---

## 5. Login Requirement (Important)

This script **cannot log in automatically**.

### First-Time Login Behavior:

* When you run the script for the first time, it will automatically open a browser and navigate to the login page.
* You must manually enter your login credentials and click the login button, which will redirect you to the dashboard.
* After completing the login in the browser, return to the command prompt and press **Enter** so the system recognizes that you have successfully logged in.
* The browser will then close automatically.

I have also created a video tutorial demonstrating this process, which you can watch here: [https://www.loom.com/share/b549446b410c4405ac60afc82056abd3](https://www.loom.com/share/b549446b410c4405ac60afc82056abd3), so you can follow along step by step.

The script saves your login session so you **do not need to log in again** unless the session expires.

### File Created:

```
session_cookies.json
```

---

## 5. Main Menu Options

After startup, you will see this menu:

```
DENVER RETAIL FOOD LICENSE AUTOMATION

1. Scrape Pending Licenses
2. Enrich Contacts
3. Check & Clean Status
4. Deep-Search: Small Scope Filter
5. Exit
```

Type a number (1–5) and press **Enter**.

---

## 6. Option 1 – Scrape Pending Licenses (START HERE)

### What This Does

* Opens the Denver ePermit search page
* Selects **Retail Food License**
* Scrapes **only licenses with status = “Pending”**
* Saves results to Excel
* Skips duplicates automatically

### Output File

```
Denver_Pending_Retail_Food_Licenses.xlsx
```

### Excel Columns Created

* License Number
* Company Name
* Address
* Status

You can safely run this option multiple times.
New licenses will be appended; existing ones are ignored.

---

## 7. Option 2 – Enrich Contacts

### What This Does

For each license in the Excel file that does not already have contact info:

* Opens the license record
* Expands **More Details**
* Opens **Related Contacts**
* Extracts:

  * Contact Name
  * Phone Number
  * Email Address

### Excel Columns Added

* Contact Name
* Phone Number
* Email Address

Rows that already contain contact data are skipped automatically.

---

## 8. Option 3 – Check & Clean Status

### What This Does

* Re-checks each license online
* If the license status is **no longer “Pending”**:

  * The row is removed from Excel
  * A message is printed to the console

This keeps your Excel file up to date and prevents follow-up on closed or approved licenses.

---

## 9. Option 4 – Deep-Search: Small Scope Filter (AI) (Optional)

This step is optional. You can choose to skip it and rely on manual verification if you prefer.

⚠ **Requires a Gemini API Key**

### Setup

To create the Gemini API key and set up billing, you must first watch the first video, then watch the second video:

* First, watch how to create the Gemini API key and set up billing: [https://www.youtube.com/watch?v=vNceRnJuCX0](https://www.youtube.com/watch?v=vNceRnJuCX0)
* Next, watch how to edit the `.env` file using Notepad and insert the Gemini API key: [https://www.loom.com/share/a09cdf9f092c47c49e58cf9c9da586a5](https://www.loom.com/share/a09cdf9f092c47c49e58cf9c9da586a5)

Edit `.env` file in the project folder with:

```
GEMINI_API_KEY=your_api_key_here
```

---

### What This Does

Uses AI to help determine whether a business is:

* **Small / Local Scope**
* **Large Corporate Chain**

### Decision Rules (Strict)

* Single-location franchise → **Small Scope**
* City concessions (parks, golf courses) → **Small Scope**
* Shared names alone do NOT indicate corporate ownership
* The Denver address must be explicitly linked to a corporate website to be considered large

---

### Results

* Small/local businesses remain in the main worksheet
* Large corporate chains are moved to a separate worksheet:

  ```
  Large Scope Chains
  ```

### New Column Added

* Small Scope Explanation (1 sentence)

The script intentionally waits between requests to respect AI rate limits.

---

## 10. Files Created by the Script

| File                                     | Purpose              |
| ---------------------------------------- | -------------------- |
| session_cookies.json                     | Stores login session |
| Denver_Pending_Retail_Food_Licenses.xlsx | Main output file     |
|                                          |                      |

---

## 11. Recommended Workflow

For best results, use the tool in this order:

1. Option 1 – Scrape Pending Licenses
2. Option 2 – Enrich Contacts
3. Option 3 – Check & Clean Status
4. Option 4 – Small Scope Filter (optional)

---

## 12. Common Issues & Notes

* If the script asks you to log in again, the session expired — just log in again.
* Close Excel before running the script to avoid file lock errors.
* Option 4 will not run without a valid Gemini API key.
* You never need to edit the code to operate this tool, except for the MAX_PAGES setting if you want to change the number of pages the scraper processes.

---

## 13. End of Document

---
