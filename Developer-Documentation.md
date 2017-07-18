## Mechanics
### Parser
The game is separated into a parser and interpreter. The parser strips all comments out of the source code and checks for page headers. It reads the number of if and endif tokens. If they don't match or there are no page headers, the parser throws an exception. If everything is valid, the parser creates a node tree with the first text as the root. Each node has a list of conditions and chunks. This node tree is split up by if/endif blocks, and some juggling occurs to make sure that text is in order before and after if statements. The finished node tree is sent to the interpreter, along with special options at the top of the file.

### Interpreter
The interpreter renders pages and performs all syntax. It goes through the options at the top of the file, line by line, and executes them. It then renders the first page listed, or throws an exception if none exist. An empty list of variables is created. When rendering a page, all node conditions are evaluated based on the variables that exist. If a condition is met, the related chunk of code is processed. If no condition is specified, the chunk of code is always processed. It executes the commands line by line.

Asynchronous commands were interesting to implement. In a lambda function, the current node is re-evaluated. If the node condition is met, the child nodes are processed. For textbox input, if the textbox input is empty, this function is created as part of an event that fires when textbox input is entered. For timers, a timer is started and it fires when the timer finishes. For speech recognition, it fires when the desired phrase is spoken. After the function executes, it returns whether the condition was met. If the condition was met, the action is unsubscribed from the event. All actions are stored in an array as lambdas. This allows nested if statements to be executed with a delay.

When the interpreter finishes reading the page, everything is drawn to the screen and the game runs in a loop that uses events to check for user input. If it doesn't exist, a variable is created to note that the current page has been visited. When the page changes, the interpreter tries to load that page and the process repeats.

## Roadmap
- Speech recognition is limited because it isn't optimized with a words list. That means only about 200 phrases can be loaded on a single page. To increase this number, creating a proper words list will help.  
- Support strings as local variables, including storing user input from the textbox.  
- Set the default output color.  
- Make the font option changeable throughout gameplay.  
- Option to echo all textbox input.
- Replace link@ syntax with @@ so "text @@option" produces an in-line option, while "text @option" is normal.
- Reorganize the program so custom exceptions aren't thrown so the program doesn't depend on catching them in debug mode.
- Allow images to be in-line with text wrapping around them squarely.