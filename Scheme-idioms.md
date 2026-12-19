# Error handling

Error handling is rarely described though proper error handling is required in production.
An example use-case is to secure an IO-operation so that a failure can be properly handled.

Imagine reading from a port using `(read)` where the caller must not be terminated, but wants
to catch the error, write the error reason into a log and continue reading.

