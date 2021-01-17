Gets a Bit. [:newspaper:] [:blue_book:]
> Alternatives: [get], [getAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.get(x, i);
// x: an int or long
// i: bit index
```

```java
import io.github.javaf.*;

Bit.get(6, 0);
// 0 (110,0 => 0)

Bit.get(6, 1);
// 1 (110,1 => 1)

Bit.get(6, 2);
// 1 (110,2 => 1)
```

<br>
<br>


## References

- [Right-shift method: Bit Twiddling Hacks](https://graphics.stanford.edu/~seander/bithacks.html)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#get(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/get
[get]: https://github.com/javaf/extra-bit/wiki/get
[getAs]: https://github.com/javaf/extra-bit/wiki/getAs
[set]: https://github.com/javaf/extra-bit/wiki/set
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
