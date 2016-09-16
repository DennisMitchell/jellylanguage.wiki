# Atoms

Atoms are Jelly's built-in links. **z** will denote the only argument of a monadic function, **x** and **y** the left and right argument of a dyadic one.

Symbol|Arity|Function
------|-----|--------
`¬`|1|Logical NOT: if **z** is zero or empty, then **1**, else **0**.
`®`|0|Restore; retrieve the value of the register. Initially 0.
`½`|1|Square root.
`×`|2|Multiplication.
`÷`|2|Floating point division.
`!`|1|Factorial or Pi function.
`%`|2|Modulus.
`&`|2|Bitwise AND.
`*`|2|Exponentiation with base **x**.
`+`|2|Addition.
`,`|2|Pair; return `[x, y]`.
`:`|2|Integer division.
`;`|2|Concatenate.
`<`|2|If **x** is less than **y**, then **1**, else **0**.
`=`|2|If **x** equals **y**, then **1**, else **0**. Vectorizes.
`>`|2|If **x** is greater than **y**, then **1**, else **0**.
`A`|1|Absolute value.
`B`|1|Convert from integer to binary.
`C`|1|Complement; compute **1 &minus; z**.
`D`|1|Convert from integer to decimal.
`E`|1|Check if all elements of **z** are equal.
`F`|1|Flatten list.
`G`|1|Attempt to format **z** as a grid.
`H`|1|Halve; compute **z ÷ 2**.
`I`|1|Increments; compute the differences of consecutive elements of **z**.
`J`|1|Returns **[1 … len(z)]**.
`K`|1|Join **z**, separating by spaces.
`L`|1|Length.
`M`|1|Return all indices of **z** that correspond to maximal elements.
`N`|1|Negative; compute **&minus;z**.
`O`|1|Ord; cast to number.
`P`|1|Product of a list.
`Q`|1|Return the unique elements of **z**, sorted by first appearance.
`R`|1|Inclusive range **[1 … z]**.
`S`|1|Sum of a list.
`T`|1|Return all indices of **z** that correspond to truthy elements.
`U`|1|Upend; reverse an array.
`V`|1|Eval **z** as Jelly code, with no arguments.
`W`|1|Wrap; return `[z]`.
`X`|1|Random; choose a random item from **z** if **z** is a list, or from 1 to **z** inclusive if **z** is a positive integer. If **z** = 0, return **z**. Error if **z** is negative or a decimal.
`Y`|1|Join **z**, separating by linefeeds.
`Z`|1|Zip; push the array of all columns of **z**.
`^`|2|Bitwise XOR.
`_`|2|Subtraction.
`a`|2|Logical AND. Vectorizes with depth 0.
`b`|2|Convert from integer to base **y**.
`c`|2|Combinations; compute xCy.
`d`|2|Divmod.
`e`|2|If **x** occurs in **y**, then **1**, else **0**.
`f`|2|Filter; remove the elements from **x** that are not in **y**.
`g`|2|Greatest common divisor (GCD, HCF).
`i`|2|Find the first index of element **y** in list **x**, or **0**.
`j`|2|Join list **x** with separator **y**.
`l`|2|Logarithm with base **y**.
`m`|2|Modular; return every **y** th element of **x**. If **y** is zero, mirror: prepend **x** to its reverse.
`n`|2|Not equals. If **x** equals **y**, then **0**, else **1**. Vectorizes.
`o`|2|Logical OR. Vectorizes with depth 0.
`p`|2|Cartesian product.
`r`|2|Inclusive range. Descending if **x > y**.
`s`|2|Split **x** into slices of length **y**.
`t`|2|Trim all elements of **y** from both sides of **x**.
`v`|2|Eval **x** as Jelly code, with argument **y**.
`w`|2|Find the first index of sublist **y** within list **x**, or **0**.
`x`|2|Times; repeat the elements of **x** **y** times.
`y`|2|Translate the elements of **y** according to the mapping in **x**.
`z`|2|Zip; transpose **x** with filler **y**.
`|`|2|Bitwise OR.
` ~ `|1|Bitwise NOT.
`°`|1|Convert **z** from degrees to radians.
`¹`|1|Identity; return **z**.
`²`|1|Square.
`³`|0|Return the third command line argument (first input) or 100.
`⁴`|0|Return the fourth command line argument (second input) or 16.
`⁵`|0|Return the fifth command line argument (third input) or 10.
`⁶`|0|Return the sixth command line argument (fourth input) or `' '`.
`⁷`|0|Return the seventh command line argument (fifth input) or `'\n'`.
`⁸`|0|Return the link's left argument or `[]`.
`⁹`|0|Return the link's right argument or `256`.
`⁼`|2|Equals. Does not vectorize.
`⁻`|2|Not equals. Does not vectorize.
`Ɠ`|0|Read and evaluate a single line from STDIN.
`ƈ`|0|Read a single character from STDIN.
`ɠ`|0|Read a single line from STDIN.
`Ạ`|1|All; return **0** if **z** contains a falsey value, else **1**.
`Ḅ`|1|Convert from binary to integer.
`Ḍ`|1|Convert from decimal to integer.
`Ḥ`|1|Double; compute **2z**.
`Ị`|1|Insignificant; return **abs(z) ≤ 1**.
`Ḳ`|1|Split **z** at spaces.
`Ḷ`|1|Lowered range; return **[0 … z&minus;1]**.
`Ṃ`|1|Minimum.
`Ṇ`|1|Logical NOT. Does not vectorize.
`Ọ`|1|Chr; cast to character.
`Ṛ`|1|Reverse array Does not vectorize.
`Ṣ`|1|Sort the list **z**.
`Ṭ`|1|Return a Boolean array with **1**'s at the indices in **z**.
`Ụ`|1|Grade the list **z** up, i.e., sort its indices by their values.
`Ṿ`|1|Uneval; right inverse of `V`.
`Ỵ`|1|Split **z** at linefeeds.
`Ȧ`|1|Any and all; return **0** if **z** is empty or contains a falsey value, else **1**.
`Ḃ`|1|Bit; return `z % 2`.
`Ċ`|1|Ceil; round **z** up to the nearest integer. Imag. part for complex **z**.
`Ḋ`|1|Dequeue; return `z[1:]`.
`Ė`|1|Enumerate; return `[ [1,y[1]] , [2,y[2]], ... ]`.
`Ḟ`|1|Floor; round **z** down to the nearest integer. Real part for complex **z**.
`Ġ`|1|Group the indices of **z** by their corresponding values.
`Ḣ`|1|Head; pop and return the first element of **z**. Modifies **z**.
`İ`|1|Inverse; compute **1 ÷ z**.
`Ṁ`|1|Maximum.
`Ṅ`|1|Print **z** and a linefeed. Returns **z**.
`Ȯ`|1|Print **z**. Returns **z**.
`Ṗ`|1|Pop; return `z[:-1]`.
`Ṙ`|1|Print a string representation of **z**, without a linefeed. Returns **z**.
`Ṡ`|1|Sign of **z**. Conjugate for complex **z**.
`Ṫ`|1|Tail; pop and return the last element of **z**. Modifies **z**.
`Ẇ`|1|Sublists; all non-empty contiguous slices of **z**.
`Ẋ`|1|Shuffle; return a random permutation of **z**.
`ạ`|2|Absolute difference.
`ḅ`|2|Convert from base **y** to integer.
`ḍ`|2|If **x** divides **y**, then **1**, else **0**.
`ị`|2|Return the element of **y** at index **x**.
`ḷ`|2|Left argument; return **x**.
`ọ`|2|Order, multiplicity, valuation; how many times is **x** divisible by **y**?
`ṛ`|2|Right argument; return **y**.
`ṣ`|2|Split list **x** at occurrences of **y**.
`ṭ`|2|Tack; append **x** to **y**.
`ȧ`|2|Logical AND. Does not vectorize.
`ḃ`|2|Convert from integer to bijective base **y**.
`ċ`|2|Count the occurrences of **y** in **x**.
`ḟ`|2|Filter; remove the elements from **x** that are in **y**.
`ḣ`|2|Head; return `x[:y]`.
`ṁ`|2|Mold; reshape the content of **x** like the content of **y**.
`ȯ`|2|Logical OR. Does not vectorize.
`ṗ`|2|Cartesian power.
`ṙ`|2|Rotate **x** **y** units to the left.
`ṡ`|2|Return all (overlapping) slices of length **y** of **x**.
`ṫ`|2|Tail; return `x[y - 1:]`.
`ẋ`|2|Repeat list **x** **y** times.
`ẇ`|2|Sublist exists; return **1** if **x** is a contiguous sublist of **y**, else **0**.
`ż`|2|Zip; interleave **x** and **y**.
`«`|2|Minimum of **x** and **y**.
`»`|2|Maximum of **x** and **y**.
`‘`|1|Increment; compute **z + 1**.
`’`|1|Decrement; compute **z &minus; 1**.
`ØA`|0|Alphabet; yield `'ABCDEFGHIJKLMNOPQRSTUVWXYZ'`.
`ØB`|0|Base digits; yield `'0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz'`.
`ØD`|0|Digits; yield `'0123456789'`.
`ØH`|0|Hexadecimal digits; yield `'0123456789ABCDEF'`.
`ØP`|0|Pi
`ØQ`|0|Qwerty; yield `['QWERTYUIOP', 'ASDFGHJKL', 'ZXCVBNM']`.
`ØV`|0|Yield `'ṘV'` (a cheat for writing a [quine](http://jelly.tryitonline.net/#code=4oCcw5hW4oCd4bmYVg&input=).)
`ØW`|0|Word; yield `'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789_'`
`Øa`|0|Alphabet; yield `'abcdefghijklmnopqrstuvwxyz'`.
`Øb`|0|Base64 digits; yield `'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/'`
`Øe`|0|Euler's number
`Øp`|0|Phi (golden ratio)
`Øq`|0|Qwerty; yield `['qwertyuiop', 'asdfghjkl', 'zxcvbnm']`.
`Øv`|0|Yield `'Ṙv'`.
`Æ½`|1|Compute the integer square root of **z**.
`ÆA`|1|Arccosine.
`ÆC`|1|Count the primes less or equal to **z**.
`ÆD`|1|Compute the array of **z**'s divisors.
`ÆE`|1|Compute the array of exponents of **z**'s prime factorization. Includes zero exponents.
`ÆF`|1|Compute **z**'s prime factorization as **[prime, exponent]** pairs.
`ÆN`|1|Generate the **z**<sup>th</sup> prime.
`ÆP`|1|If **z** is a prime, then **1**, else **0**.
`ÆR`|1|Range; generate all primes between **2** and **z**.
`ÆS`|1|Sine.
`ÆT`|1|Tangent.
`Æc`|1|[Carmichael function](https://en.wikipedia.org/wiki/Carmichael_function).
`Æd`|1|Divisor count.
`Æe`|1|Exponential function.
`Æf`|1|Compute the array of primes whose product is **z**.
`Æl`|1|Natural logarithm.
`Æn`|1|Next; generate the closest prime strictly greater than **z**.
`Æp`|1|Previous; generate the closest prime strictly less than **z**.
`Ær`|1|Find the roots of a polynomial, given a list of coefficients.
`Æs`|1|Divisor sum.
`Æv`|1|Count distinct prime factors.
`ÆẠ`|1|Cosine.
`ÆḌ`|1|Proper divisors.
`ÆẸ`|1|Inverse of `ÆE`.
`ÆṢ`|1|Arcsine.
`ÆṬ`|1|Arctangent.
`ÆḊ`|1|Determinant. For non-square **z**, computes **det(zz<sup>T</sup>)<sup>½</sup>**; if **z** is a row vector, this is its norm.
`ÆṪ`|1|Totient function.
`Æḍ`|1|Proper divisor count.
`Æṣ`|1|Proper divisor sum.
`Æṛ`|1|Construct the polynomial with roots **z**. Returns list of coefficients.
`Æ°`|1|Convert **z** from radians to degrees.
`Æ²`|1|If **z** is a square, then **1**, else **0**.
`æ.`|2|Dot product of two vectors (real/complex).
`æ×`|2|Matrix multiplication.
`æ%`|2|Symmetric modulo **2y**; map **x** in the interval **(&minus;y, y]**. Try [`100Ræ%4`](http://jelly.tryitonline.net/#code=MTAwUsOmJTQ&input=&args=&debug=on) to get the hang of it.
`æ*`|2|Matrix power.
`æA`|2|Arctangent with two arguments, i.e., `atan2()`.
`æi`|2|Modular inverse of **x**, modulo **y**, or if none exists, **0**.
`æl`|2|Lowest common multiple (LCM).
`ær`|2|Round **x** to the nearest multiple of **10<sup>&minus;y</sup>**.
`æp`|2|Precision; round **x** to **y** significant figures.
`æċ`|2|Ceil **x** to the nearest power of **y**.
`æḟ`|2|Floor **x** to the nearest power of **y**.
`æ«`|2|Bit shift; compute **x × 2<sup>y</sup>**.
`æ»`|2|Bit shift; compute **x × 2<sup>&minus;y</sup>**. Returns an integer.
`Œ!`|1|All permutations of **z**. May contain duplicates.
`ŒB`|1|Bounce; yield `z[:-1] + z[::-1]`. Vectorizes at depth 1.
`ŒḄ`|1|Bounce; yield `z[:-1] + z[::-1]`. Does not vectorize.
`ŒD`|1|Diagonals of a matrix. Starts with the main diagonal.
`Œc`|1|Unordered pairs (`œc2`).
`Œċ`|1|Unordered pairs with replacement (`œċ2`).
`Œl`|1|Lower case.
`Œg`|1|Group runs of equal elements.
`Œr`|1|Run-length encode. `“aab”Œr` is `[['a', 2], ['b', 1]]`.
`Œṙ`|1|Run-length decode. Right inverse of `Œr`.
`Œs`|1|Swap case.
`Œt`|1|Title case.
`Œu`|1|Upper case.
`ŒP`|1|Powerset of **z**. May contain duplicates.
`Œp`|1|Cartesian product of **z**'s items.
`ŒṖ`|1|Partition of **z** (**z** must be a list).
`ŒḌ`|1|Reconstruct matrix from its diagonals.
`ŒḊ`|1|Depth.
`ŒR`|1|List from &minus;abs(**z**) to abs(**z**) inclusive (shorthand for `Ar@N$`).
`ŒṘ`|1|Python's string representation.
`ŒT`|1|Format time: Let the last three bits of **z** be `abc`. If `a` is 1, include the time; if `b` is 1, include the minute; if `c` is 1, include the second.
`œ&`|2|Multiset intersection.
`œ-`|2|Multiset difference.
`œ^`|2|Multiset symmetric difference.
`œc`|2|Combinations without replacement.
`œl`|2|Trim all elements of **y** from the left side of **x**.
`œr`|2|Trim all elements of **y** from the right side of **x**.
`œs`|2|Split **x** into **y** chunks of similar lengths **y**.
`œ|`|2|Multiset union.
`œS`|2|After sleeping for **y** seconds, return **x**.
`œṣ`|2|Split **x** around sublists equal to **y**.
`œċ`|2|Combinations with replacement.
`œṗ`|2|Partition **y** at all truthy indices of **x**.
`œp`|2|Partition **y** at all truthy indices of **x**, without keeping the borders.
`œṡ`|2|Split **x** at the first occurrence of **y**.