# Initial Development Questions and Answers

## My Questions to Landon

1. What form should this program take? Do we want a web page that shows a bot character traversing a 10 x 10 grid and then reports the final position of the bot and how many squares it painted? I can certainly style a 10 x 10 grid and find some icon to use as the bot among public domain sources. But I’m not sure this would make sense. Or do we want a standalone program with text output only?  

1. I would assume that if there is a 10 x 10 grid, the amount of squares painted would be 10<sup>2</sup> or 100, but I’m not sure that this would be right? Are we assuming that the bot paints all the squares, or would this number be variable?  

1. Is there an assumed starting square (e.g. top left, bottom right, top right or bottom left) or is this random?
The problem calls for an input file, which, I would assume, given my current focus on JavaScript and NodeJS, would require a NodeJS application. But again, I’m not sure what purpose this input file would serve. Does the program read from this file to determine which direction the bot travels?

## Landon's Answers

Here are my answers:

1. This problem should be a CLI program. You should be able to call it with an argument for the file you want to take in like this: `paint-bot directions.txt`. You don't need to show the 10x10 grid, although you can output something if you'd like. Feel free to do more if you'd like, but it's not required.  

1. The number of squares that are painted will be determined by the directions that your program is given. Every time the paint bot travels over a square, it paints it. Your program should output the number of squares that were painted.  

1. Let's say the robot starts at 0,0 in the top left corner.  

1. If you're doing the problem in JavaScript, then it would require Node.js. The program should read the file.

***

[Return to Wiki Home](https://github.com/RHieger/optimum-energy-paint-bot-problem/wiki)  
