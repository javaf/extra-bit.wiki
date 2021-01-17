Sets a Bit. [:newspaper:] [:blue_book:]
> Alternatives: [set], [setAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.set(x, i, [f]);
// x: an int or long
// i: bit index
// f: bit value (1)
```

```java
import io.github.javaf.*;

Bit.set(6, 0, 1);
// 7 (110,0,1 => 111)

Bit.set(6, 2, 1);
// 6 (110,2,1 => 110)

Bit.set(6, 2, 0);
// 2 (110,2,0 => 010)
```

<br>
<br>


## References

- [Left-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#set(int,int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/set
[set]: https://github.com/javaf/extra-bit/wiki/set
[setAs]: https://github.com/javaf/extra-bit/wiki/setAs
[get]: https://github.com/javaf/extra-bit/wiki/get
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
