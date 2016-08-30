# Built-ins

These are the built-in functions of the language. `x` denotes the left argument, `y` the right.

Function|Description|Status
------|------|------
`¡`||
`¢`||
`£`||
`¤`||
`¥`||
`¦`||
`©`||
`¬`|Logical not.|Implemented
`®`||
`µ`||
`½`|`sqrt`.|Implemented
`¿`||
`€`||
`Ç`||
`Ð`||
`Ñ`||
`×`|Multiplication.|Implemented
`Ø`||
`Œ`||
`Þ`||
`ß`||
`æ`||
`ç`|The current function.|Implemented
`ð`||
`ı`||
`ȷ`||
`ñ`||
`÷`|Floating point division.|Implemented
`ø`||
`œ`||
`þ`||
<code> </code>||
`!`|Factorial.|Implemented
`"`||
`#`||
`$`|Function application|To be implemented
`%`|Modulus.|Implemented
`&`|Bitwise and.|Implemented
`'`||
`*`||
`+`|Addition.|Implemented
`,`||
`-`|Subtraction.|Implemented
`.`||
`/`|`foldr`. Takes an operation as `x` and a list as `y` and folds the using right-associative application of `x`.|Implemented
`:`||
`;`||
`<`|Less than.|Implemented
`=`|Value equality. `True` if both items are equal, `False` otherwise.|Implemented
`>`|Greater than.|Implemented
`?`||
`@`||
`A`|Absolute value.|Implemented
`B`||
`C`|`ceil`.|Implemented
`D`||
`E`||
`F`|`floor`.|Implemented
`G`||
`H`|`head`. returns the head of its argument.|Implemented
`I`|`id`, the identity function.|Implemented
`J`|`join` (`:: Monad m => m (m a) -> m a`)|Implemented
`K`|`flatten`.|Implemented
`L`|`length`.|Implemented
`M`||
`N`|Negative.
`O`||
`P`||
`Q`|`range`, from 0 to argument - 1.|Implemented
`R`|`range`, inclusive from 1 to argument.|Implemented
`S`|`sum`.|Implemented
`T`|`transpose`.|Implemented
`U`||
`V`||
`W`|`pure` (alt. `return`). Wrap the value in a context.|Implemented
`X`|`flip`. Reverse the arguments of a binary function.|Implemented
`Y`||
`Z`|`zipWith`. Vectorizes a function.|Implemented
`[`||
`\`|`foldl`. Same as `foldr`, but left-associative.|Implemented
`]`||
`^`|Bitwise xor.|Implemented
`_`||
<code>`</code>||
`a`|Logical and.|Implemented
`b`||
`c`|`chunk`. Split on every n-th element.|Implemented
`d`||
`e`||
`f`||
`g`||
`h`||
`i`||
`j`||
`k`||
`l`|`logBase`. Logarithm of `x` to base `y`|Implemented
`m`|`fmap`. Mapping over any `Functor`|Implemented
`n`||
`o`|Logical or.|Implemented
`p`|`ap` (or `<*>`)|Implemented
`q`||
`r`|`replicate`. Repeats `y` `x` times.|Implemented
`s`|`splitOn`. Given a character and a list, split the list on every occurence of the character and remove empty lists.|Implemented
`t`||
`u`||
`v`||
`w`||
`x`||
`y`||
`z`|`replicateM`.|Implemented
`{`|`bind`, or `=<<`|Implemented
`|`|Bitwise or.|Implemented
`}`|`flip bind`, or `>>=`|Implemented
`~`|Bitwise not.|Implemented
`¶`|`\n`, the new line.|Implemented
`°`||
`¹`||
`²`|`square`|Implemented
`³`||
`⁴`||
`⁵`||
`⁶`||
`⁷`||
`⁸`||
`⁹`||
`⁺`||
`⁻`||
`⁼`||
`⁽`||
`⁾`||
`Ɓ`||
`Ƈ`||
`Ɗ`||
`Ƒ`||
`Ɠ`||
`Ƙ`||
`Ɱ`||
`Ɲ`||
`Ƥ`||
`Ƭ`||
`Ʋ`||
`Ȥ`||
`ɓ`||
`ƈ`||
`ɗ`||
`ƒ`||
`ɠ`||
`ɦ`||
`ƙ`||
`ɱ`||
`ɲ`||
`ƥ`||
`ʠ`||
`ɼ`||
`ʂ`||
`ƭ`||
`ʋ`||
`ȥ`||
`Ạ`||
`Ḅ`||
`Ḍ`||
`Ẹ`||
`Ḥ`||
`Ị`||
`Ḳ`||
`Ḷ`||
`Ṃ`||
`Ṇ`||
`Ọ`||
`Ṛ`||
`Ṣ`||
`Ṭ`||
`Ụ`||
`Ṿ`||
`Ẉ`||
`Ỵ`||
`Ẓ`||
`Ȧ`||
`Ḃ`||
`Ċ`||
`Ḋ`||
`Ė`||
`Ḟ`||
`Ġ`||
`Ḣ`||
`İ`||
`Ŀ`||
`Ṁ`||
`Ṅ`||
`Ȯ`||
`Ṗ`||
`Ṙ`||
`Ṡ`||
`Ṫ`||
`Ẇ`||
`Ẋ`||
`Ẏ`||
`Ż`||
`ạ`||
`ḅ`|Convert a string from base y to a base 10 integer.|To be implemented
`ḍ`||
`ẹ`||
`ḥ`||
`ị`||
`ḳ`||
`ḷ`||
`ṃ`||
`ṇ`||
`ọ`||
`ṛ`||
`ṣ`||
`ṭ`||
`ụ`||
`ṿ`||
`ẉ`||
`ỵ`||
`ẓ`||
`ȧ`||
`ḃ`|Convert `x` from base 10 to base `y`.|Implemented
`ċ`||
`ḋ`||
`ė`||
`ḟ`||
`ġ`||
`ḣ`||
`ŀ`||
`ṁ`||
`ṅ`||
`ȯ`||
`ṗ`||
`ṙ`||
`ṡ`||
`ṫ`||
`ẇ`||
`ẋ`||
`ẏ`||
`ż`||
`Æ<char>`| Math functions. (TBI)
`«`||
`»`||
`‘`||
`’`||
`“`||
`”`||