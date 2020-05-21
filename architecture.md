# Design decisions

#### Language Server Protocol, or the lack of

The plugin is not using LSP and there is no plan to use it in the future. I'll try to explain 
the reasoning behind that decision here.

First, plain text editors (VSCode, Textmate, VIM, etc.) and IDE (Jetbrains editors) are
two very different categories. Text editors need aditional mechanisms to be able to create
a nice developer experience, including adding semantic to the sources, adding referencing of
symbols for nice navigation, documentation, etc, caching and indexing for fast response.

On the other side, an IDE - as the name implies (Integrated) - already has these behaviors
embedded in the software. With regard to Jetbrains, many man-hours have been invested through
years of development into the problems of indexing, referencing, etc. They have their own 
structures (PSIElements) that you must follow if you want to use the full power of the IDE.

Of course, the drawback of not using LSP is that creating a functional plugin needs more work.

Another reason is that the goal of the plugin is to work out of the box as much as possible
in the most cross platform way, it means that Windows users will have the same DX than Linux
or OSX users.

The consequence is that the focus of the plugin is to work at much as possible at the source level.
In a second pass, to improve results, we also use information from compiled typed trees (the cmt files).

Finally, these decisions give us the ability to provide multiple languages implementations easily:
the plugin works at ReasonML and OCaml source code, and embed Dune, ML4, MLG, MLL, MLY syntaxes.

#### Language

The plugin is entirely written in Java (only version 8 is supported for now).
Kotlin was not selected for two reasons: Java might be easier for people who
want to contribute occasionally, and Kotlin workflow is much slower than Java.

# Tools

When developing a functionality, two tools are very important: the PsiViewer and
the indices viewer.
 
When you start an IntelliJ instance with gradle for debuging, 
they are automatically downloaded for you and immediately available.

![The Psi viewer tool](/img/arch/psiviewer_01.png)

> The PsiViewer tool to inspect PsiElements of the generated tree from parser

>![The indices viewer tool](/img/arch/indicesviewer_01.png)

> The indices viewer tool let you verify the correctness of the indexing

# Lexer / Parser



# Other

lexer/parser
PSIElements, everything's a PSI
Indexing
Performance, stubs
Resolving: qname finder, psifinder
fakemodule
