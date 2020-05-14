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
	implementation 'com.github.alyrow:box2d-light-particle:v1.0.0'
}
```

## Use

Now in your initialisation method make sure you initialised your box2D world and box2D lights:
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

## Nexts steps

* Play with variables
* [Documentation](Documentation)