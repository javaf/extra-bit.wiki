Swaps bit sequences. [:newspaper:] [:blue_book:]

<br>

```java
Bit.swap(x, i, j, [n]);
// x: an int or long
// i: first bit index
// j: second bit index
// n: bit width (1)
```

```java
import io.github.javaf.*;

Bit.swap(6, 1, 0);
// 5 (110 => 101)

Bit.swap(0x1234, 8, 4, 4);
// 4900 (0x1234 => 0x1324)

Bit.swap(0x4AAB, 8, 0, 8);
// 43850 (0x4AAB => 0xAB4A)
```

<br>
<br>


## References

- [XOR method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#SwappingBitsXOR)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#swap(int,int,int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/swap
