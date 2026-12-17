# Lesson 06 — Explanation: Character Encoding

## 1. Why Do We Need Character Encoding?

Computers store and process digital data as bits and bytes, while people work with letters, numbers, punctuation, and symbols. Character encoding provides the rules that represent characters as numeric data that can be stored or transmitted.

**Character Encoding** is the general term for this process and its rules. It is not one specific encoding standard. ASCII and UTF-8 are examples of character encodings.

Decimal and hexadecimal are convenient ways for people to read numeric values. The underlying stored data is represented as bits and bytes.

## 2. ASCII

**ASCII** stands for **American Standard Code for Information Interchange**.

It is an older standard that assigns numeric values to basic English letters, digits, punctuation, and control characters.

- Standard ASCII uses **7 bits**.
- Seven bits provide (2^7 = 128) possible values.
- The standard values range from **0 to 127**.
- Standard ASCII does not include Arabic letters.

| Character | ASCII decimal value |
|---|---:|
| A | 65 |
| B | 66 |
| a | 97 |

For example, the letter A has ASCII value 65. When represented inside an 8-bit byte, it is commonly shown as `01000001`.

**Important:** Storing an ASCII value inside an 8-bit byte does not mean that the standard itself uses 8 bits. Standard ASCII defines 7-bit values. Other 8-bit legacy encodings are not the same thing as standard ASCII.

## 3. Unicode

**Unicode** is a universal character standard. It assigns a unique numeric identifier called a **Code Point** to each character or symbol.

| Character | Unicode Code Point |
|---|---|
| A | `U+0041` |
| B | `U+0042` |
| م | `U+0645` |
| € | `U+20AC` |

Unicode answers: **Which Code Point identifies this character?**

A Code Point is not necessarily stored in one byte. An encoding form such as UTF-8 is used to represent the Code Point as bytes.

## 4. UTF and UTF-8

**UTF** stands for **Unicode Transformation Format**. It is the name of a family of Unicode encoding forms, including UTF-8, UTF-16, and UTF-32.

**UTF-8** is a variable-length encoding form:

- It uses from **1 to 4 bytes** for a Unicode Code Point.
- Basic English characters commonly use one byte.
- Arabic letters and many other characters require more than one byte.
- UTF-8 is compatible with ASCII for the first 128 values.

Examples:

| Character | Unicode Code Point | UTF-8 representation |
|---|---|---|
| A | `U+0041` | `41` (hex) — one byte |
| م | `U+0645` | `D9 85` (hex) — two bytes |

For A, these are different ways to display the same byte value:

- Hexadecimal: `41`
- Decimal: `65`
- Binary: `01000001`

The first 128 UTF-8 values match ASCII. This is why basic English text remains compatible.

## 5. How the Character A Reaches an Application

A simplified input-and-save path looks like this:

1. You press the A key. The keyboard sends a key signal/code to the computer.
2. The operating system interprets the key according to the keyboard layout and states such as Shift or Caps Lock.
3. The resulting character is passed to the application.
4. When the application saves the text, it uses a selected character encoding. In Unicode, A is Code Point `U+0041`.
5. With UTF-8, `U+0041` is encoded as one byte: `41` hex = `65` decimal = `01000001` binary.

The keyboard itself is not automatically saving a UTF-8 file. The encoding choice applies when an operating system or application represents, saves, or transmits text.

## 6. Mojibake: Why Text Looks Corrupted

**Mojibake** is unintelligible text produced when bytes are decoded using an encoding that does not match the one used to create them.

For example, a CSV file may be saved using UTF-8 but opened by an application that interprets the bytes as Windows-1252. The underlying bytes may still be intact; the reader is interpreting them using the wrong mapping.

In the lab:

- The CSV was saved as UTF-8 in Notepad.
- Opening it directly in Excel displayed English correctly but Arabic as unreadable characters.
- Importing it with **65001: Unicode (UTF-8)** displayed both Arabic and English correctly.
- Selecting **1252: Western European (Windows)** caused the Arabic text to appear corrupted again.

Basic English text can remain readable because the first 128 UTF-8 values are compatible with ASCII, and Windows-1252 also preserves basic English characters in that range.

A CSV file does not guarantee that every application will detect its encoding correctly. The reader may need the correct encoding selected during import.

## 7. Import a UTF-8 CSV into Excel

1. Open Excel and create a new workbook.
2. Select **Data → From Text/CSV**.
3. Choose the CSV file.
4. In the preview dialog, select **65001: Unicode (UTF-8)** under File Origin or Encoding.
5. Set the delimiter to **Comma** when the fields are comma-separated.
6. Verify that Arabic and English display correctly in the preview, then select **Load**.

## Key Takeaways

- Character Encoding is the general idea/process of representing characters in storable and transferable data.
- ASCII is a specific legacy standard; standard ASCII uses 7 bits and defines 128 values.
- Unicode assigns a Code Point to each character or symbol.
- UTF means Unicode Transformation Format.
- UTF-8 converts Unicode Code Points into 1–4 bytes.
- UTF-8 is compatible with ASCII for the first 128 values.
- Mojibake can occur when an application reads bytes with the wrong encoding.
- When diagnosing corrupted text, verify the encoding used to save and read the file before assuming the file is damaged.
