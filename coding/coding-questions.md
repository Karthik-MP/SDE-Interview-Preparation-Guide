# Coding & Algorithm Interview Questions & Answers

---

### Q1: Find First and Last Position of Element in Sorted Array

- **Category**: Data Structures & Algorithms / Binary Search (LeetCode 34)
- **Difficulty**: Medium
- **Expected Time Complexity**: `O(log n)`
- **Expected Space Complexity**: `O(1)`

#### Problem Statement

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

If `target` is not found in the array, return `[-1, -1]`.

#### Examples

- **Example 1**:
  - **Input**: `nums = [5,7,7,8,8,10]`, `target = 8`
  - **Output**: `[3, 4]`

- **Example 2**:
  - **Input**: `nums = [5,7,7,8,8,10]`, `target = 6`
  - **Output**: `[-1, -1]`

- **Example 3**:
  - **Input**: `nums = []`, `target = 0`
  - **Output**: `[-1, -1]`

---

#### Solution Approach: Modified Binary Search

Since the array is sorted and an `O(log n)` time complexity is required, linear scanning `O(n)` is insufficient. We run two separate Binary Search operations:

1. **Find First Position**:
   - Perform binary search. When `nums[mid] == target`, save `mid` as a potential boundary index, but continue searching in the **left half** (`right = mid - 1`) to check if an earlier occurrence exists.

2. **Find Last Position**:
   - Perform binary search. When `nums[mid] == target`, save `mid` as a potential boundary index, but continue searching in the **right half** (`left = mid + 1`) to check if a later occurrence exists.

---

#### Java Implementation

```java
public class Solution {
    public int[] searchRange(int[] nums, int target) {
        int[] result = new int[]{-1, -1};
        if (nums == null || nums.length == 0) {
            return result;
        }

        result[0] = findBound(nums, target, true);  // Find first position
        if (result[0] != -1) {
            result[1] = findBound(nums, target, false); // Find last position
        }

        return result;
    }

    private int findBound(int[] nums, int target, boolean isFirst) {
        int left = 0;
        int right = nums.length - 1;
        int bound = -1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                bound = mid;
                if (isFirst) {
                    right = mid - 1; // Keep searching left for first index
                } else {
                    left = mid + 1;  // Keep searching right for last index
                }
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return bound;
    }
}
```

---

#### Complexity Analysis

- **Time Complexity**: **`O(log n)`** — Performs two binary searches over an array of length `n`, taking `2 * log2(n)` operations.
- **Space Complexity**: **`O(1)`** — Uses constant extra space for pointers and variables.

---

### Q2: Write a Java 8 program to find duplicate elements from a list.

- **Category**: Coding / Java 8 Streams
- **Difficulty**: Basic
- **Expected Time Complexity**: `O(N)`

#### Problem Statement

Given a `List<Integer>`, use Java 8 Streams to identify and return all duplicate elements.

#### Examples

- **Input**: `[10, 15, 8, 49, 25, 98, 98, 32, 15]`
- **Output**: `[15, 98]`

---

#### Solution Approach

We can use `Collections.frequency` or a `HashSet`. The most efficient Stream-based approach uses a `Set` to track elements we've seen so far. The `Set.add()` method returns `false` if the element is already present in the set.

#### Java Implementation

```java
import java.util.*;
import java.util.stream.Collectors;

public class DuplicateFinder {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(10, 15, 8, 49, 25, 98, 98, 32, 15);
        
        Set<Integer> seen = new HashSet<>();
        
        List<Integer> duplicates = numbers.stream()
                .filter(n -> !seen.add(n)) // .add() returns false if already present
                .collect(Collectors.toList());
                
        System.out.println("Duplicate elements: " + duplicates);
    }
}
```

> **Alternative Approach using `Collectors.groupingBy`**:
> ```java
> List<Integer> duplicates = numbers.stream()
>         .collect(Collectors.groupingBy(n -> n, Collectors.counting()))
>         .entrySet().stream()
>         .filter(entry -> entry.getValue() > 1)
>         .map(Map.Entry::getKey)
>         .collect(Collectors.toList());
> ```
> *Note: The `HashSet` approach is faster and more memory-efficient since it requires only a single pass and avoids grouping map overhead.*
