| Evaluation 1  | Evaluation 2  | Evaluation 3  | Final presentation  |
|---|---|---|---|
| [Eval1](https://www.youtube.com/watch?v=MZfnDB9sM3g)  |  [Eval2](https://www.youtube.com/watch?v=_fXscsjpiMA) |  [Eval3](https://www.youtube.com/watch?v=HcJr45zD4Rw&t=2s) |  [Final](https://www.youtube.com/watch?v=ITdlOovZkM8) |

<h2>Evaluation 1</h2>
During the first 4/5 weeks, I brainstormed and expanded on several concepts, from which I eventually chose the tank simulator. After doing research, I started working on a very rough prototype. I made a simple camera controller with 3 (later to be reduced to 2) camera views. The turret can be controlled by moving the mouse, and the barrel by scrolling the mouse wheel.  
The move component & physics values of every tank in the scene can be edited through the custom editor. I also worked on a mechanic that allowed the firing of tank shells, but it was still very much in the early stages and the shells did not have any effect on the surface they impacted with.
On [this page](https://github.com/ngmeijer/Minor-Skilled-Notes/tree/main/Obsidian%20Mind/Minor%20Skilled)
you can find all the concepts, research, design documents and QA feedback I have written down. 

<h2>Evaluation 2</h2>
At this point, I had designed a small level in which the player was able to move around. I also enormously improved the aiming system, as well as the turret control component. Rather than instantly rotating the turret, the camera now looks at an invisible “target look at”, which rotates instantly. That is also the target the turret is rotating towards. This way feels and looks better than rotating the turret in an instant.
During this period, I worked on a range-finding system which ended up getting scrapped. It did not work out the way I planned so I decided to not waste any more time trying to fix it.<br>
Another main aspect I spent a lot of time on during these weeks was a damage registration component system. Refer to “Damage registration system” for a detailed explanation of this component.<br>
To organize all these components and streamline the logic to a centralized place, I converted the existing (messy) codebase into a Finite State Machine. This allowed me to organize logic much better into classes that only get activated if certain conditions are met. 

<h2>Evaluation 3</h2>
These weeks, I almost exclusively worked on an AI behaviour tree. I combined the behaviour tree with the previously mentioned Finite State Machine so that I could reuse all of the component logic I made for the player. For example, a Shoot Component is attached to both the player and the agent. The agent can access that component through the state returned by its state switcher.

<h2>Final presentation </h2>
In the last part of my minor, I spent almost all of my time polishing, fixing bugs and adding missing functionality. And of course, writing this report took a lot of time as well. I did my best on designing comprehensible flowcharts/UML diagrams and other visualizations, so it is easier for “outsiders” to get an understanding of how my project is built, and how the classes communicate with each other.