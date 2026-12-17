# Lesson 05 — Interview Questions

## 1. What is the binary number system?

Binary is a base-2 number system that uses only 0 and 1. Computers use binary representations to process and store digital information.

## 2. What is the difference between binary and decimal?

Binary uses two digits (0 and 1) and has base 2. Decimal uses ten digits (0–9) and has base 10.

## 3. What is a bit?

A bit, or binary digit, is the smallest unit of digital information. It can hold either 0 or 1.

## 4. What is a byte?

A byte is a standard group of 8 bits.

## 5. How many different patterns can 8 bits represent?

Eight bits can represent 2⁸ = 256 distinct patterns because each bit has two possible states.

## 6. What is the unsigned value range of one byte?

The range is 0 through 255, inclusive. There are 256 possible values, and counting starts at zero.

## 7. How do you convert a binary number to decimal?

Align each bit with its positional weight and add the weights where the bit is 1. Ignore weights where the bit is 0.

## 8. How do you convert 72 decimal to 8-bit binary?

72 is 64 + 8. Place 1 under the 64 and 8 weights and 0 under the others: `01001000`.

## 9. How is the text “Hi” represented using the lesson’s ASCII examples?

H has decimal value 72 and binary `01001000`. The letter i has decimal value 105 and binary `01101001`. Together: `01001000 01101001`.

## 10. Why is bit order important when converting numbers?

Each bit position has a different weight. A 1 placed in the wrong position changes the total value. For example, `01001000` is 72, while `00010010` is 18.
