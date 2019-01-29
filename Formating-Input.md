(Input file should be in .txt format)

In your input file, write your input in the format of:

```
input set
expected output
input set
expected output
...
```

Example, The file:
```
3
4
1
5
3
2
```
When used with a Neural Network with two input neurons, would load 3 and 4 as inputs and use 1 as the expected output, then load 5 and 3 as inputs and use 2 as the expected output.

Due to the way batch output currently works, you must include a new line at the end of your input file. This will later be fixed.