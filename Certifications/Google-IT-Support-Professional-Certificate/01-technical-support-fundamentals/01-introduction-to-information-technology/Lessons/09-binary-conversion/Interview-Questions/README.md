# Lesson 09 — Interview Questions

## 1. How do you convert binary to decimal?

I add the place values of the bit positions containing 1 and ignore positions containing 0.

## 2. What are the place values in an 8-bit byte?

128, 64, 32, 16, 8, 4, 2, and 1.

## 3. How do you convert decimal to 8-bit binary using place values?

I select the powers of two that add up to the decimal number, write 1 in those positions, and write 0 in the remaining positions.

## 4. Why do we read remainders from bottom to top in repeated division?

The first remainder represents the least significant bit (rightmost bit), while the last remainder represents the most significant bit. Therefore, the remainders are read in reverse order.

## 5. Why can an 8-bit binary value start with zero?

A leading zero pads the value to eight bits. It preserves the required width but does not change the numeric value.

## 6. What is the relationship between ASCII decimal values and binary?

ASCII assigns numeric values to basic English characters. Those decimal codes can be represented in binary. For example, lowercase a has ASCII decimal value 97, which is 01100001 when shown as an 8-bit byte.

## 7. How do you verify a binary conversion?

I convert the result back in the opposite direction and confirm that it matches the original number.

## Practice Status

**Practice status:** Completed independently by the learner. Detailed answers were reviewed privately and were not submitted for marking in chat.
