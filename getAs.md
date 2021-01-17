Gets bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.getAs(x, m);
// x: an int or long
// m: bit mask
```

```java
import io.github.javaf.*;

Bit.getAs(6, 4);
// 4 (110,100 => 100)

Bit.getAs(6, 7);
// 6 (110,111 => 110)

Bit.getAs(6, 5);
// 4 (110,101 => 100)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#getAs(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/get-as
[get]: https://github.com/javaf/extra-bit/wiki/get
[getAs]: https://github.com/javaf/extra-bit/wiki/getAs
[set]: https://github.com/javaf/extra-bit/wiki/set
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
