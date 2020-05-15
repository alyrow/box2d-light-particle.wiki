# DOCUMENTATION

## Particle system
`ParticleSytem`

This class create a particle system for manage your particles.

### Using:

```java
public ParticleSystem(int type, World world, Camera camera)
```
`type`: Particles type. See [Particle types](#particle-type)

`world`: If you want collisions between particles and others object put your box2D world. If not put `null`.

`camera`: For show particles and calculate if particles are outside the screen.

### Methods:
```java
public void setTexture(ParticleTexture texture)
```
Set particles texture through [`ParticleTexture`](#particle-texture) object.
Only works for TEXTURE and HALO type. See [Particle types](#particle-type)

```java
public void setRules(ParticleRules rules)
```
Set particles rules. See [`ParticleRules`](#particle-rules)

```java
public void setPhysicManager(PhysicManager physicManager)
```
Set particles physics. See [`PhysicManager`](#physic-manager)

```java
public PhysicManager getPhysicManager()
```
Get particles physics. See [`PhysicManager`](#physic-manager)

```java
public void setParticlesPosition(float x, float y)
```
Set the first position of particles. If you modify this, it won't affect existing particles but futures.

```java
public void dispose()
```
Free memory

```java
public void render()
```
Render particles

```java
public void enableBlending()
public void disableBlending()
public boolean isBlendingEnabled()
public int getBlendDstFunc()
public int getBlendSrcFunc()
public int getBlendSrcFuncAlpha()
public int getBlendDstFuncAlpha()
public void disableBlending(int srcFunc, int dstFunc
public void setBlendFunctionSeparate(int srcFuncColor, int dstFuncColor, int srcFuncAlpha, int dstFuncAlpha)
```
Blending functions for the sprite batch.

## Particle Type

### HALO

This particle type has a base texture. However you can set a custom texture. The difference with [TEXTURE](#texture) type is that the texture will be tinted with light color.

#### Use:
```java
ParticleType.HALO
```

### TEXTURE

For use custom texture.

#### Use:
```java
ParticleType.TEXTURE
```

### NOTHING

For only show the light.

#### Use:
```java
ParticleType.NOTHING
```

## Particle rules
`ParticleRules`

### Using:

```java
public ParticleRules()
```

### Methods:

```java
public void setLife(ParticleLife life)
```
Set life of particles with (`ParticleLife`)[#particle-life] object.

```java
public void setNumber(ParticleEmissionNumber number)
```
Set number of particles emitted with (`ParticleEmissionNumber`)[#particle-emission-number] object.

```java
public void setDuration(ParticleEmissionDuration duration)
```
Set duration of emission with (`ParticleEmissionDuration`)[#particle-emission-duration] object.

```java
public void setLight(ParticleEmissionLight light)
```
Set light of particles with (`ParticleEmissionLight`)[#particle-emission-light] object.
