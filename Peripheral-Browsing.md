## Introduction

A peripheral browser lets you quickly view the formatted register-level contents of the peripheral blocks on a target microcontroller under debug.  Currently, VSCode-Maxim does not feature a true peripheral browser.  It would require a VSCode extension, which is in the pipeline eventually, but at the moment the recommended way to do this is with watch expressions.  

Ex:

![image](https://user-images.githubusercontent.com/38844790/177819220-b9524b70-b279-4b16-bdb0-da37e1a1f556.png)

You can set watch expressions for all registers.  For example, the sysctrl register below.
Adding `,b` lets you print out the value in binary, and `,x` prints the value in hex.
You can also do logical operations inside the watch expression.

![image](https://user-images.githubusercontent.com/38844790/177819247-ccf90782-e1e6-44f2-8605-c39fc15c09a6.png)

You can also set register and variable values through these same watch-points.  (Right click -> Set Value)

It's a little more of a manual effort, but this is current solution for advanced peripheral browsing.  It should be noted that the debugger's watch-points are contextual, meaning that its symbol look-ups will depend on its currently active point in your program.