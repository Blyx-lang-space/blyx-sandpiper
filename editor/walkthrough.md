## Schedule redelivery after a lease expires

Returns [ready, ticks to eligibility, retry delay]. Delay begins when the lease expires. The queue host owns acknowledgement and delivery. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `sandpiper-demo.blyx`.
2. Type `blyx-sandpiper-demo` and select **Sandpiper — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0
3
4
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-sandpiper)
