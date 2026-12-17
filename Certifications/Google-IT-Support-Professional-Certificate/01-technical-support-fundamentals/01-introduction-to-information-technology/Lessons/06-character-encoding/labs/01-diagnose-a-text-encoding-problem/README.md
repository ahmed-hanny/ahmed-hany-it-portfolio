# Practical Lab — Diagnose a Text-Encoding Problem

**Lesson:** 06 — Character Encoding  
**Lab type:** Supplementary guided practice; not an official Coursera lab.  
**Status:** Completed and verified in Windows using Notepad and Microsoft Excel.

## Objective

Create a CSV file containing Arabic and English text, save it using UTF-8, identify an encoding mismatch in Excel, and verify that selecting the correct encoding restores the Arabic text.

## Environment

- Windows PC
- Notepad — create and save the CSV file
- Microsoft Excel — import the CSV and compare encoding choices

## Test Data

Create a file named `encoding_test.csv` with this content:

```csv
Name,Department,Country,Status
Ahmed,IT Support,Egypt,Active
محمود,الدعم الفني,مصر,نشط
Sara,Human Resources,United Kingdom,Active
نور,الموارد البشرية,الإمارات,نشط
يوسف,Network Engineer,السعودية,قيد التدريب
```

## Procedure and Actual Results

### 1. Create and Save the CSV

- Paste the sample data into Notepad.
- Select **File → Save As**.
- Save the file as `encoding_test.csv`.
- Set **Save as type** to **All files**.
- Select **UTF-8** in the Encoding field and save.

**Observed:** The file was saved successfully using UTF-8.

### 2. Open the CSV Directly in Excel

Open the saved CSV directly in Excel and inspect the data.

**Observed:** English text appeared correctly, but Arabic text appeared as unreadable characters.

### 3. Import the CSV Using UTF-8

- Open a new blank workbook in Excel.
- Select **Data → From Text/CSV**.
- Choose `encoding_test.csv`.
- Set **File Origin / Encoding** to **65001: Unicode (UTF-8)**.
- Confirm that the delimiter is **Comma**.
- Review the preview before loading.

**Observed:** Arabic and English text both appeared correctly in the preview. After selecting **Load**, the data appeared correctly in the worksheet and the columns were separated.

### 4. Compare with an Incorrect Encoding

Repeat the import without changing the source file, but select:

**1252: Western European (Windows)**

Inspect the preview only; do not load or overwrite the original file.

**Observed:** The Arabic text appeared corrupted again. The English text remained readable.

## Troubleshooting Analysis

The CSV was saved using UTF-8, but Excel's direct-open path interpreted its bytes using a different encoding. This mismatch caused mojibake.

Selecting **65001: Unicode (UTF-8)** told Excel how to interpret the stored bytes, so the Arabic text displayed correctly.

Selecting **1252: Western European (Windows)** interpreted the Arabic UTF-8 bytes using a different character mapping, so the Arabic text became unreadable again.

The source file was not necessarily damaged; the problem was the way the application decoded the bytes.

## Verification Summary

| Test | Actual result |
|---|---|
| Save from Notepad as UTF-8 | Saved successfully |
| Open directly in Excel | English correct; Arabic corrupted |
| Import using 65001: Unicode (UTF-8) | Arabic and English correct; Load successful |
| Import using 1252: Western European (Windows) | Arabic corrupted again in the preview |

**Final verification: PASS.** The encoding mismatch was reproduced and resolved by selecting UTF-8 during Excel import.

## Screenshots / Evidence

The screenshots below document the actual Excel results from this lab. Upload the two image files into the `screenshots` subfolder using the exact filenames shown here.

### Before — CSV opened directly in Excel

Arabic text appears corrupted while the English text remains readable.

![Before: Arabic text displayed incorrectly in Excel](./screenshots/01-before-encoding-fix.webp)

### After — CSV imported with UTF-8

After choosing `65001: Unicode (UTF-8)` in the import dialog, Arabic and English text display correctly.

![After: Arabic and English text displayed correctly in Excel](./screenshots/02-after-encoding-fix.webp)

## Lessons Learned

1. The encoding used to read a text file must match the encoding used to create it.
2. Unicode assigns Code Points; UTF-8 determines how those Code Points are stored as bytes.
3. Standard ASCII uses 7 bits, while UTF-8 uses 1–4 bytes per Code Point.
4. UTF-8 is compatible with the first 128 ASCII values, so basic English text can remain readable even when Arabic is corrupted.
5. When text appears corrupted, verify the save and import encodings before assuming the file itself is damaged.

## Execution and Evidence Notes

This lab was executed on the learner's Windows environment using Notepad and Microsoft Excel. The learner confirmed the successful UTF-8 import, the corrupted direct-open result, and the comparison using Windows-1252. No production or original business data was modified. The encoding-mismatch comparison was inspected in the import preview and was not loaded over the original file.
