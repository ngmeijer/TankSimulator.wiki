<h2>Component-based system design</h2>

To have a structured codebase from the start to make the rest of the development cycle of 5 months as easy as possible, I designed a component-based hierarchy. One of the requirements I set for myself was that I could reuse every component (if relevant. For example, a camera controller is not relevant for AI agents since they do not have a camera) for other tank entities. I should be able to attach a “shoot component” on both the player and an enemy instance, so it is important to make the component as generic as possible. 

<br>
While developing the components, I found that it started to become harder to work with. Because there were different “states” the tank could be in, it was very hard to properly organize what input should be accepted (for example, to prevent the tank from being able to drive while it already exploded into a million pieces). I quickly realized there should be a system in place to handle these transitions, so I started working on a Finite State Machine. Again, it should be as reusable as possible. I wrote the FSM into a template-format, so I could create a “tank-FSM”, a “camera-FSM”, and a “HUD-FSM”. This made all logic incredibly easy to organize, and access (but only when I need to) and prevents writing the same logic multiple times. 

![Picture1](https://github.com/ngmeijer/TankSimulator/assets/58357808/d11d7851-b0b3-48b3-98e3-ab0b423ef12c)

![Picture2](https://github.com/ngmeijer/TankSimulator/assets/58357808/93fc15fb-7ee1-4ffd-a321-e43adebbde0d)

<h2>Movement system</h2>
I started out developing this system with the ambition to simulate real-life tank tracks as closely as possible. With a special type of collider in Unity, which is “WheelCollider”, I would be able to create a tank track similar to the example in Figure 3. The wheels inside the track would respond to terrain changes, due to the suspension system. The only thing different would be that the WheelColliders would also be the contact point to the ground, rather than the track. In a real tank, the front and rear sprockets are ”powering” the track, which then makes contact with the ground. Due to that friction, the tank can move.

![Picture4](https://github.com/ngmeijer/TankSimulator/assets/58357808/ac5fe3d6-1f80-47d3-a602-f20b0a3412e0)

<br>
However, during a large part of the development, I struggled with making the WheelColliders behave the way I expected them to. The tank wasn’t even able to rotate properly. The way tanks handle rotation is to move the track opposite the tank is trying to move towards. For example: if the tank should rotate clockwise (so to the right), then the track on the left should be activated. Optionally, the track on the right can be reversely activated to create a stronger rotation force. This is how I tried it with the WheelCollider approach as well, but it did not work as expected. What happened was that it would either barely move at all, or the tank would need to travel a very large distance forward before having rotated the desired angle on the Y-axis. 
<br>
Another reason why I struggled with implementing this WheelCollider approach was that, no matter how much research I did, I couldn’t wrap my head around the WheelCollider parameters that could be customized. Think of variables such as “Extrenum Slip” and “Extrenum Value”, and how they influenced each other. I spent too much time trying to find a balance between these values. 
<br>
Since one of my learning goals was to improve my editor scripting skills, I worked on a custom editor window (so a separate window, not buttons and other GUI elements attached to a component). In “Figure 4 Custom tank editor”, you can see what the window looks like. As you can see, the most part is related to the Wheel Colliders.
<br>
However, I decided to greatly simplify the whole movement component, and just resort to just adding forces to the Rigidbody of the tank. When I look at how much time I spent on the movement part of the tank, I spent way too much time developing it. I suppose that is a lesson for future projects. 
Scrapping the Wheel Collider-related functionality also makes most of the editor window obsolete. I still learned a lot from designing/writing this editor window though. 
When driving the tank, the FOV is widened to provide more visual feedback and add “juice” to the experience.

![image1](https://github.com/ngmeijer/TankSimulator/assets/58357808/74f3a90d-0229-49a2-8dc6-6afd84fc8fc3)

<h1> Camera controllers </h1>
As I was doing my research, I noticed many games had different (or multiple) camera views. In the beginning, I had 3 different views, which would be: 
<br>
-       3rd person
<br>
The camera follows the tank at a set distance and can rotate a full 360° around the tank, as well as a limited range of motion on the x-axis. This will likely be the camera view that players use the most, to navigate around the scene and shoot relatively nearby targets. For this camera view, I did my best to visualize how the camera worked, by showing the boundaries for movement, and how it relates to the barrel
<br><br>
-	1st person
<br><br>
A camera placed on any of the 4 positions marked in Figure 5, is unable to move by itself. It was an attempt to mimic reality, but it wasn’t a gameplay element I had any use for. That is why I decided to remove it, improving gameplay quality by decreasing complexity, at the cost of decreasing realism. 
<br><br>
-	ADS
<br>
A camera is placed right above the barrel, which follows the y-rotation of the turret, and the x-rotation of the barrel. The player can zoom in using the right mouse button up to 5 times. This is done by decreasing the FOV, rather than physically moving the camera to a position in the distance. This would have introduced issues, such as moving into walls, being able to see behind walls and other edge cases that could not be solved which is why I changed it to FOV adjustments. To make zooming feel better, I let the camera lerp between its current FOV and the new FOV. This makes the transition feel less instant and much smoother. 
This camera view should be used to target enemies at larger distances since the zooming ability helps with hitting those targets with high accuracy. 

![Picture5](https://github.com/ngmeijer/TankSimulator/assets/58357808/935bac70-3225-471d-b283-228da12e8a78)
