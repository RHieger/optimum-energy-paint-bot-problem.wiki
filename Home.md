# Optimum Energy Paint Bot Problem

## Proposed by Landon Scrhopp

This repository, as stated in the README, contains all the development code and documentation related
to my solution of the **_Optimum Energy Paint Bot Problem_**.

As stated in his original instructions the problem is outlined as follows:

> Let’s say there’s a robot moves around a 10x10 square grid. The robot takes four directions: up,
down, left and right. Every time the robot passes over a space in the grid, it paints it.

> Write a problem that outputs the following:

> 1. The final location of the robot on the grid.
> 1. How many spaces were painted by the robot.

> The problem should take one argument, a file path, that contains the directions above separated
by newlines. For example, an input file could look like this:

> down  
> right  
> down  
> down 
> up  
> right  
> down 
> left  
> left  

### My Chosen Technology Stack

1. JavaScript adhering as closely to the ECMAScript 2019 standard as is possible
1. Node.js

The end product will be a CLI-based application.

### Wish List

Time permitting, I will create a web-based application, implemented using

- HTML
- CSS (possibly including CSS transitions)
- Flexbox and/or CSS Grid

The development process began with some [Initial Questions and Answers]().

**My Questions to Landon:**

1. What form should this program take? Do we want a web page that shows a bot character traversing a 10 x 10 grid and then reports the final position of the bot and how many squares it painted? I can certainly style a 10 x 10 grid and find some icon to use as the bot among public domain sources. But I’m not sure this would make sense. Or do we want a standalone program with text output only?  

1. I would assume that if there is a 10 x 10 grid, the amount of squares painted would be 10^2 or 100, but I’m not sure that this would be right? Are we assuming that the bot paints all the squares, or would this number be variable?  

1. Is there an assumed starting square (e.g. top left, bottom right, top right or bottom left) or is this random?
The problem calls for an input file, which, I would assume, given my current focus on JavaScript and NodeJS, would require a NodeJS application. But again, I’m not sure what purpose this input file would serve. Does the program read from this file to determine which direction the bot travels?

During my development cycle, I have consulted some of the resources outlined below:

### [JavaScript Resources]()

### [Node.js Resources]()

### [FlexBox Resources]()

### [CSS Grid Resources]()

***

[Return to Repository Index](https://github.com/RHieger/optimum-energy-paint-bot-problem)  

