# Problem: Fibonacci (fibo)

The Fibonacci sequence is defined by the following recurrence relation
- f(0) = 0
- f(1) = 1
- f(n) = f(n-1) + f(n-2) [for all n >= 2]

As everyone loves the Fibonacci sequence, it is natural that Brandon wants you to help him generate this sequence. However, there is a catch, Brandon doesn't like the [ugly explicit formula](https://brilliant.org/discussions/thread/the-explicit-formula-for-fibonacci-sequence/) for f(n), thus to ensure you don't use this. Brandon requests for f(n) mod m, where n,m are positive integers.

Your task is to write a programme to compute f(n) mod m.

## Testcases and Limits
- Time limit: 2 seconds

## Input and Output Format
The input contains 2 lines.
- The first line contains 1 integer, n.
- The second line contains 1 integer, m.

The output contains only 1 line, f(n) mod m.

## Sample Input and Output
### Sample Testcase 1
Sample Input
<pre>
10
1000
</pre>
Sample Output
<pre>
55
</pre>

Explanation: The 10th Fibonacci number is 55, 55 mod 1000 = 55.
