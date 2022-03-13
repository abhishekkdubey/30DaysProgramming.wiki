# Kadane's Algorithm(Maximum Subarray)

Given an integer array `nums`, find the contiguous `subarray` (containing at least one number) which has the largest `sum` and return its `sum`.

A `subarray` is a contiguous part of an array.
 
<pre><b>Example 1:</b>
<b>Input:</b> nums = [-2,1,-3,4,-1,2,1,-5,4]
<b>Output:</b>  6
<b>Explanation:</b>  [4,-1,2,1] has the largest sum = 6.
</pre>

<pre><b>Example 2:</b>
<b>Input:</b> nums= [1]
<b>Output:</b> 1
</pre>

<pre><b>Example 3:</b>
<b>Input:</b> nums = [5,4,-1,7,8]
<b>Output:</b> 23
</pre>
 
**Constraints:**

<code>1 <= nums.length <= 10<sup>5</sup></code><br/>
<code>-10<sup>4</sup> <= nums[i] <= 10<sup>4</sup></code>

## Solutions:

To Solve this Algorithm, We need to look for the sum in continuation and at the same time look for maximum sum

So, for that, I have taken two variable one for storing `absolute sum` and another for storing `maximum sum`

Loop through the number array and check if `current` is greater or sum of `absolute + current` is greater than store in absolute sum.

This will help for in case `-ve` number is available in start of `number array`

Mean also look for maximum in every iteration.

```Kotlin
    fun maxSubArray(nums: IntArray): Int {
        var absSum = nums[0]
        var maxSum = nums[0]

        for(i in 1..nums.lastIndex){
            absSum = maxOf(nums[i], nums[i]+absSum)
            maxSum= maxOf(absSum, maxSum)
        }
        return maxSum
    }
```