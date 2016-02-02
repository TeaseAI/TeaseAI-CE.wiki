# Goals
Easy to read and write. Fast loading, need to load and validate 500+ scripts in less than 30s.

## Required functionality
The base functionality, specific functions are lower in this document.
 * Call functions.
 * Wait inside a function.
 * Stop execution of the current line, script, and the whole tease.
 * Call other scripts, with the option of returning to the caller after the called script finishes.
 * Color, Bold and Italic Text. Would be nice to have in-line images like Emoji.
 * Phrases \ Vocabulary
 * Response system, responses can interrupt the current script.
 * Variables, Numbers, Boolean(aka flags), Text. Persistent and temporary. And operators. + - * / < = >
 * Glitter, Twitter where the computer can talk to it self, and share information(aka variables). Could the user be able to write on Glitter?
 * 

## List of functions

This is a preliminary list of functions, please add to it, suggested renames are welcome.

 * **Image, Audio, Video** Queue media to be used after line finishes.
 * **If ElseIf** check if variable or expression is true.
 * **Ask** Wait for user to answer, then reply with a response. And optional time-out.
 * **Wait** Wait for N seconds then continue.
   * **WaitAudio, WaitVideo**
   Wait for all running audio\video to finish.
 * **Exit, ExitTease** Exit current script


# Virtual Tease Script .vtscript
## Syntax
VTScript is text first with required indentation.  
Nothing is case sensitive(myVar is the same as MYvar), this includes scripts, functions, etc.

Notes:
 * A *Script* can be used for Modules, Links, Responses, and Interrupts.
 * A *List* can be used for Phrases\Vocabulary, Responses, and Taunts.
 * Names can not start with special characters or contain white-space(spaces,tabs,etc), this includes script names, variable names, functions, etc.

Special characters:
 * $  Denotes a script.
 * %  Denotes a List.
 * #  Calls a function.
 * @  Prints variable or function results to the chat.
 * // Comment, remaining text on line is ignored.
 * \  Escape character, so if you want to say '#2', you write '\#2'.

*ToDo: Write flow*  

*ToDo: Finish parentheses*  
Parentheses ( ) can be used on #functions or the results printed when used with @. 


Short example (myscript.vtscript):
```
	$MyScript
		%Welcome
		
		
	%Welcome
		Welcome!
		Hello!
		Hey.
		Hi
```
When $MyScript is ran it will pick a item from the %Welcome list and print it.


# More tomorrow.