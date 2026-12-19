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
           (#e err))
     (read inport)
    )
  )
```

