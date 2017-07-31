# Create shapes
* **btStaticPlaneShape** (const btVector3 &planeNormal, btScalar planeConstant) : returns shape object. planeNormal is the direction normal to the plane. planeConstant is the offset from the origin in that direction.

* void btTransform::**setIdentity**(): set a transform to identity.

* void btTransform::**setOrigin** (const btVector3 &origin): set the translation element in the transform

# Manipulate rigid bodies

* void btRigidBody::**setMassProps**(btScalar mass, const btVector3& inertia): changes the mass and inertia properties of an already existing rigid body.
* void btCollisionObject::**setActivationState**(int newState): This command sets the activation state of an object. When an object is deactivated its collision state is not updated anymore. However, it is allowed to move. So make sure to turn it off for object that are not moving very much.