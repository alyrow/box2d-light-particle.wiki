# Getting Started

## Installation

### External dependencies

First, `box2d-light-particle` needs `box2D` and [`box2D light`](https://github.com/libgdx/box2dlights)

### box2d-light-particle

First, ensure that you have jitpack dependencies source in your `build.gradle`:
```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
Then, add this dependencie:
```gradle
dependencies {
	implementation 'com.github.alyrow:box2d-light-particle:v1.0.1'
}
```

## Use

Now in your initialisation method make sure you initialize your box2D world and box2D lights:
```java
...
Box2D.init();
world = new World(new Vector2(10, 0), true);
rayHandler = new RayHandler(world);
rayHandler.setBlurNum(3);
rayHandler.setAmbientLight(new Color(0.1f, 0.1f, 0.1f, 0.3f));
rayHandler.setShadows(true);
debugRenderer = new Box2DDebugRenderer();
...
```
Now make sure that you have a camera with `viewportWidth`, `viewportHeight`, position `x` and `y` set:
```java
//Here it's for a tiled map with a ratio of `1/16`
camera = new OrthographicCamera(80, 40);
camera.position.set(camera.viewportWidth / 2.0f, camera.viewportHeight / 2.0f, 1.0f);
camera.update();
```
Well, we can start to use `box2d-light-particle`.
First, create rules for particles:
```java
ParticleRules rules = new ParticleRules();
```
Now add some rules: (don't forget to add them)
```java
rules.setNumber(new ParticleEmissionNumber(ParticleEmissionNumber.PER_SECONDS, 1)); //One particle emitted per seconds
rules.setLife(new ParticleLife(5, true)); //Particles life : 5s. Life will decrease when particles are outside the screen.
rules.setDuration(new ParticleEmissionDuration(true)); //Infinite duration for the emission
rules.setLight(new ParticleEmissionLightRandom(rayHandler, 128, new Color(0.37647f, 1, 1, 1), 35, 45)); //Add random light distance between 35 and 45.
```
Next, let's do simple:
If you want collisions with your particle do this:
```java
system = new ParticleSystem(ParticleType.HALO, world, camera);
```
If you don't want collision:
```java
system = new ParticleSystem(ParticleType.HALO, null, camera);
```
Now, write:
```java
system.setRules(rules);
system.setParticlesPosition(-2, 0);
```
Okay, adding some physics. First, create the physics manager:
```java
PhysicManager physicManager = new PhysicManager();
```
Set a brownian force and a random linear force:
```java
//Here I have divided by 16 because my tile map ratio is 1/16
physicManager.addForce(new BrownianForce(50/16, 100/16, 10000, 1.6D));
physicManager.addForce(new RandomLinearForce(5/16, 30/16, 0, 0));
```
Then, set the physic manager to the system:
```java
system.setPhysicManager(physicManager);
```
Finally, if you have a tiled map or something else with a custom ration (ex: 1/16)
Add this:
```java
Particle.ratio = 1/16f;
```
Now, in your `render` method, add this:
```java
...
camera.update();
world.step(1f / 60f,6,2);
system.setParticlesPosition(-2, Math.round(Math.random()*40)); //Random position
system.render();
rayHandler.setCombinedMatrix(camera.combined);
rayHandler.updateAndRender();
...
```

Well, if you run this, you will have a beautiful effect as ember particles.

## Nexts steps

* Play with variables
* [Documentation](Documentation)