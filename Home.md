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

[[https://github.com/Vitharana/Latex/blob/main/Images/overleaf_wide_colour_light_bg.svg|width=200px]]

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
