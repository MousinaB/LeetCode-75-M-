# LeetCode-75-M

# Merge Strings Alternately

This repository contains a Python function to merge two strings alternately.

## 1. Using `zip()`

### Code
```python
def mergeword(word1, word2):
    merge = ''.join(m + n for m, n in zip(word1, word2))
    result = merge + word1[len(word2):] + word2[len(word1):]
    return result

output = mergeword('abc', 'pqr')
print(output)  # Output: apbqcr

```
## Explanation

- `zip(word1, word2)` pairs up characters from both strings.  
  For example, for `'abc'` and `'pqr'`, it forms:  
  → `('a', 'p'), ('b', 'q'), ('c', 'r')`

- `''.join(m + n for m, n in zip(word1, word2))`  
  - Here, `m + n` creates `'ap'`, `'bq'`, `'cr'`.  
  - The `join()` function combines them → `'apbqcr'`.

- `word1[len(word2):]` and `word2[len(word1):]` handle cases when one string is longer than the other. Remaining characters are added at the end.

## Time and Space Complexity

- **Time Complexity:** `O(max(len(word1), len(word2)))`  
- **Space Complexity:** `O(n)` (where `n` is the total length of the final merged string)

  
  2. Using itertools.zip_longest()
If the strings are of unequal lengths, zip_longest from itertools can handle the extra characters.

```Python

Copy code
from itertools import zip_longest

def merge_alternately(word1, word2):
    merged = ''.join(a + b if b else a for a, b in zip_longest(word1, word2, fillvalue=''))
    return merged
```
# Example
print(merge_alternately("abc", "1234"))  # Output: "a1b2c34"
3. Using a for loop
Manually iterate through both strings and merge alternately.

```Python

Copy code
def merge_alternately(word1, word2):
    merged = []
    min_len = min(len(word1), len(word2))
    for i in range(min_len):
        merged.append(word1[i])
        merged.append(word2[i])
    return ''.join(merged) + word1[min_len:] + word2[min_len:]
```
# Example
print(merge_alternately("abc", "1234"))  # Output: "a1b2c34"

