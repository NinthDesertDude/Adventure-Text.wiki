# Adventure Text
The adventure text engine is a WPF application that can run text adventure games of intermediate complexity, written in a custom format. It can be compiled to display helpful debug tips for the files it loads, or attempt to silently skip errors if possible.

## Page Structure
Choose your own adventure games are like books except that the paths you choose to land on a particular page can completely change the story. To support these kinds of games, the TextAdventure engine uses a special syntax. The book is contained in a single text file, and each page is represented as individual entries, each of which has a name.

All entries begin with a space-and-case-insensitive page name. The game starts with the first entry.

`@Name of page`

After the entry name (called a header) is the content to be displayed. Everything in {curly braces} is displayed as text. There is a restriction that text cannot contain the symbols: @ { } because they have special meaning. Type \at \lb \rb to produce @ { } in text.

`{The main body of content. This is what the user immediately sees when they jump to a page.
This can have multiple lines and large gaps if needed.
It can't have the at symbol or curly braces.}`

The text can be stylized with asterisks just before the closing curly brace.

`{This is normal text.}
{This is italic text.*}
{This is bold text.**}
{This is italic and bold text.***}`

After the content is any number of options beginning with the display text, then @, then the fork to link to (by name). If no options are given, one is created called restart that links to the first entry. You can use this when the game ends.

`first option @some fork`  
`second option @some other fork`

## Syntax List

Variables can include any characters except @, {, }, and whitespace. Variables cannot be named if, endif, or visited. A variable called visitedname is generated for every page the player visits, where name is the name of the fork. Try not to make variables starting with visited in order to avoid accidentally changing one of these. The "if visited" syntax was made to handle this. Existing boolean variables can be set to numeric types and vice versa. If statements can be placed inside each other (called nesting). All commands except escape sequences and comments must be at the start of a separate line. All urls are relative to the currently loaded text file and support navigating up folders using ..\ for each folder up (for example, starting at a\b\c, you can reach a\file.txt by using ..\..\file.txt).

Most syntax needs to be on its own line. Text is an exception.

Note that there is some simple textbox support. The textbox, which is hidden by default, is revealed at the bottom of the screen for any forks that involve it.

