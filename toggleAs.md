Toggles bits as per mask. [:newspaper:] [:blue_book:]
> Alternatives: [toggle], [toggleAs].<br>
> Similar: [get], [set], [toggle].

<br>

```java
Bit.toggleAs(x, m);
// x: an int or long
// m: bit mask
```

```java
import io.github.javaf.*;

Bit.toggleAs(6, 1);
// 7 (110,000 => 111)

Bit.toggleAs(6, 7);
// 1 (110,111 => 001)

Bit.toggleAs(6, 3);
// 5 (110,011 => 101)
```

<br>
<br>


## References

- [codezilla: @Asiatik](https://github.com/Asiatik/codezilla/blob/master/Bit%20Algorithms/Toggle%20Bits/C%2B%2B/toggle_bits.cpp)
- [Toggling k-th bit of a number: @GeeksforGeeks](https://www.geeksforgeeks.org/toggling-k-th-bit-number/)
- [How do you set, clear, and toggle a single bit?](https://stackoverflow.com/a/47990/1413259)
- [bitwise: @FlorianWendelborn](https://www.npmjs.com/package/bitwise)

[:newspaper:]: https://javaf.github.io/extra-bit/io/github/javaf/Bit.html#toggleAs(int,int)
[:blue_book:]: https://github.com/javaf/extra-bit/wiki/toggle-as
[toggle]: https://github.com/javaf/extra-bit/wiki/toggle
[toggleAs]: https://github.com/javaf/extra-bit/wiki/toggleAs
[get]: https://github.com/javaf/extra-bit/wiki/get
[set]: https://github.com/javaf/extra-bit/wiki/set
