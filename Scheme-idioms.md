# Error handling

Error handling is rarely described though proper error handling is required in production.
An example use-case is to secure an IO-operation so that a failure can be properly handled.

Imagine reading from a port using `(read)` where the caller must not be terminated, but wants
to catch the error, write the error reason into a log and continue reading.

The code below guards the read with and error-handler and returns an `error-object` in case of a read failure.
The necessary assumption is that the read port does properly raise errors which is a save assumption.

```scheme
  (define (safe-read)
    (guard (err
           (#t err))
     (read inport)
    )
  )
```
For a caller that means that the `(save-read)` now *returns* the error and this can be checked by
calling code like:

```scheme
(let ((sexpr (safe-read)))
      (cond
        ((eof-object? sexpr)
          (display "End of file.")(newline)
        )

        ((error-object? sexpr)
          (display "Error: ")(display sexpr)(newline)
        )

        (else
          (display "Read expression: ")(display sexpr)(newline)
        )
      )
    )
```

