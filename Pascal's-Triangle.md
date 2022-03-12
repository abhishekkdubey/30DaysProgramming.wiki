# Pascal's Triangle


Given an integer `numRows`, return the first numRows of Pascal's triangle.

In **Pascal's triangle**, each number is the sum of the two numbers directly above it as shown:

![](https://upload.wikimedia.org/wikipedia/commons/0/0d/PascalTriangleAnimated2.gif)



<pre><b>Example 1:</b></pre>
<pre>
<b>Input:</b> numRows = 5

<b>Output:</b> [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
</pre>

<pre><b>Example 2:</b></pre>
<pre>
<b>Input:</b> numRows = 1
<b>Output:</b> [[1]]
</pre>

**Constraints:**<br/>
`1 <= numRows <= 30`<br/> 

## Solutions

To Generate Pascals Triangle,
We have to head to the approach for getting the previous row value to generate next row.

And we know the base case for first row will be always [[1]]

So to generate the nest row's first and last element, We need to just add the previous row's index 0's value

For rest all value which comes in between(2nd position value to 2nd last value) for row will be sum of previous row's sum of pair like (0, 1) index sum for current index 1, (1, 2) index sum for current index 2 as so on
     
Let's jump to the solution.
     

```Kotlin
    fun generate(numRows: Int): List<List<Int>> {


        //Taken a result List
        val result = ArrayList<List<Int>>()

        //add the first row value
        result.add(listOf(1))

        //start a loop from 2nd row to last row, as first row has been added in previous line
        for (i in 2 .. numRows) {
            //Grab the last row which will be required for generating current row i
            val last = result.last()

            //Created a new row
            val list = mutableListOf<Int>()
            //Store first value of current row 
            list.add(last[0])
            //Generate the 2nd value to 2nd last value of current row.
            for (j in 1..last.lastIndex) {
                list.add(last[j - 1] + last[j])
            }
            //Store last value of current row 
            list.add(last[0])
            result.add(list)
        }

        return result
    }
```