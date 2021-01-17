Rotates bits. [:newspaper:] [:blue_book:]
> Similar: [rotate], [reverse].

<br>

```java
Bit.rotate(x, [n]);
// x: an int or long
// n: rotate amount (+ve: left, -ve: right)
```

```java
import io.github.javaf.*;

Bit.rotate(0x11112222, 4);
// 286401057 (0x11122221)

Bit.rotate(0x11112222, -4);
// 554766882 (0x21111222)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Rotate%20Bits/C%2B%2B/rotate_bits.cpp)
- [Rotate bits of an integer: GeeksforGeeks](https://www.geeksforgeeks.org/rotate-bits-of-an-integer/)
- [Implementing circular shifts: Circular shift](https://en.wikipedia.org/wiki/Circular_shift#Implementing_circular_shifts)
- [Rotate: Bitwise operation](https://en.wikipedia.org/wiki/Bitwise_operation#Rotate)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#rotate(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/rotate
[rotate]: https://github.com/javaf/extra-bit/wiki/rotate
[reverse]: https://github.com/javaf/extra-bit/wiki/reverse
