Hello!

So I recently made particle and emitter components that reside in the `com.solarlune.bdxhelper.components.particles` path. It functions similarly to my BGE X-Emitter module. It's a fairly simple approach to a particle system that also uses components on the part of the particles to minimize work on your PART (haha). Here's a simple example of how it's used:

```java
Emitter pe = new Emitter(this);    // Create a new Particle Emitter
pe.addTemplate("ParticleSquare");  // Adds a type of particle to spawn.
components.add(pe);                // Add the Emitter component to the object. Done!
```

That's all that's necessary to actually get the system up and running and spawning particles. Defaults are set up in the System automatically, so from here, you can customize the particle system by simply editing its fields, like so:

```java
pe.gravityDirection = scene.gravity();
pe.windDirection.x = 0.5f;
```

##Properties

###Fields

Read the below as: Field Name - Field Type - Field Description

- windDirection - Vector3f - The direction of the wind (constant force).
- gravityDirection - Vector3f - The direction of gravity (additive force).
- spawnOffset - Vector3f - What offset from the object center particles spawn.
- spawnRandom - Vector3f - A random range in which particles can spawn.
- startingVelocity - Vector3f - The starting velocity for particles that spawn.
- friction - float - A linear friction that is applied on particles every frame.
- minLife / maxLife - floats - The minimum and maximum amount of time a particle can be alive.
- minSize / maxSize - floats - The minimum and maximum sizes particles can spawn as.
- spawnNum - int - How many particles to spawn at a time.
- maxNumParticles - int - How many particles maximum are allowed to exist at any given time.
- colorStages - ArrayList<Vector4f> - What color stages the particles pass through.
- halo - boolean - If the particles spawned should rotate to face the camera or not.

### Functions

- addTemplate(String particleName) - Used to add a template object for the System to spawn. If there's more than one template added, the system will choose to spawn randomly from one of the available ones. The name provided should be the name of the particle object in Blender that you want to be a particle. It should be facing upwards (+Z) if you plan on using Halo to have the particles face the camera (which is default).

- spawnTime(float spawnTime) - How long the System should wait to spawn a particle.

## Color Stages

Color stages are a bit of a special different attribute of the Emitter. Basically, as a particle lives its life, it can change colors. You can control which colors it passes through by simply adding to the emitter's `colorStages` ArrayList. So, to color all particles yellow, you would just add a Vector4f with XYZW standing in for RGBA:

```java
pe.colorStages.add(new Vector4f(1, 1, 0, 1));  // Particles start off yellow...
```

If you then wanted the particle to fade out as it dies, you add another one with the alpha component set to 0:

```java
pe.colorStages.add(new Vector4f(1, 1, 0, 1));  // Particles start off yellow...
pe.colorStages.add(new Vector4f(1, 1, 0, 0));  // ... And then fade out as they live.
```

... And so on for as many stages as you want colors in the particle's life.