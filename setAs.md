Sets bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.setAs(x, m, [f]);
// x: an int or long
// m: bit mask
// f: bit value (1)
```

```java
import io.github.javaf.*;

Bit.setAs(8, 2, 1);
// 10 (0x8 set 0x2 => 0xA)

Bit.setAs(15, 3, 0);
// 12 (0xF clear 0x3 => 0xC)

Bit.setAs(0x1234, 0x430, 1);
// 5684 (0x1234 set 0x430 => 0x1634)
```

<br>
<br>


## References

- [Not method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#ConditionalSetOrClearBitsWithoutBranching)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#setAs(int,int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/set-as
[set]: https://github.com/javaf/extra-bit/wiki/set
[setAs]: https://github.com/javaf/extra-bit/wiki/setAs
[get]: https://github.com/javaf/extra-bit/wiki/get
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
