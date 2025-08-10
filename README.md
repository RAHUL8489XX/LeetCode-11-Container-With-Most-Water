# LeetCode-11-Container-With-Most-Water

## 🚀 Problem Statement  
You are given an array `height[]` of non-negative integers. Each element represents a vertical line on the x-axis. The task is to find two lines that, together with the x-axis, form a container that holds the **maximum amount of water**.  
🔗 [Problem Link](https://leetcode.com/problems/container-with-most-water/)

---

## 🧠 Approach: Two-Pointer Technique  
We use a two-pointer strategy to optimize the search:

- Start with `left = 0` and `right = len(height) - 1`  
- Calculate area between the two lines  
- Move the pointer pointing to the shorter line inward  
- Repeat until `left < right` is false  

This ensures we explore all potential maximum areas in linear time.

---

## 🧾 Code (Python)

```python
class Solution(object):
    def maxArea(self, height):
        left, right = 0, len(height) - 1
        max_area = 0

        while left < right:
            h = min(height[left], height[right])
            w = right - left
            max_area = max(max_area, h * w)

            if height[left] < height[right]:
                left += 1
            else:
                right -= 1

        return max_area
