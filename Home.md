rpgle-repl is a REPL tool for the RPG language on IBM i. A REPL (Read-Evaluate-Print-Loop) program allows you to code small snippets and get immediate feedback on their execution.

# Why rpgle-repl?

Some of my most frequently asked questions are "_how do these `%BIF`s (built in functions) respond to different inputs?_" and "_how do I write a free-format equivalent to this fixed format code?_". To answer them, I would inevitably write a small program, set a breakpoint, and run it in debug to evaluate whichever variable I cared about at runtime.

rpgle-repl streamlines this process - not only automatically compiling snippets of code, but also dynamically recording changed variables and displaying the results on screen.

Check out this basic example:
![Short GIF of REPL evaluating various values](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/repl-in-action.gif?raw=true)

Thanks for visiting!

![Example of REPL showing results detailing the repo details](https://github.com/tom-writes-code/rpgle-repl/blob/main/.github/readme-media/rpgle-repl-details.png)

# Getting started

* Install and Launch [repl](https://github.com/tom-writes-code/rpgle-repl/wiki/Installation-and-Launch)
* Philosophy and [technical overview](https://github.com/tom-writes-code/rpgle-repl/wiki/Technical-overview)
* The [main features](https://github.com/tom-writes-code/rpgle-repl/wiki/How-to-use)
* Navigating the [repl interface](https://github.com/tom-writes-code/rpgle-repl/wiki/Navigating-the-screen)

# Acknowledgements

* [@martintosney](https://github.com/martintosney) - for ceaseless encouragement and feedback as `repl` took shape, and taking entire responsibility for finding a way to deploy it
* [@martintosney](https://github.com/martintosney), [@G-Goldstein](https://github.com/G-Goldstein) and [@burns238](https://github.com/burns238) for neverending cups of tea and being my earliest test subjects