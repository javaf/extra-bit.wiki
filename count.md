Counts bits set. [:newspaper:] [:blue_book:]
> Similar: [count], [parity].

<br>

```java
Bit.count(x);
// x: an int or long
```

```java
import io.github.javaf.*;

Bit.count(7);
// 3 (111 => 3)

Bit.count(12);
// 2 (1100 => 2)

Bit.count(63);
// 6 (111111 => 6)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#count(int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/count
[count]: https://github.com/javaf/extra-bit/wiki/count
[parity]: https://github.com/javaf/extra-bit/wiki/parity
