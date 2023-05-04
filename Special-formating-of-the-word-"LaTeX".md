# LaTeX
[[https://github.com/Vitharana/Latex/blob/main/Images/LaTeX_logo.svg.png | width = 400px]]

***

The above word has a very using formatting style if you have noted. It can be achieved inside our document by using a specific command.

Lets see the code for recreating this specific formatting.

```
\documentclass[11pt]{article}

\begin{document}

\LaTeX

\end{document}
```

The command 
```
\LaTeX
```
is used to create this uniquely formatted word note that this word has to be typed with the capital and simple letters exactly as shown to get the result.

![](https://github.com/Vitharana/Latex/blob/main/Images/Screenshot%202023-05-04%20172851.png)

Lets edit the code a little to include the **"LaTeX"** word with the specific formatting in the middle of the text.

code:
```
\documentclass[11pt]{article}
\begin{document}
The word LaTeX with specific formatting \LaTeX is shown here

\end{document}
```

Here the word LaTeX appears with correct formatting but it will lack the space and the resulut is already binded with the word "is"

![](https://github.com/Vitharana/Latex/blob/main/Images/Screenshot%202023-05-04%20173505.png)


***

In order to prevent the command from getting combined with the text we have to modify our code a little bit by adding a **\** after the end of the 
**\LaTeX** command

The modification is as follows:
```
\LaTeX\
```
The completed code will look like the following:
```
\documentclass[11pt]{article}
\begin{document}
The word LaTeX with specific formatting \LaTeX\ is shown here

\end{document}
```
When the **Recompile** button is pressd the following output with the intended spacing will be available as the pdf output

![](https://github.com/Vitharana/Latex/blob/main/Images/Screenshot%202023-05-04%20174233.png)


