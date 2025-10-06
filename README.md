Andy Lopez-Martinez & Ibuki Hasegawa

# Number Theory: Addition

In this lab you've learned the basics of number theory as it relates to addition.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions

### 1 - How might you add more than two bits together?
To add more than two bits, multiple full adders are connected in sequence. The carry-out from one full adder becomes the carry-in of the next, forming a ripple-carry adder. This setup allows binary numbers with multiple bits to be added together correctly.


### 2 - What is the importance of the XOR gate in an adder?
The XOR gate is essential because it determines the sum bit in binary addition. Its behavior mirrors that of addition logic: the output is 1 only when the inputs differ (1 + 0 or 0 + 1). This makes it the perfect gate to compute the sum in both half and full adders.

### 3 - What is the largest number a two bit adder can handle? What happens when you go over?
A two-bit adder can represent numbers from 00 (0) to 11 (3). When adding two 2-bit numbers, the maximum sum is 110 (6 in decimal), which exceeds the 2-bit range. In that case, the extra bit becomes a carry-out, signaling an overflow beyond the adder’s capacity.
