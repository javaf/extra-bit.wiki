Toggles a Bit. [:newspaper:] [:blue_book:]
> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.toggle(x, i);
// x: an int or long
// i: bit index
```

```java
import io.github.javaf.*;

Bit.toggle(6, 0);
// 7 (110,0 => 111)

Bit.toggle(6, 1);
// 4 (110,1 => 100)

Bit.toggle(6, 2);
// 2 (110,2 => 010)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Toggle%20Bits/C%2B%2B/toggle_bits.cpp)
- [Toggling k-th bit of a number: @GeeksforGeeks](https://www.geeksforgeeks.org/toggling-k-th-bit-number/)
- [How do you set, clear, and toggle a single bit?](https://stackoverflow.com/a/47990/1413259)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#toggle(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/toggle
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
[toggleAs]: https://github.com/javaf/extra-bit/wiki/toggleAs
[get]: https://github.com/javaf/extra-bit/wiki/get
[set]: https://github.com/javaf/extra-bit/wiki/set
