Gets index of first set bit from MSB. [:newspaper:] [:blue_book:]
> Alternatives: [scan], [scanReverse].

<br>

```java
Bit.scanReverse(x);
// x: an int or long
```

```java
import io.github.javaf.*;

Bit.scanReverse(13);
// 13 (1101 => 3)

Bit.scanReverse(5);
// 2 (101 => 2)

Bit.scanReverse(1);
// 0 (1 => 0)
```

<br>
<br>


## References

- [DeBruijn method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html#IntegerLogDeBruijn)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#scanReverse(int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/scan-reverse
[scan]: https://github.com/javaf/extra-bit/wiki/scan
[scanReverse]: https://github.com/javaf/extra-bit/wiki/scanReverse
