<h2>Behaviour tree</h2>
A way to design AI behaviour, using a tree-like structure. The tree is built from a set of different node types. There is one “root node”, from which all other nodes are run. In my implementation, 2 different composite node types are being used.

* 	Sequence node: all child nodes have to return SUCCESS. Otherwise, if any child returns FAILURE, the node fails and stops checking the child nodes, and returns FAILURE itself.<br>
* 	Selector node: if any child node returns SUCCESS, the node stops looping through the children and returns SUCCESS itself.

<h2>Wheel collider</h2>
A special collider for vehicle wheels [2]. Wheel collider is used to model vehicle wheels. It simulates a spring and damper suspension setup, and uses a slip based tire friction model to calculate wheel contact forces.
Wheel's collision detection is performed by casting a ray from center downwards the local y-axis. The wheel has a radius and can extend downwards by suspesion distance amount. 
The wheel is controlled with motor torque, brake torque and steer angle properties.
Wheel collider computes friction separately from the rest of physics engine, using a slip based friction model. This allows for more realistic behaviour, but makes wheel colliders ignore standard PhysicsMaterial settings. Simulation of different road materials is done by changing the forwardFriction and sidewaysFriction based on what material the wheel is hitting.

<h2>Mildots</h2>
A MIL-Dot reticle refers to a standard, specific pattern of duplex crosshair reticles with four small 0.25 mil diameter dots placed along each axis. These dots are arranged to allow for range estimation. A trained user can measure the range to objects of known size, determine the size of objects at known distances, and compensate for both bullet drop and wind drifts at known ranges with a MIL-Dot reticle-equipped scope [3].

![Picture18](https://github.com/ngmeijer/TankSimulator/assets/58357808/1a8cbe51-d8b5-4fdb-b7f9-3718d255ffc3)

<h2>Drag coefficient implementation</h2>

```private void UpdateShellsVelocity()
{
    foreach (Shell currentShell in _firedShells)
    {
        double deceleration = GetDeceleration(currentShell.RB) * Time.deltaTime;
        currentShell.RB.velocity -= currentShell.RB.velocity.normalized *    (float)deceleration;
    }
}

private const float AIR_DENSITY = 1.2f;
private const float SHELL_FRONTAL_AREA = 0.035f;
private const float DRAG_COEFFICIENT = 0.1f;

private static double CalculateDragForce(Rigidbody rb) => DRAG_COEFFICIENT * 0.5f * AIR_DENSITY * Mathf.Pow(rb.velocity.magnitude, 2) * SHELL_FRONTAL_AREA;

private double GetDeceleration(Rigidbody rb)
{
    double dragForce = CalculateDragForce(rb);
    Vector3 currentVelocity = rb.velocity;
    Vector3 inverseVelocity = currentVelocity.normalized * -1 * (float)dragForce;
    double deceleration = currentVelocity.magnitude - inverseVelocity.magnitude;

    deceleration /= rb.mass;

    return deceleration;
}
```

My implementation of the drag coefficient formula. For every shell that has been fired and is still active, the drag force is calculated and applied to the current velocity. A mechanical engineering student/friend explained the formula as I am not very skilled in physics/math so I asked him for help, after which I did my own research and attempt at implementing it. Eventually, he helped me a bit with the implementation.

<h2>Bibliography</h2>
