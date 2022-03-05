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

To Solve this problem we need to take 2 array 1st for storing row contains 0's and another for column.  
![](https://github.com/abhishekkdubey/30DaysProgramming/blob/main/matrix_01.png)

You can find out the code in Kotlin for O(n) complexity

```Kotlin
 fun setMatrixZeros(matrix: Array<IntArray>): Array<IntArray> {

        var isFirstRowZero = false
        var isFirstColumnZero = false


        //Check if first row contains zero
        for (i in 0..matrix.lastIndex) {
            if (matrix[i][0] == 0) {
                isFirstRowZero = true
            }
        }
        //Check if first column contains zero
        for (j in 0..matrix[0].lastIndex) {
            if (matrix[0][j] == 0) {
                isFirstColumnZero = true
            }
        }


        //Look for the matrix starting from
        for (i in 1..matrix.lastIndex) {
            for (j in 1..matrix[i].lastIndex) {
                if (matrix[i][j] == 0) {
                    matrix[0][j] = 0
                    matrix[i][0] = 0

                }
            }
        }
        
        //Check for column, If any 0 found in 0th index
        // colum mark entire row as 0 
        for (i in 1..matrix.lastIndex) {
            if (matrix[i][0] == 0) {
                for (j in 1..matrix[i].lastIndex) {
                    matrix[i][j] = 0
                }
            }
        }

        //Check for Row, If any 0 found in 0th index
        //row mark entire column as 0 
        for (j in 1..matrix[0].lastIndex) {
            if (matrix[0][j] == 0) {
                for (i in 1..matrix.lastIndex) {
                    matrix[i][j] = 0
                }
            }
        }

        //If 0th index row was 0 mark entire 1st row as zero
        if (isFirstRowZero) {
            for (j in 0..matrix[0].lastIndex) {
                matrix[0][j] = 0
            }
        }

        //If 0th index column was 0 mark entire 1st row as zero
        if (isFirstColumnZero) {
            for (i in 0..matrix.lastIndex) {
                matrix[i][0] = 0
            }
        }

        return matrix

    }

```