This project started as a school assignment, in which I'd had to create an Android application that could "roll" a die. Basically if you'd move around the phone, at a certain threshold of changing direction the die's face would randomly change into a new value.

On itself, this assignment was fairly easy to do, _which of course meant I had to overkill it somehow..._

In the assignment, the output of the die was merely a changing picture. Value changed to 3? Change the picture to a die with 3 dots. I found that quite lame to be honest.
Which meant I chose to use a physics engine instead.
And of course in 3D. I mean, if we're over-killing already, lets keep going a bit.

***

Now, because I wanted to render some 3D objects, I needed a graphics engine, or, a framework that could display 3D graphics. For this, I wanted to use OpenGL, as I had some starting experience with it.
I could've used something like Unity, but, 

1. That's way too easy
2. I still wanted to learn/use c++ and keep it the main language of the project
3. I wanted to use the physics engine by myself, not have it done automatically with, for example, Unity.

**So the plan is to create a physics world, rendered with OpenGL, in an Android phone, that contains a die that will get bounced around as I move my phone, and somehow make it a bit realistic**

The school assignment is long overdue, though. However, I still wanted to continue and finish this project as well.