`//` Comment. Everything up to the next newline character, including the // syntax, is ignored by the engine.  
`\at` is the escape sequence to produce @ in text.  
`\lb` is the escape sequence to produce the left bracket { in text.  
`\rb` is the escape sequence to produce the right bracket } in text.  
`\n` is the escape sequence to produce a newline character (the equivalent of pressing the enter key) in text.  
`\s` is the escape sequence to produce \ in text. Used to print escape sequences like "\at" directly to the screen.  
`set name` Sets variable name to true. Only the first word after set is considered (variables can't have space).  
`set !name` Sets variable name to false. Only the first word after set is considered (variables can't have space).  
`set name OP name` Sets, subtracts, or adds the second named variable from/to the first. OP is =, +, +=, -, -=. + and +=, - and -= are synonymous.  
`set name OP num` Sets variable name's value. Name must be a single word. OP is =, +, +=, -, -=. + and +=, - and -= are synonymous.  
`set name random num` Sets variable name's value to be a random whole number from 1 to num. So random 100 means 1 to 100, inclusive.  
`get name` If the variable name exists (and is a number), adds its value to output text so the user sees it. Bools print True or False.

`if name` If variable name exists and is true, the content up to endif is parsed.  
`if !name` If variable name exists and is false, the content up to endif is parsed.  
`if name OP num` If variable name OP num, the content up to endif is parsed. OP is >, <, =, >=, <=, or !=. Name cannot be visited.  
`if name1 = name2` If both variables (name1 and name2) are equal, the content up to endif is parsed.  
`if visited` If the player has seen this page before, the content up to endif is parsed.  
`if !visited` If the player hasn't seen this page before, the content up to endif is parsed.  
`if visited forkname` If the named fork has been visited before, the content up to endif is parsed.  
`if !visited forkname` If the named fork hasn't been visited before, the content up to endif is parsed.  
`endif` Marks the end of an if-statement.

`load new url` Jump to another text file, clearing all variables. Provide the filename extension as well (always .txt). url is relative.  
`load url` Jump to another text file, preserving variables. Provide the filename extension as well (always .txt). url is relative.  
`img url` Loads the image at url if possible. An image is always displayed above the output text. url is relative.  
`snd url` Plays a sound file once. It doesn't stop if the fork changes, but new sounds cancel old ones (only one plays at once). url is relative.

`color code` Changes the text color. code is a 3 or 6-digit hexadecimal number for RGB. 3 digit numbers are expanded, e.g. f08 = ff0088.  
`goto forkname` Goes to the named fork immediately, rather than presenting it as an option. Usually used with textbox and timer commands.  
`speak words` Says the given words aloud using text-to-speech technology.  
`type num text` Prints a character of text every num milliseconds. Add *, **, or *** at the end of the first word to set the style (similar to output text style options).  

`if text is query` If the textbox input is query, or if !is is used and it's not query, the content up to endif is parsed.  
`if text has words` If the textbox input has all words (separated by commas), or if !has is used and it has no words, content to endif is parsed. You can escape commas with \c.  
`if text pick words` If the textbox input contains any of the words after 'pick', separated by commas, the content up to endif is parsed. You can escape commas with \c.  
`if timer is num` Sets a timer to go off after num seconds (decimals allowed), after which the content up to endif is parsed.  
`if speak words` If the user says the given words through an input device like a microphone, the content up to endif is parsed.  
`if type num text` Prints a character of text every num milliseconds. Add *, **, or *** at the end of the first word to set the style (similar to output text style options). When finished, the content up to endif is parsed.  
`link@ display text` @forkname Works just like regular options, except that it will be displayed in-line instead of after all output text.

All text before the first entry is considered to be part of the game options. This is where you can specify some console styles. Note that fonts are specified as a list of (one or more) fonts, separated by commas. The first font is used if the user has it installed. Otherwise, the second is used, and so on, until the last specified font is attempted to be used. If that doesn't work, default fonts are used. Color codes are formatted as in the color code command.

`option-color code` Sets the color of options when the player doesn't have their mouse hovered over them.  
`option-hover-color code` Sets the color of options when the player has their mouse hovered over them.  
`option-default text` Sets the text for the auto-generated option. It's usually 'restart'.  
`option-default-disable` Doesn't generate an option if there aren't any. Used with games not using options, or that provide options dynamically.  
`background-color code` Sets the background color of the console.  
`option-font font` Sets the font used to display options. Specify fallback fonts by separating each one with commas.  
`output-font font` Sets the font used to display output text. Specify fallback fonts by separating each one with commas.  
`output-font-size num` Sets the point-size of the output text. num is any number larger than zero.  
`option-font-size num` Sets the point-size of displayed options. num is any number larger than zero.  
`link-style-text` Makes in-line options the same color as output text, with no indication that they are options (except by clicking on them).  
`window-width num` Sets the default width of the window in pixels to num.  
`window-height num` Sets the default width of the window in pixels to num.

## Debugging - Common Solutions
Debugging means fixing unwanted behavior in how an application works. With the debug-enabled version of the program, bright yellow errors will replace text on the screen as they occur. Without the debug version, these errors will be silently ignored and the program will try to continue, but severe errors will be obvious to the user anyway (like not finding the first text file).

- Remember that fork names are case-and-space insensitive, but variables aren't.
- Every if must be followed by an endif.
- If using speech recognition, you can't listen for more than 1024 possible sayings. It overloads the engine.
- You can create an infinite loop with goto, which causes the game to freeze up or crash.

There is a handy debugging tool built in to the debug version of AdventureText. It's a command window available by pressing Ctrl + Space after loading a file. You can type commands into it (the same things that make up your game) and press enter to execute. Press escape to close the window. Only header options and if-statements are not allowed... this means no timers, too.

## Debugging - Undefined Behavior
Undefined behavior means the behavior of the text adventure engine that isn't specified. It's frequently volatile, prone to breaking across versions of the game, and should be avoided as much as possible. Here's a list of such quirks:

- Fork headers aren't restricted in symbol usage because they're parsed before everything else.
- @@ creates a fork called @. But this fork can't be referenced anywhere because if it is, that line is interpreted as an option.
- Due to the engine structure, you can use { symbols in text, but not } symbols unless they are immediately followed by {. Please don't.
- Some keywords can be used as variable names (e.g. set), but others can't (e.g. if) and will throw errors.
- It's possible to make a visitedname variable numeric, but not possible to check it using if syntax as long as it's not boolean.

## Command Line Options

The first option is just a filename to load. If provided, you can also provide a second option that acts as the fork to load.

## Examples

This is a simple example that uses italicized text.

> @Adventure Land Television  
  {You flip to the adventure channel.... Welcome, folks! Hey, I'm Brand, and I live in adventure land!*}  
  Keep watching @Exploding Television  
  Stop watching @Bored  
  Kick the T.V. @Kick Television

This is a complex example that uses a comment and nested if statements.

> @Fork 21 Bandit Camp  
  if visited  
     {It's the same abandoned junkyard.}  
     Leave @Fork 22 Leaving Bandit Camp  
     Hang around @Fork 22 Stay At Bandit Camp  
  endif  
  if !visited  
     {You come to a bandit hideout! It looks like it's been abandoned for quite some time. Various pieces of cloth and miscellaneous things litter the floor. There's a man in the shadows. "You there!" he shouts.}  
     if scary  
         {"I never seen you before, but 'ya look like one of us."}  
         "What do you want?" @Fork 23 Bandit Camp What You Want  
         "Really, I do?" @Fork 23 Bandit Camp Look Like Us  
     endif  
     if !scary  
         {"I never seen you before." He stalks up to you to get a better look. "Rubbish," he says. He punches you in the face and everything goes black...}  
         Continue. @Fork 24 Wake Up In Ropes //The ropes are magical and can't be broken.  
     endif  
  endif

## Mechanics
### Parser
The game is separated into a parser and interpreter. The parser strips all comments out of the source code and checks for page headers. It reads the number of if and endif tokens. If they don't match or there are no page headers, the parser throws an exception. If everything is valid, the parser creates a node tree with the first text as the root. Each node has a list of conditions and chunks. This node tree is split up by if/endif blocks, and some juggling occurs to make sure that text is in order before and after if statements. The finished node tree is sent to the interpreter, along with special options at the top of the file.

### Interpreter
The interpreter renders pages and performs all syntax. It goes through the options at the top of the file, line by line, and executes them. It then renders the first page listed, or throws an exception if none exist. An empty list of variables is created. When rendering a page, all node conditions are evaluated based on the variables that exist. If a condition is met, the related chunk of code is processed. If no condition is specified, the chunk of code is always processed. It executes the commands line by line.

Asynchronous commands were a little interesting to implement. In a lambda function, the current node is re-evaluated. If the node condition is met, the child nodes are processed. For textbox input, if the textbox input is empty, this function is created as part of an event that fires when textbox input is entered. For timers, a timer is started and it fires when the timer finishes. For speech recognition, it fires when the desired phrase is spoken. After the function executes, it returns whether the condition was met. If the condition was met, the action is unsubscribed from the event. All actions are stored in an array as lambdas. This allows nested if statements to be executed with a delay.

When the interpreter finishes reading the page, everything is drawn to the screen and the game runs in a loop that uses events to check for user input. If it doesn't exist, a variable is created to note that the current page has been visited. When the page changes, the interpreter tries to load that page and the process repeats.