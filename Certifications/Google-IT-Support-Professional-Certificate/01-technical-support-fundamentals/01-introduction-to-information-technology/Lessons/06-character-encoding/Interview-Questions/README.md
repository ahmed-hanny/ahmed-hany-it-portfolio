# Lesson 06 — Interview Questions

## 1. What is Character Encoding?

Character Encoding is the general process and set of rules used to represent characters and symbols as numeric data that can be stored or transmitted as bytes.

## 2. What does ASCII stand for?

ASCII stands for **American Standard Code for Information Interchange**. It is an older standard for basic English characters, digits, punctuation, and control codes.

## 3. Does standard ASCII use 8 bits?

No. Standard ASCII uses **7 bits**, which define 128 values from 0 to 127. An ASCII value may be stored inside an 8-bit byte, but that does not change the standard's 7-bit definition.

## 4. What is Unicode?

Unicode is a universal character standard that assigns a unique numeric identifier, called a Code Point, to each character or symbol.

## 5. What is the difference between Unicode and UTF-8?

Unicode identifies a character by assigning it a Code Point. UTF-8 is an encoding form that converts that Code Point into a sequence of bytes.

## 6. What does UTF stand for?

UTF stands for **Unicode Transformation Format**. It is the name of a family of Unicode encoding forms.

## 7. How many bytes can UTF-8 use?

UTF-8 uses from **1 to 4 bytes** for a Unicode Code Point, depending on the character.

## 8. Why is UTF-8 compatible with ASCII?

The first 128 values in UTF-8 match the ASCII values. Therefore, basic English letters, digits, and punctuation keep the same byte values.

## 9. What is mojibake?

Mojibake is unintelligible text that appears when stored bytes are decoded using an encoding that does not match the encoding used to create them.

## 10. How would you troubleshoot Arabic text displayed incorrectly in Excel?

I would import the CSV using **Data → From Text/CSV**, select **65001: Unicode (UTF-8)** as the File Origin/Encoding, verify the delimiter and preview, and then load the data. I would avoid overwriting the original file while testing.

## Practice Status

**Practice status:** Completed. The learner reports answering all interview questions included in the Word study guide correctly. The answers were not independently re-marked in this chat, so this is recorded as a learner-reported result.
