# The World

First thing we do is to create and prepare a **Dynamic World** which consists of the following steps:

1- build a **broadphase**: ```btDbvtBroadphase()```

2- set up **configuration**: ```btDefaultCollisionConfiguration()```

3- set up a **dispatcher** by using the previously setup configuration: ```btDefaultCollisionConfiguration(collisionConfiguration)```

4- create the object of actual physics solver: ```btSequentialImpulseConstraintSolver```

Next we create some **collision shapes**. Then we cast the collision shapes upon the some **rigid bodies**. The final step is to step the simulation using ```dynamicWorld.stepSimulation(timeStep,maxSubStep,fixedTimeStep)``` routine.

# Broadphase:

The broadphase algorithm quickly computes an approximate list of object pairs that collide with each other. It then uses a more accurate method to refine the list and only include the objects that actually collide with each other. There are a number of broadphase algorithms available in Bullet Physics: 

* Dynamic AABB Tree (**btDbvtBroadphase**): It is very well optimized and a very good general purpose broadphase. It handles dynamic worlds where many objects are in motion, and object addition and removal is faster than SAP
* Sweep and Prune (**btAxisSweep3** and **bt32AxisSweep3**): This is also a good general purpose broadphase, with a limitation that it requires a fixed world size, known in advance. This broadphase has the best performance for typical dynamics worlds, where most objects have little or no motion.

# Rigid bodies:

Rigid bodies are the objects that move in the simulation (or in the world). <br>
Rigid bodies are divided into:

* dynamic rigid bodies: that move in the simulation
* static rigid bodies: that are static in the simulation

Dynamic rigid bodies should have **collision shape**, mass, and inertia so their shape cannot be something like a plane or a static triangle mesh. 

Static rigid bodies do not need the mass and inertia so they can have a collision shape like a plane or a static triangle mesh.

### Rigid body is dynamic if and only if mass is non zero, otherwise it is static  ###

# Collision shapes:

Collision shapes don't have a world position, they are attached to collision objects or rigid bodies. Having fewer collision shapes help with saving the memory.

Some collision shapes, such as a plane shape or static triangle mesh don't have a finite volume or an inertia tensor, so they should only be used with static rigid bodies. In order to define a large amount of **static environment**  we use ```btBvhTriangleMeshShape``` and maybe ```btHeightfieldTerrainShape```

## Dynamic primitive shapes ##
There are some primitive collision shapes that have specialized collision algorithms that are very fast:

* **btSphereShape**: A very fast and simple shape.
* **btBoxShape**: A cuboid shape, the length in each dimension can be chosen arbitrarily.
* **btCylinderShape**: A cylinder much like the box shape.
* **btCapsuleShape**
* **btConeShape**: A cone pointing along the given axis with the point at (0,0,0)
* **btMultiSphereShape**

## Mesh collision shapes ##
* **btConvexHullShape**: good for creating arbitrary shape dynamic objects
* **btConvexTriangleMeshShape**: good for creating arbitrary shape dynamic objects
* **btBvhTriangleMeshShape**: A static mesh that is comprised of arbitrary triangles. These can have many triangles and still be fast because of the internal hierarchal implementation. Don't be afraid to batch static scenery geometry together to reduce the work in the Broadphase. Building the initial tree can take some time. If this becomes a problem the tree can be serialised to disk in advance and loaded quickly with btOptimizedBvh::deSerializeInPlace, see Demos/ConcaveDemo/ConcavePhysicsDemo.cpp
* **btHeightfieldTerrainShape**: A static mesh that is optimised for and described by the surface of a height map.
* **btStaticPlaneShape**: A static plane that is solid to infinity on one side. In other words, this means that the dynamic rigid bodies can only exist in one side of the static planes and the planes are not symmetric on both sides. Several of these can be used to confine a convex space in a manner that completely prevents tunneling to the outside. The plane itself is specified with a normal and distance as is standard in mathematics.

# Selective Collision:
Bullet provides two easy ways to ensure that only certain objects collide with each other: **masks**, and **nearcallbacks**. Mask-based collision selection performs better and a lot simpler to use.

## Filtering collisions using masks ##
assume that you have 4 types of collision in your application, then you write a piece of code like this

```
#define BIT(x) (1<<(x))
enum collisiontypes {
    COL_NOTHING = 0, //<Collide with nothing
    COL_SHIP = BIT(1), //<Collide with ships
    COL_WALL = BIT(2), //<Collide with walls
    COL_POWERUP = BIT(3) //<Collide with powerups
}

int shipCollidesWith = COL_WALL;
int wallCollidesWith = COL_NOTHING;
int powerupCollidesWith = COL_SHIP | COL_WALL;
```
After setting these up, simply add your body objects to the world as normal, except as the second and third parameters pass your collision type for that body, and the collision mask.