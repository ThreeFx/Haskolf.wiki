# Built-ins

These are the built-in functions of the language. `x` denotes the left argument, `y` the right.

Function|Description
------|------
`¡`|
`¢`|
`£`|
`¤`|
`¥`|
`¦`|
`©`|
`¬`|Logical not.
`®`|
`µ`|
`½`|`sqrt`.
`¿`|
`€`|
`Ç`|
`Ð`|
`Ñ`|
`×`|Multiplication.
`Ø`|
`Œ`|
`Þ`|
`ß`|
`æ`|
`ç`|The current function.
`ð`|
`ı`|
`ȷ`|
`ñ`|
`÷`|Floating point division.
`ø`|
`œ`|
`þ`|
<code> </code>|
`!`|Factorial.
`"`|
`#`|
`$`|
`%`|Modulus.
`&`|Bitwise and.
`'`|
`*`|
`+`|Addition.
`,`|
`-`|Subtraction.
`.`|
`/`|`foldr`. Takes an operation as `x` and a list as `y` and folds the using right-associative application of `x`.
`:`|
`;`|
`<`|Less than. Vectorizes.
`=`|Value equality. `True` if both items are equal, `False` otherwise.
`>`|Greater than. Vectorizes.
`?`|
`@`|
`A`|Absolute value
`B`|
`C`|`ceil`.
`D`|
`E`|
`F`|`floor`.
`G`|
`H`|`head`. returns the head of its argument.
`I`|`id`, the identity function.
`J`|`join` (`:: Monad m => m (m a) -> m a`)
`K`|`flatten`.
`L`|`length`.
`M`|
`N`|Negative.
`O`|
`P`|
`Q`|`range`, from 0 to argument - 1.
`R`|`range`, inclusive from 1 to argument.
`S`|`sum`.
`T`|`transpose`.
`U`|
`V`|
`W`|`pure` (alt. `return`). Wrap the value in a context.
`X`|
`Y`|
`Z`|
`[`|
`\`|`foldl`. Same as `foldr`, but left-associative.
`]`|
`^`|`exponentation`.
`_`|
<code>`</code>|
`a`|Logical and. vectorizes.
`b`|Convert `x` from base 10 to base `y`.
`c`|
`d`|
`e`|
`f`|`flip`. Reverse the arguments of a binary function.
`g`|
`h`|
`i`|
`j`|
`k`|
`l`|`logBase`. Logarithm of `x` to base `y`
`m`|`fmap`. Mapping over any `Functor`
`n`|
`o`|Logical or. vectorizes.
`p`|`ap` (or `<*>`)
`q`|
`r`|`replicate`. Repeats `y` `x` times.
`s`|
`t`|
`u`|
`v`|
`w`|
`x`|
`y`|
`z`|`replicateM`.
`{`|`bind`, or `=<<`
`|`|Bitwise or.
`}`|`flip bind`, or `>>=`
`~`|Bitwise not.
`¶`|`\n`, the new line.
`°`|
`¹`|
`²`|`square`
`³`|
`⁴`|
`⁵`|
`⁶`|
`⁷`|
`⁸`|
`⁹`|
`⁺`|
`⁻`|
`⁼`|
`⁽`|
`⁾`|
`Ɓ`|
`Ƈ`|
`Ɗ`|
`Ƒ`|
`Ɠ`|
`Ƙ`|
`Ɱ`|
`Ɲ`|
`Ƥ`|
`Ƭ`|
`Ʋ`|
`Ȥ`|
`ɓ`|
`ƈ`|
`ɗ`|
`ƒ`|
`ɠ`|
`ɦ`|
`ƙ`|
`ɱ`|
`ɲ`|
`ƥ`|
`ʠ`|
`ɼ`|
`ʂ`|
`ƭ`|
`ʋ`|
`ȥ`|
`Ạ`|
`Ḅ`|
`Ḍ`|
`Ẹ`|
`Ḥ`|
`Ị`|
`Ḳ`|
`Ḷ`|
`Ṃ`|
`Ṇ`|
`Ọ`|
`Ṛ`|
`Ṣ`|
`Ṭ`|
`Ụ`|
`Ṿ`|
`Ẉ`|
`Ỵ`|
`Ẓ`|
`Ȧ`|
`Ḃ`|
`Ċ`|
`Ḋ`|
`Ė`|
`Ḟ`|
`Ġ`|
`Ḣ`|
`İ`|
`Ŀ`|
`Ṁ`|
`Ṅ`|
`Ȯ`|
`Ṗ`|
`Ṙ`|
`Ṡ`|
`Ṫ`|
`Ẇ`|
`Ẋ`|
`Ẏ`|
`Ż`|
`ạ`|
`ḅ`|
`ḍ`|
`ẹ`|
`ḥ`|
`ị`|
`ḳ`|
`ḷ`|
`ṃ`|
`ṇ`|
`ọ`|
`ṛ`|
`ṣ`|
`ṭ`|
`ụ`|
`ṿ`|
`ẉ`|
`ỵ`|
`ẓ`|
`ȧ`|
`ḃ`|
`ċ`|
`ḋ`|
`ė`|
`ḟ`|
`ġ`|
`ḣ`|
`ŀ`|
`ṁ`|
`ṅ`|
`ȯ`|
`ṗ`|
`ṙ`|
`ṡ`|
`ṫ`|
`ẇ`|
`ẋ`|
`ẏ`|
`ż`|
`Æ<char>`| Math functions. (TBI)
`«`|
`»`|
`‘`|
`’`|
`“`|
`”`|