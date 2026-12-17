# Lesson 06 — Character Encoding

**Course:** Google IT Support Professional Certificate — Course 1: Technical Support Fundamentals  
**Unit:** Unit 01 — Introduction to Information Technology  
**Status:** Explanation reviewed; supplementary CSV encoding lab completed and verified.  
**Practical activity:** Diagnose a Text-Encoding Problem — supplementary practice, not an official Coursera lab.

## Lesson Workspace

| Section | Contents |
|---|---|
| [Explanation](./Explanation/README.md) | Character encoding, ASCII, Unicode, UTF, UTF-8, code points, bytes, and mojibake |
| [Interview Questions](./Interview-Questions/README.md) | Interview-style questions with suggested answers |
| [Quiz & Knowledge Check](./Quiz-and-Knowledge-Check/README.md) | Multiple-choice review questions and answer key |
| [Practical Lab](./labs/01-diagnose-a-text-encoding-problem/README.md) | Create a UTF-8 CSV, import it into Excel, and diagnose an encoding mismatch |

## Learning Outcomes

- Explain why text needs a character-encoding system.
- Define Character Encoding as the general process/rules for representing characters as storable and transferable data.
- Explain ASCII and expand its name: American Standard Code for Information Interchange.
- State that standard ASCII uses 7 bits and defines 128 values (0–127).
- Explain that Unicode assigns a Code Point to each character or symbol.
- Expand UTF as Unicode Transformation Format.
- Explain how UTF-8 represents Unicode Code Points using 1–4 bytes.
- Describe UTF-8's compatibility with the first 128 ASCII values.
- Diagnose mojibake caused by reading UTF-8 bytes with a mismatched encoding.
- Import a UTF-8 CSV into Excel using **65001: Unicode (UTF-8)**.

## Important Distinctions

- **Character Encoding:** the general idea/process of representing characters using numeric data and bytes.
- **ASCII:** a specific older character-encoding standard for basic English characters, digits, punctuation, and control codes.
- **Unicode:** a universal character standard that assigns Code Points to characters and symbols.
- **UTF:** the family name for Unicode Transformation Formats.
- **UTF-8:** one encoding form that converts Unicode Code Points into byte sequences.

Unicode identifies a character with a Code Point; UTF-8 determines how that Code Point is represented as bytes.

## Completion Record

- Lesson explanation: reviewed and clarified through discussion.
- Practical lab: completed on Windows using Notepad and Microsoft Excel; results checked.
- Interview questions: reviewed and completed; the learner reports answering all questions in the Word guide correctly.
- Quiz: completed; all 8 answers correct (8/8, 100%), as reported by the learner.
- No system configuration was changed.

## Study Source

- [Lesson 06 in Notion](https://app.notion.com/p/436cbd8a600681319816d4dc11b763f0)
- Course 1 Word reference — Unit 01, Lesson 06.
