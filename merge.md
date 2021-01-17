Merges bits as per mask. [:newspaper:] [:blue_book:]
> Similar: [merge], [interleave].

<br>

```java
Bit.merge(x, y, m);
// x: first int or long
// y: second int or long
// m: bit mask (0 => from x)
```

```java
import io.github.javaf.*;

Bit.merge(0x12, 0x24, 0x0F);
// 20 (0x14)

Bit.merge(0x1234, 0xABCD, 0x0F0F);
// 6973 (0x1B3D)

Bit.merge(0xAAAA, 0xBBBB, 0x3333);
// 48059 (0xBBBB)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#MaskedMerge)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#merge(int,int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/merge
[merge]: https://github.com/javaf/extra-bit/wiki/merge
[interleave]: https://github.com/javaf/extra-bit/wiki/interleave
