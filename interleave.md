Interleaves bits of two int16s. [:newspaper:] [:blue_book:]
> Similar: [merge], [interleave].

<br>

```java
Bit.interleave(x, y);
// x: first int16
// y: second int16
// --> int or long
```

```java
import io.github.javaf.*;

Bit.interleave(0x0000, 0xFFFF);
// 1431655765 (0x55555555)

Bit.interleave(0x1234, 0x1234);
// 51121968 (0x030C0F30)

Bit.interleave(0x1234, 0x4321);
// 302845473 (0x120D0E21)
```

<br>
<br>


## References

- [Binary magic method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#InterleaveBMN)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#interleave(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/interleave
[merge]: https://github.com/javaf/extra-bit/wiki/merge
[interleave]: https://github.com/javaf/extra-bit/wiki/interleave
