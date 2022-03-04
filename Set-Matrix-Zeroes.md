# Set Matrix Zeroes

Given an `m x n` integer matrix `matrix`, if an element is `0`, set its entire row and column to `0`'s.

You must do it `in place`.


<pre><b>Example 1:</b></pre>


![](https://assets.leetcode.com/uploads/2020/08/17/mat1.jpg)

<pre>
<b>Input:</b> matrix = [[1,1,1],[1,0,1],[1,1,1]]

<b>Output:</b> [[1,0,1],[0,0,0],[1,0,1]]
</pre>

<pre><b>Example 2:</b></pre>


![](https://assets.leetcode.com/uploads/2020/08/17/mat2.jpg)
<pre>
<b>Input:</b> matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]

<b>Output:</b> [[0,0,0,0],[0,4,5,0],[0,3,1,0]]
</pre>
 
**Constraints:**

`m == matrix.length`<br/>
`n == matrix[0].length`<br/>
`1 <= m, n <= 200`<br/>
<code>-2<sup>31</sup> <= matrix[i][j] <= 2<sup>31 - 1</sup></code>

## Solutions:
