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


Still more to bring over...