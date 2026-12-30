# Counting array inversions in Java

An inversion is a pair of positions where the earlier value is larger than the later one. For `[1, 9, 6, 4, 5]`, the answer is **5**. The 9 comes before three smaller values (6, 4, 5), and the 6 comes before two more (4, 5).

[Inversion.java](./Inversion.java) compares each pair once without modifying the array. [InversionTestDrive.java](./InversionTestDrive.java) runs the example.

## Run from source

From the repository root with a JDK installed, compile into a separate directory so the runner uses freshly built classes.

```sh
javac -d out Inversion.java InversionTestDrive.java
java -cp out InversionTestDrive
```

Expected output

```text
Number of inversions are 5
```

## Check the algorithm

Change the sample array in `Inversion.java` and recompile to try these cases.

| Input | Inversions | What it checks |
| --- | ---: | --- |
| `{1, 2, 3}` | 0 | Sorted input |
| `{3, 2, 1}` | 3 | Every pair is inverted |
| `{2, 2, 1}` | 2 | Equal values do not count |

The nested loops make exactly `n(n - 1)/2` comparisons and use constant extra space. The input is a static array, and the counter uses a 32-bit integer. A merge sort implementation with a `long` result would scale better for large arrays.
