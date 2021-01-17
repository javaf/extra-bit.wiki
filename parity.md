Gets n-bit [parity]. [:newspaper:] [:blue_book:]
> Similar: [count], [parity].

<br>

```java
Bit.parity(x, [n]);
// x: an int or long
// n: number of bits (1)
```

```java
import io.github.javaf.*;

Bit.parity(7);
// 1 (1,1,1 => 1)

Bit.parity(5);
// 0 (1,0,1 => 0)

Bit.parity(8, 2);
// 2 (10,00 => 10)

Bit.parity(63, 4);
// 12 (11,1111 => 1100)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)

[parity]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#parity(int,int)
[:newspaper:]: https://npm.runkit.com/@extra-bit/parity
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/parity
[count]: https://github.com/javaf/extra-bit/wiki/count
