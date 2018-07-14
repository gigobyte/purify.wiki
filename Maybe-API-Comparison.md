### Maybe 
| Function | Origin<sup>1</sup> | Available? | Name in pure |
|:-------------:|:-------------:|:-----:|:-----:|
| maybe | Haskell | :x: | |
| isJust | Haskell | :heavy_check_mark: | isJust |
| isNothing | Haskell | :heavy_check_mark: | isNothing |
| fromJust | Haskell | :heavy_check_mark: | unsafeCoerce |
| fromMaybe | Haskell | :heavy_check_mark: | orDefault |
| listToMaybe | Haskell | :x: | |
| maybeToList | Haskell | :heavy_check_mark: | toList |
| catMaybes | Haskell | :heavy_check_mark: | catMaybes |
| mapMaybe | Haskell | :heavy_check_mark: | mapMaybe |
| bind (`>>=`) | Haskell | :heavy_check_mark: | chain |
| fmap (`<$>`) | Haskell | :heavy_check_mark: | map |
| ap (`<*>`) | Haskell | :heavy_check_mark: | ap |
| alt (`<\|>`) | Haskell | :heavy_check_mark: | alt |
| mfix | Haskell | :x: | |
| fail | Haskell | :x: | |
| foldr | Haskell | :heavy_check_mark: | reduce |
| traverse | Haskell | :x: | |
| mzero | Haskell | :heavy_check_mark: | zero |
| mplus | Haskell | :heavy_check_mark: | alt |
| empty | Haskell | :heavy_check_mark: | empty |

<sup>1</sup> Not historically accurate, only corresponds to my first exposure to it