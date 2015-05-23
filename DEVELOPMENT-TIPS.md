FastCommander was my first serious Objective-C project, so don't expect great architecture. In fact, I know that I could design many models or controllers better. Here are some tips from my over 15 years experience of applications coding.

#### KEEP IT SIMPLE. ALWAYS.

* think about other developers, don't make their life harder than it is
* do not complicate things
* do not create dependencies with source or with frameworks if there is another way. For example, do not link BOOST or other huge pile of redundant source just to use one method
* you can pay now, or you can pay double - later. So think twice before
* there is no wonderful remedy for all the problems
* no tool will do the hard work for you - properly

#### XCODE PROJECT

* let the project be opened without any additional work in Xcode. Make it simple for others
* do not use cocoa-pods or other tools which can break projects configurations. Embedding framework manually is really easy if you know what you are doing. If you don't know, don't do it
* keep in mind that if are using other framework, you are creating dependency for specific framework version. Cocoa-pods and other tools will not make your work easier after automated version upgrade. Code still needs manual refactoring.
* if you can't fully trust 3rd party framework, don't use it

#### SOURCES

* keep code clean
* format code to be readable. Do not shrink code lines, make spacers. Separate logically independent parts of code blocks
* name methods, classes, properties and files properly instead of commenting everything
* comments need maintenance, really
* use comments only when method or property name does not say anything about internal data format
* keep methods and classes single-responsible
* open and close blocks of code in the same column. Believe me, it is scannable better and faster
* try not to use code shortcuts or syntax sugar. Write readable code with basic keywords and syntax. Like RISC assembler mnemonics - the less, is really a more.
* keep methods and classes short

#### UI

* always design pixel perfect views, keep margins, keep space, align logical elements, golden ratio
* usability first. Ask others if your UI is easy to understand and use
* don't make users think. If some option has obvious default for 80% of people, do not show it as a possible choice
* don't use aggressive colors until you know what you are doing

Have fun :)