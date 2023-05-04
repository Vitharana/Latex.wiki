Welcome to the Latex wiki!
[[https://github.com/Vitharana/Latex/blob/main/Images/LaTeX_project_logo_bird.svg.png |width = 500px]]
# LaTex
This is a professional documenting tool that we could use to make better documents. The final output will be a pdf, here we use commands to format the document and the pdf will be created accordingly

There are two options to work with latex
1. Online
2. Offline

In this tutorial we are focusing on using the Latex online to get you started

## LaTex Online
Getting started with latex is simple as we have have a tool called **overleaf** that we can use to make online documents that even allow us to add collaborators and work together online.

[[https://github.com/Vitharana/Latex/blob/main/Images/overleaf_wide_colour_light_bg.svg|width=700px]]

To use this tool we have to create an account:

[https://www.overleaf.com/register](https://www.overleaf.com/register)

Add the email and password and make an account 

[[https://github.com/Vitharana/Latex/blob/main/Images/Screenshot%202023-04-30%20231921.png|width=400px]]

### Next Step is to make a blank project

***


[[https://github.com/Vitharana/Latex/blob/main/Images/Picture1.png|width=400px]]

**Add a name for the project**

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture3.png|width=450px]]

**Next click on create**

***

Following screen shows the basic layout in overleaf

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture4.png|width=1000px]]

***
In the view you can see the **recompile button**

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture5.png|width=400px]]

This button is used to run the code and generate the pdf , whenever the code is modified you need to manually click on this button to refect the changes to the pdf output, automatic update for the output is not available, so use the recompile button when ever you change the code.

By default when you created the new project you will get the following basic code
```
\documentclass{article}
\usepackage{graphicx} % Required for inserting images

\title{my document}
\author{vitharana1996 }
\date{April 2023}

\begin{document}

\maketitle

\section{Introduction}

\end{document}

```
Hitting the recompile button without a code or a code with errors will result in a compile error and may not generate the pdf properly

## Basic document format
In the code editor commands are used to produce the latex outputs
the commands start with **\** (back slash)

If you look at the default sample code that I have provided above you can see the following code line
```
\documentclass{article}
```

This command accepts several arguments that defines the what your document is :

More arguments could be added by using the following expanded command if necessary,
the expanded similar command is as follows:

```
\document[]{}
```

The arguments or the options for creating the document are passed inside the square [ ] and the curly { } brackets.

possibilities:

```
\document{}
```

```
\document[optional]{}
```

If you start typing the commands manually there are some auto complete command suggestions that  you could select

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture6.png|width = 700px]]

**Arguments for square [ ] brackets**

The arguments to be passed inside the [ ] are optional you can avoid adding these square brackets [ ] at all or you can even add them and leave
the inside blank.

These optional arguments can be used to set the default font size for the document, by default the font size is 10pt
mostly a common font size for most of the documents is 11pt so you can change the font size by using this optional argument.

```
\documentclass[11pt]{article}
```

Note that only 10pt, 11pt and 12 pt is supported by the standard document class

**Arguments for curly { } brackets**

These arguments are important to be passed it defines the type of the document that you intend to create different options are available for you to use inside the curly brackets as follows:
* article (by default this option allows us to create a normal document)
* beamer (this option is used to create some document similar to a presentation with slides)
* exam (used for making exam papers and typeset questions)

You can also view some possible options as it will be suggested automatically 

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture7.png | width = 700]]

## Starting a simple document
The basic code is as follows you can type the following in the overleaf code editor and use the recompile button to see the result

```
\documentclass[11pt]{article}
\begin{document}
sample text

\end{document}


\end{document}
```
![](https://github.com/Vitharana/Latex/blob/main/Images/Picture8.png)

The following code will produce a document with "sample text" on it, note that some commands work like html tags where they have to end once declared so they work as pairs
the document class is an example so when you add those commands you need to add the ending command and use the other code statements in-between the start and the end.

```
\documentclass{article}

%other code 1
%other code 2

\end{document}
```

**\%** denotes a single line comment in latex

When you edit latex documents its always aa better to recompile often once you have made a change to avoid errors in the code accumilating as it would be very hard to debug later.

As you have now made your simple document you can view your projects by clicking the home button.

[[https://github.com/Vitharana/Latex/blob/main/Images/Picture9.png | width = 400px]]

In this view you can see the projects that you have created, edit them or even download them.
You can also start a new project using this window.

![image](https://user-images.githubusercontent.com/25489564/236134137-a31d696e-5205-493e-9cc5-17a8ac9602ab.png)

Thanks for following up !
