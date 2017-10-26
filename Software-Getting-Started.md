
Here are some things to know about if you're new to programming.
There are quite a few things you will need to learn, but if work
on one thing at a time, it should be fairly managable.

I would recommend learning things in the following order:
1. A programming language (Python C++, or JavaScript)
2. Unix command line (recomended, but not manditory)
3. Git & Github
4. Rover frameworks (Roveberrypy, VESC message protocol, etc)

For programming languages, we primarily use Python and C/C++
as well as JavaScript for the web user interface.

You should be able to use any operating system, though our
rover runs Linux so it may be easier to get things running on Linux platforms.

If you want to do stuff in Python, here are some tutorials you can try out:

[https://docs.python.org/3.5/tutorial/index.html](https://docs.python.org/3.5/tutorial/index.html)

[https://www.youtube.com/watch?v=N4mEzFDjqtA](https://www.youtube.com/watch?v=N4mEzFDjqtA)

You don't have to feel fluent in python to start programming on the rover, the best way
to learn any programming language is to start on a project and learn as you go.
You will need to be familliar with some termanology though.

Our embeded systems are mostly arduino based, which is basically just C++.
Here are some links for Arduino/C++:

[https://www.arduino.cc/en/Guide/HomePage](https://www.arduino.cc/en/Guide/HomePage)


## Development environments and text editors
As far as development environments go, you can use whatever works best for you.
Two main tool sets exist: IDEs (Integrated Development Environments) and command line + text editor.
IDEs are nice in that they make it easy to build and run your software, and are just one program
that does everything.
Using a text editor and command line is also a good choice though, as it gives you a better
insight to how your program is running and interacts with your operating system.
Because there are no buttons and menus to navigate through, you aren't distracted with
things you haven't learned yet, and text/command line intefaces usually allow for more
options and are typically more powerfull.
Using a text editor + CLI allows you to use the same development environment for every programming
language, essays, reports, web pages, to do lists, secret muffin recipies, etc.
I personally found immersing myself in the command line to be enjoyable when learning
to program, and you learn a lot about how your computer works, but it can be slow, unintuitive, frustrating etc.
My sugestion is to try the CLI, and if you hate it, use an IDE as they offer many usefull features.

Do note however, that the rover will not have your favorite IDE and is command line
only, so if you need to test your code directly on the rover you will need to be familiar with the command line.

Even if you go the IDE route, you may want to use a more powerfull text editor.
Don't use Notepad, there are much better options:

- [Notepad++](https://notepad-plus-plus.org/). Many people use Notpad++,
as it is very straitforward to use, and has all the features I would consider a must have
for programming efficiently (Auto-completion, syntax highlighting and folding, some plugins)
- [Sublime Text 2](http://www.sublimetext.com/). The full version isn't free, but it is nagware,
so you can still use it without paying $80. Has lots of hotkeys for quickly editing blocks of text,
multiple cursors, multi pane editing, macros, and looks pretty.
- [Visual Studio Code](https://code.visualstudio.com/). A promising code editor created by Microsoft.
It is free and [open source](https://github.com/Microsoft/vscode). A great alternative to sublime.
- [Atom](https://atom.io/). Looks pretty like Sublime Text, but is totally free.
Has a built in package manager, multi pane editing, and is highly themable with css/java script.
Powered by the Electron framework.
- [Neovim](https://neovim.io/). Though I would definately not recomend it to everyone right out of the gate,
I (Carl) am an avid fan of the Vim text editor. It has a steep learning curve,
but once you learn this modal text editor, you won't look back. Neovim is the most current iteration
of the Vim/Vi text editor, and is a complete refactoring of the vim code base,
and adds support for asynchronous plugins in many different languages. Don't use the original Vi;
It's old and lacks too many features to be viable compeditor to the editors mentioned above.
Neovim can also be embeded in other text editors such as Atom, so you can have a powerfull front end/ui,
as well as a powerfull modal backend for text manipulation. Talk to Carl if you're interested in Vim.
- [Emacs](https://www.gnu.org/software/emacs/). Like my vim recomendation, Emacs if a very powerfull
but very difficult to use text editor. In fact, I suspect it is the most powerfull of all text editors,
but I haven't used it much. There is a saying about emacs that you start the day by opening emacs,
and you don't leave it untill the day is done. Everything can be done from emacs, and I wouldn't be
surprised if someone has made an internet browser that runs in it. Try it if you want, but you'll be on your own!


The last two may be fun to learn as a side project, but you will likely find yourself more productive
to start with the first few. IDE's such as Eclipse, Codeblocks, Visual Studio are also fine,
Just make sure you don't commit hidden project files to git.

## Unix CLI
While this isn't a hard requirement, I recomend that you become familiar with the command line interface(CLI).
While arguably a relic from the 70's command line interfaces are still widely used in everything
related to software development. CLIs can be used in low resource embeded computers,
and for controlling remote servers any where in the world. I already preached about CLIs
in the previous section, so just take my word for it being a usefull skill to have.
If you're on Mac, the Terminal program is a native Unix CLI interface. Linux users should
be at least familiar with how to get to the command line in their distribution.
Windows is not a Unix based operating system, but there are quite a few work arounds.
The build in command prompt is simmilar, but not the same. If you have Windows 10,
probably the best solution to use is Bash on Windows, or the Linux Subsystem for Windows.
[Here](https://msdn.microsoft.com/en-us/commandline/wsl/about) is how to get started.

Another option that has been around for a while is [Cygwin](https://www.cygwin.com/).
Keep the installer around, because that is how you install more packages.

If none of those solutions work or you just don't like them, you can also run linux
in a virtual machine. This eats up a lot of resources, and will usually run slowy,
but it provides a full linux environment that is separate from your host computer.
[Virtual box](https://www.virtualbox.org/) is a popular virtual machine.

I would like to write a tutorial on the command line, but it will take some time
to plan out and write. For now, here are some resources:

[http://ryanstutorials.net/linuxtutorial/commandline.php](http://ryanstutorials.net/linuxtutorial/commandline.php)

[https://web.archive.org/web/20130926213426/http://nixsrv.com/llthw](https://web.archive.org/web/20130926213426/http://nixsrv.com/llthw)

[http://www.tutorialspoint.com/unix/](http://www.tutorialspoint.com/unix/)



## Version control
You will also need to know how to use Git. [Here](gittutorial) is a page on
getting started with git.
Once you are comfortable with using git, go [here](gitworkflow) to learn out git workflow
(currently only really used for roveberrypy).

## Rover Frameworks
The [Software wiki page](https://github.com/UofSSpaceTeam/usst-docs/wiki/Software) has links to all the documentation for each software project we
are working on.
