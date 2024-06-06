# Welcome to the LongestCommonPrefix-LeetCode wiki!

## Longest Common Prefix

Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string "".

 

## Example 1:

Input: strs = ["flower","flow","flight"] <br>
Output: "fl"

## Example 2:

Input: strs = ["dog","racecar","car"]  <br>
Output: ""  <br>
Explanation: There is no common prefix among the input strings.
 

## Constraints:

1. 1 <= strs.length <= 200  <br>
2. 0 <= strs[i].length <= 200  <br>
3. strs[i] consists of only lowercase English letters.

## Possible solutions

1. We can solve this problem statement by comparing each index of the vector using brute force <br>
2. by using the above method, but now we will use elimination method by deducting all those substrings that are not present in other strings  


## Output

![image](https://github.com/BilalSubhani/LongestCommonPrefix-LeetCode/assets/139504369/330a4d8b-a881-4288-8666-2062bdd2e5fd)

## Run-Time

![image](https://github.com/BilalSubhani/LongestCommonPrefix-LeetCode/assets/139504369/2188e289-61d4-4f8a-9e0a-34d79f699453)
