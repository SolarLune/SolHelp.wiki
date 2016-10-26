BDXHelper comes with a variety of components that (hopefully) will make further use with BDX easy.

#AIDirector

The AIDirector is basically a component that runs a behavior (an AIDirection) until it's finished, and then moves onto the next one, looping back around when the list is exhausted. 

One extends the AIDirection class to create behaviors, and then add them to the AIDirector's `directions` ArrayList.

#Flash

Flash is a component that alters the color of the GameObject it's running on, flashing it in time to a specific pulse timing.

#GroundRay

GroundRay is a component that uses a ray cast to snap an object to the ground. It also contains functions to tell when an object is on the ground, what object it's currently "on", and if it has just left the ground.

#Health

The Health component is just that - a component for measuring the object's health value.

#Inventory

The Inventory component is at the moment, empty, but will manage inventories for game objects, allowing one to add things to the inventory or take them out.

#SnapAxis
The SnapAxis component is used to snap an object on an axis to a particular position. Useful for objects that need to be locked to just 2 axes.

#Type

The Type component is used to identify objects according to string-based types.

#TouchDamage

The TouchDamage component works with the Health and Type components to damage objects of another type when it touches them. If the target type specified is set to null for the TouchDamage component, it will damage any other object that has a Health component.