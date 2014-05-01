The following guidelines were largely taken from the old style guidelines at [Concrete5.org](http://www.concrete5.org/documentation/developers/system/coding-style-guidelines). These are the new guidelines that better coincide with the new environment.

## File Formatting
* Begin your code blocks with `<?php` no `<?`. Concrete is moving toward this as a strict requirement
* Indent your file with spaces, not tabs
* If a file contains only PHP code, do not include the closing `?>` tag
* A line length of around 80 characters is recommended, less than 120 is strongly recommended
* Unix style line endings are required (That's `LN`)

## Naming Conventions
###Filenames
* Need consistency defined here 

### Class/Function Names
* Need consistency defined here 

### Parameters
* All controller parameters should be lowercase, with underscores used.

### Database Tables
All database tables should be camel-cased, not lowercase, with the following exceptions:
* Tables specifically for blocks should start with "bt" in lowercase, and proceed from there on.
* If a block uses multiple tables to store data, all tables should begin with block, and ought to include that block's base table name in their names. For example, if I have a poll block, which stores its core block data in btPoll, but I also have questions and results tables, my database tables ought to be:
> btPoll
> btPollQuestions
> btPollAnswers

## Coding Style
### Strings
* String Literals: When a string is literal (contains no variable substitutions), the apostrophe or "single quote" should be used to demarcate the string.
* String Literals w/apostrophes: When a literal string itself contains apostrophes, it is permitted to demarcate the string with quotation marks or "double quotes".
* Variable Substitution: Variable substitution is permitted using either of these two forms:
> $greeting = "Hello $name, welcome back!";
> $greeting = "Hello {$name}, welcome back!";

For consistency no other forms should be used. * String Concatenation: Strings may be concatenated using the "." operator. A space must always be added before and after the "." operator to improve readability:
> $dish = 'Fruit' . ' ' . 'Salad';

* When concatenating strings with the "." operator, it is permitted to break the statement into multiple lines to improve readability. In these cases, each successive line should be padded with whitespace such that the "."; operator is aligned under the "=" operator:
> $sql = "SELECT `uID`, `uName` FROM `Users` "
>      . "WHERE `uName ` = 'andrew' "
>      . "ORDER BY `uName` ASC ";

### Arrays
Numerically Indexed Arrays
* Negative numbers are not permitted as indicies
* It is strongly recommended that all arrays have a base index of 0.
* When declarining indexed arrays with the array construct, a trailing space must be added after each comma delimiter to improve readability:
> $sampleArray = array(1, 2, 3, 'Concrete');

Associative Arrays
* When declaring associative arrays with the array construct, it is encouraged to break the statement into multiple lines. In this case, each successive line must be padded with whitespace such that both the keys and the values are aligned. 

### Classes and Methods/Functions
* Class names ought to start at the leftmost edge of your code, with no indentation.
* All braces after classes and function should start on the same line as the function/class directive.
* When finishing out a class/function, braces ought to be on their own line, and always one per line. The final brace of a function or class should be at the same indent level as the beginning of that function/class. 
* PHP5 keywords should be used when declaring class variables

### Control Statements
#### If/Else If/Else
* Control statements based on the if and elseif constructs must have a single space before the opening parenthesis of the conditional, and a single space after the closing parenthesis.
* Within the conditional statements between the parentheses, operators must be separated by spaces for readability. Inner parentheses are encouraged to improve logical grouping of larger conditionals.
* The opening brace is written on the same line as the conditional statement. The closing brace is always written on it's own line. Any content within the braces must be indented with 4 spaces.
* Use of the "elseif" construct is permitted but highly discouraged in favor of the "else if" combination.
* Omitting braces for single-line if's or else's is NEVER allowed.

#### Switch Statements
* Control statements are written with the "switch" construct must have a single space before the opening parenthesis of the conditional statement, and also a single space after the closing parenthesis.
* All content within the "switch" statement must be indented with 4 spaces. Content under each "case" statement must be indented an additional 4 spaces.
> switch ($numPeople) {
>     case 1:
>         break;
> 
>     case 2:
>         break;
> 
>     default:
>         break;
> }

#### Alternative syntax
* PHP's [alternative syntax for control structures](php.net/alternative_syntax) is not allowed.