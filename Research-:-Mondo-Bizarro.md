The code below is a complex example of continuation usage.

*scream* is currently not able to execute it successfully.  See https://github.com/urschleim/scream/issues/202 #202

```
(define (mondo-bizarro)
  (let ((k (call-with-current-continuation (lambda (c) c))))
    (display 1)
    (call-with-current-continuation (lambda (c) (k c)))
    (display 2)
    (call-with-current-continuation (lambda (c) (k c)))
    (display 3)))

=> 11213 (Chez)
```