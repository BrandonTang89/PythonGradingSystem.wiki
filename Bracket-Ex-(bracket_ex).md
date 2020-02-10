# Problem: Bracket Ex (bracket_ex)

A valid bracket sequence is defined as one that fits the following requirements.
1. An empty string "" is valid
2. If *s* is a valid sequence, "(*s*)", "[*s*]" and "{*s*}" are valid sequences
3. If *s* and *t* are valid sequences "*st*" is a valid sequence

For instance, "{()}[]" is a valid sequence while "{()]" is not.

Your task is to write a programme that will determine whether a bracket sequence is valid or not. 

## Testcases and Limits
- Time limit: 2 seconds

## Input and Output Format
The input contains only 1 line, the bracket sequence to evaluate
The output contains only 1 line, "Valid" if the bracket sequence is valid and "Invalid" if the bracket sequence is invalid.

## Sample Input and Output
### Sample Testcase 1
Sample Input
<pre>
{()}[]
</pre>
Sample Output
<pre>
Valid
</pre>

### Sample Testcase 2
Sample Input
<pre>
{()]
</pre>
Sample Output
<pre>
Invalid
</pre>

