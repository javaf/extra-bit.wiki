Reverses all bits. [:newspaper:] [:blue_book:]
> Similar: [rotate], [reverse].

<br>

```java
Bit.reverse(x);
// x: an int or long
```

```java
import io.github.javaf.*;

Bit.reverse(0xFFFF0000);
// 65535 (0x0000FFFF)

Bit.reverse(0x00AABBCC);
// 870143232 (0x33DD5500)

Bit.reverse(0x1234);
// 742916096 (0x2C480000)
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ReverseParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#reverse(int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/reverse
[rotate]: https://github.com/javaf/extra-bit/wiki/rotate
[reverse]: https://github.com/javaf/extra-bit/wiki/reverse
