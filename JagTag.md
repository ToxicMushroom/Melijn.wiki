JagTag Default functions explained, thanks to [Duncan](https://github.com/duncte123) and me

# Methods
* [Functional Methods](#functional)
* [Strings Methods](#strings)
* [Time Methods](#time)
* [Variables Methods](#variables)

## Functional
Functional methods deal with conditional statements, mathematics, and random numbers<br><br>

**{note:TEXT}** - Comment that gets removed at runtime
> Example: `{note:This is a cool command} Hi there!`<br>
> Output: `Hi there!`

**{choose:OPTION 1|OPTION 2|OPTION 3...}** - Chooses randomly between several options. At least one item must be included.
> Example: `It's going to be {choose:sunny|rainy|stormy} today`<br>
> Output: `It's going to be rainy today`

**{range:NUMBER|NUMBER}** - Picks a random number in the provided range. This is inclusive for the lower number and exclusive for the higher number. For example, `{range:3|7}` can return 3, 4, 5, or 6
> Example: `There is a {range:0|101}% chance of this`<br>
> Output: `There is a 57% chance of this`

**{if:ITEM|CONDITIONAL|ITEM|then:TEXT|else:TEXT}** - Compares two items. If both items are numbers, they are compared using their values.<br>

| Comparator | Text | Number
| --- | --- | ---
| = | Exact same text | Exact same value
| < | Alphabetically smaller a < x | Smaller than
| \> | Alphabetical larger x > a | Greater than
| ~ | Case-insensitive text a ~ A | Approximate same value (2 decimal places) 1.001~1.002
| ? | Regex matching | N/A

> Example: `{if:this|?|th.*|then:The word starts with th|else:The word doesn't}`<br>
> Output: `The word starts with th`

**{math:NUMBER|EXPRESSION|NUMBER|EXPRESSION|NUMBER...}** - Evaluates mathematics. Available expressions are `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), `%` (modulus), `^` (exponentiation)
> Example: `There are {math:60|*|60|*|24} seconds in a day`<br>
> Output: `There are 86400 seconds in a day`

**{abs:NUMBER}** - Takes the absolute value of a number
> Example: `Absolute value of -6 is {abs:-6}`<br>
> Output: `Absolute value of -6 is 6`

**{floor:NUMBER}** - Rounds a number down
> Example: `Floor of 8.3 is {floor:8.3}`<br>
> Output: `Floor of 8.3 is 8`

**{ceil:NUMBER}** - Rounds a number up
> Example: `Ceiling of 4.1 is {ceil:4.1}`<br>
> Output: `Ceiling of 4.1 is 5`

**{round:NUMBER}** - Rounds a number up or down based on the decimal value
> Example: `5.6 rounded is {round:5.6}`<br>
> Output: `5.6 rounded is 6`

**{sin:NUMBER}** - Takes sine of radian value
> Example: `Sine of 1.1 is {sin:1.1}`<br>
> Output: `Sine of 1.1 is 0.89120736006`

**{cos:NUMBER}** - Takes cosine of radian value
> Example: `Cosine of 1.1 is {cos:1.1}`<br>
> Output: `Cosine of 1.1 is 0.45359612142`

**{tan:NUMBER}** - Takes tangent of radian value
> Example: `Tangent of 1.1 is {tan:1.1}`<br>
> Output: `Tangent of 1.1 is 1.96475965725`

**{base:NUMBER|OLD BASE|NEW BASE}** - Converts a number from one base to another base
> Example: `6 in binary is {base:6|10|2}`<br>
> Output: `6 in binary is 110`

## Strings
String methods are used for text manipulation

**{lower:TEXT}** - Makes a string all lowercase
> Example: `{lower:wHOA thErE!}`<br>
> Output: `whoa there!`

**{upper:TEXT}** - Makes a string all uppercase
> Example: `{upper:wHOA thErE!}`<br>
> Output: `WHOA THERE!`

**{length:TEXT}** - Returns the length of a string
> Example: `"Hello" is {length:Hello} characters long`<br>
> Output: `"Hello" is 5 characters long`

**{url:TEXT}** - Converts a string to standard URL UTF-8 encoding
> Example: `http://lmgtfy.com/?q={url:Discord Bots}`<br>
> Output: `http://lmgtfy.com/?q=Discord+Bots`

**{replace:TEXT|with:TEXT|in:TEXT}** - Replaces some text with other text in the provided text
> Example: `{replace:hello|with:goodbye|in:Oh, hello! I say hello a lot!}`<br>
> Output: `Oh, goodbye! I say goodbye a lot!`

**{replaceregex:REGEX|with:TEXT|in:TEXT}** - Replaces text matching a regex with other text in the provided text
> Example: `{replaceregex:\d|with:#|in:I have 5 cats and 23 shirts}`<br>
> Output: `I have # cats and ## shirts`

**{substring:NUMBER|NUMBER|TEXT}** - Takes a substring of a provided string. Numbers can be negative to work backward from the end of a string. Like `range:`, the lower number is inclusive and the higher number is exclusive.
> Example: `{substring:3|5|My Cool Text}`<br>
> Output: `Co`

**{oneline:TEXT}** - Condenses all whitespace (including newlines) to simple spaces
> Example: `{oneline:Whoa   ​ ​ this is ​ ​ ​ ​ ​ a lot of space}`<br>
> Output: `Whoa this is a lot of space`

**{hash:TEXT}** - Returns a hash code for the provided text. This often, but not completely unique
> Example: `Your hash is: {hash:my text here}`<br>
> Output: `Your hash is: -292243057`

## Time
These methods are designed for dealing with time and time formatting

**{now}** - Shows the current time, formatted to RFC 1123 `Mon, 02 Aug 2021 18:30:21 GMT`<br>
**{now:FORMAT}** Shows the current time, formatted as specified. See the [DateTimeFormatter Patterns documentation](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#patterns) for available format symbols
> Example: `The current year is {now:YYYY}`<br>
> Output: `The current year is 2018`

**{time:EPOCH MILLIS|FORMAT}** - Parses the provided epoch milliseconds to the specified formatted time. If the format is not provided, it uses RFC 1123
> Example: `Current minutes: {time:1496519175495|mm}`<br>
> Output: `Current minutes: 46`

## Variables
These methods are for dealing with variables. Variable values are not persistent after commands are run; these are for in-line changes only.

**{set:NAME|VALUE}** - Sets a variable to a value. This doesn't return any string
> Example: `{set:count|80} I'm setting the count to 80`<br>
> Output: `I'm setting the count to 80`

**{get:NAME}** - Recalls a variable. The variable must exist.
> Example: `{set:food|Pizza} My favorite food is {get:food}`<br>
> Output: `My favorite food is Pizza`
<br>