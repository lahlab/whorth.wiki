# WHORTH trains
WHORTH's parsing is slightly different then FORTH's. It is still word based but in addition to space it also break words on the inside of parentheses "{[()]}" and it also is aware of strings with double ticks ie: "double quotes".

## Parentheses train
Lets start with a simple example:

> `Some text like{this is [broken up ]into words in the}following(way)`

> `some, text, like{, this, is, [, broken, up, ]into, words, in, the, }following(, way, )`

The parser also match the parentheses and complain if they are unbalanced. To separately (not as part of a train) refer to or define a word containing parentheses You must quote them ie: "like{", "[", "}following(".

The parser use a parser stack (pst) that is available to store status shared by a train. When a word is executed by the text interpreter/compiler the train status belonging to it is at the top of pst. The above example contain two trains:

1. `like{ ... }following( ... )`

2. `[ ... ]into`

The individual word is called in the order they appear in the source but each word have access to the trains own private place to store status - it actually make it simpler to extend WHORTH then standard FORTH!

A planned extension to train is to treat 'bare' train words like: ")", "}{" (but not opening one) differently. Giving the train's pst entry place for hooks for function to call for the bare train word allowing slicker trains. In an `if{ ... }then` train the "if{" can set "}then" as the hook for "}" so you can write just `if{ ... }` (defining "}" directly is obviously a bad idea because many trains would want to do that).

## Strings
A string is treated as one word with its spaces and everything. If it is not explicitly read with word the interpreter treat it as a literal. Strings can have prefix that parse in to the word followed by a single tick ie: ."string" parse to .', string. Yes - You can define ." that don't need a space between it and the string. When a string prefix is called as part of a string it is implicitly immediate as the string is immediate.

Postfix to a string are flags to the parser / interpreter / compiler. So far only used for format strings (see below) but there's plans for more flags controlling quoting, encoding and stuff.

### Format strings
Posfix f and F make a string format as pythons new f"{}" formatting and take the parameters from the stack with top element first. f do formatting at runtime and compile at compile time. F always do formatting so You can do formatting at compile time. You can use both f and F on the same string. Formatting of strings are nondestructive to the stack, values are read from the stack but not consumed. That make them useful to print traces as they have no side effects. It do lead to allot of drop thou. Some alternative form is thought about loosely (fl/Fl to consume a list of the stack and fd/Fd to consume a dict). Her follows an example of a format string using both f and F (<w> is the prompt):

> `<w> "Compile time known" ":{}"   : log (i >)   ."LOG: {1}{0}!"fF  drop ;   drop drop`

> `<w> 5 log`

> `LOG: Compile time known:5!`

It would be nice to integrate strings in train but it is not decided how as the flags kind of get in the way - leading candidate is a . (dot) to tie the train together after a string (and its flags).

> `a" funky string"r.that{is}part"of a train"`

parsing into the train:

> `a' word '.that{ ... }part' word`

But nothing implemented yet.

### Decorators
A string can be decorated by "<>|\*#" matching on ether side like: <|"one string"|> or \*<\*"one more"\*>\*. That way it is possible to quote anything. They are removed by the parser so if You define .' You can call it as .<"a "string" with quotes"> to avoid the quotes messing it up.

### Comments and documentation
If a strings decorator contains at leas one # it is considered a comment and silently dropped from the input stream unless it have a prefix. If it have a prefix the prefix turn in to a word with #' added and the comment turn in to a word as any other string. The word D#' is defined that add documentation to the latest defined word ie: D#"some documentation."# or D<<##"some more screaming documentation."##>>. Prefixes for comments are meant for stuff like that but nothing stop You from using it for any string stuff. 