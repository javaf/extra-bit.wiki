[Sign extends] [variable bit-width integer]. [:newspaper:] [:blue_book:]

<br>

```java
Bit.signExtend(x, [w]);
// x: variable bit-width integer
// w: bit width (32)
```

```java
import io.github.javaf.*;

Bit.signExtend(15, 4);
// -1 (1111 => -1)

Bit.signExtend(3, 3);
// 3  (011 => 3)

Bit.signExtend(4, 3);
// -4 (100 => -4)
```

<br>
<br>


## References

- [Bit Twiddling Hacks: By Sean Eron Anderson](https://graphics.stanford.edu/~seander/bithacks.html)

[Sign extends]: https://en.wikipedia.org/wiki/Sign_extension
[variable bit-width integer]: https://en.wikipedia.org/wiki/Variable-length_quantity
[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#signExtend(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/sign-extend
