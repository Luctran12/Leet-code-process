# LeetCode Problems & Solutions

## Table of Contents

- [2048. Next Greater Numerically Balanced Number](#2048-next-greater-numerically-balanced-number)

---

## 2048. Next Greater Numerically Balanced Number

**Difficulty:** Medium  
**Status:** Solved

### Problem Description

An integer x is numerically balanced if for every digit d in the number x, there are exactly d occurrences of that digit in x.

Given an integer n, return the smallest numerically balanced number strictly greater than n.

### Examples

**Example 1:**
```
Input: n = 1
Output: 22
Explanation: 
22 is numerically balanced since:
- The digit 2 occurs 2 times. 
It is also the smallest numerically balanced number strictly greater than 1.
```

**Example 2:**
```
Input: n = 1000
Output: 1333
Explanation: 
1333 is numerically balanced since:
- The digit 1 occurs 1 time.
- The digit 3 occurs 3 times. 
It is also the smallest numerically balanced number strictly greater than 1000.
Note that 1022 cannot be the answer because 0 appeared more than 0 times.
```

### My Solution

```go
func nextBeautifulNumber(n int) int {
    n++
    for {
        if isValid(n) {
            return n
        }
        n++
    }
    return n
}

func isValid(n int) bool {
    freq := [10]int{}
    for n > 0 {
        freq[n % 10]++
        n /= 10
    }

    for i := 0; i < 10; i++ {
        if freq[i] == 0 {
            continue
        }
        if freq[i] != i {
            return false
        }
    }
    return true
}
```

### Solution Approach

1. **Increment and Check**: Start from `n + 1` and keep incrementing until we find a valid balanced number
2. **Validation Logic**: 
   - Count frequency of each digit (0-9) in the number
   - For each digit that appears, check if its frequency equals the digit value
   - Skip digits that don't appear (frequency = 0)
3. **Return**: Return the first valid balanced number found

### Time Complexity
- **Worst Case**: O(k × log n) where k is the number of numbers checked and log n is the time to validate each number
- **Space Complexity**: O(1) - only using a fixed-size frequency array

### Notes
- The solution uses a brute-force approach by checking each number sequentially
- The validation function efficiently checks if a number is numerically balanced
- Handles edge cases like single digits and large numbers

---

*Last updated: [Current Date]*
