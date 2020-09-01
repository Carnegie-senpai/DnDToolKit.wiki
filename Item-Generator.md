Right now the item generator is entirely textbased. Eventually I plan on creating a UI, most likely using Tkinter. For now it is a textbased ui. Each time the .py file is compiled and run it will produce magic items and prices. Eventually I want to have the DM be able to adjust the price constants for different types of items but for now that is constant. The magic items that are able to be generated can be expanded by the user by modifying the CFG.txt file provided a little knowledge about [context free grammars](https://en.wikipedia.org/wiki/Context-free_grammar). Technically this is a [probabalistic context free grammar](https://en.wikipedia.org/wiki/Probabilistic_context-free_grammar) but the first link will prove more helpful if you are unfamiliar with the subject.

# Context Free Grammar Guide
****To summarize the syntax used in the CFG.txt file:**** 
* Each line is a new entry in the grammar. 
* The base for the grammar is "S" and this defines the broadest possible type. 
* Each part of the sentence is separated by a space
* There are three special characters (">", "$", "%").
* Symbols are defined as words that are ALLCAPS, capitalization should not be used outside of symbols

****Each symbol can lead to another symbol so a valid sentence could be:**** <br />`S > hello % 1`<br /> The S symbol can produce the string hello.  <br />

****Each symbol can lead to multiple options:**** <br />`S > hello % 1 `<br />`
S > goodbye % 1`<br /> `S > SYMBOL % 1` <br /> `SYMBOL > ciao % 1`<br />

The S symbol can produce either hello, goodbye or the symbol SYMBOL which can in turn produce ciao.<br /><br />
****You can change the probability with which each option occurs:**** <br />
Each option has an equal chance of occurring:
<br />`S > hello % 1 `<br />`
S > goodbye % 1`<br /> `S > SYMBOL % 1` <br /> `SYMBOL > ciao % 1`<br /><br />
SYMBOL is 2x as likely to be selected compared to hello and goodbye:
<br />`S > hello % 1 `<br />`
S > goodbye % 1`<br /> `S > SYMBOL % 2` <br /> `SYMBOL > ciao % 1`<br />
<br />
****How each special symbol is used:****<br />
* ">" means the symbols on the left can lead to the sentence on the right
* "$" is the null terminator, i.e. it is nothing.
* "%" is the symbol to specify that the next part of the sentence is the weighted probability. The higher the number the more likely it is to occur. If any two options that can be generated at some point have the same weighted probability they have the same probability to occur. E.g. if all options have 1 they all are equally likely to occur.
<br />
You can use this method to expand on the existing context free grammar. In the future you will be able to completely redefine it if you so wish, but for now the pricing code relies on existing entries in the context free grammar.