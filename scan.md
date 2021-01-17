Gets index of first set bit from LSB. [:newspaper:] [:blue_book:]
> Alternatives: [scan], [scanReverse].

<br>

```java
Bit.scan(x);
// x: an int or long
```

```java
import io.github.javaf.*;

Bit.scan(7);
// 0 (111 => 0)

Bit.scan(12);
// 2 (1100 => 2)

Bit.scan(64);
// 6 (1000000 => 6)
```

<br>
<br>


## References

- [Mod37 method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ZerosOnRightModLookup)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-trailing-zeros: @mikolalysenko](https://www.npmjs.com/package/count-trailing-zeros)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#scan(int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/scan
[scan]: https://github.com/javaf/extra-bit/wiki/scan
[scanReverse]: https://github.com/javaf/extra-bit/wiki/scanReverse
