# Animations Library Documentation 🎨

### Home 🏠

Welcome to the Animations Library documentation!\
This library provides a powerful and flexible way to create smooth animations in Java and Kotlin applications.\
It supports various easing functions, keyframe animations, and customizable executors.

### Features ✨
- Smooth animations with configurable easing functions
- Support for keyframe-based animations
- Customizable animation executors
- Kotlin DSL support
- Java-friendly API
- Bezier curve-based easing functions
- Thread-safe execution

## Contents 📚

1. Animations
   - [Creating Animations](#creating-animations)
   - [Executing Animations](#executing-animations)
   - [Configuring Animations](#configuring-animations)

2. Executors
   - [Creating Executors](#creating-executors)
   - [Predefined Executors](#predefined-executors)
   - [Configuring Executors](#configuring-executors)

3. Easings
   - [Description](#easing-description)
   - [Creating Easings](#creating-easings)
   - [Beziers](#beziers)
   - [KeyFrames](#keyframes)

## Animations 🎬

### Creating Animations

#### Kotlin DSL
```kotlin
val animation = animation {
    from(0.0)
    to(100.0)
    config {
        duration(1.0)
        easing(Easings.CUBIC_BOTH)
        delay(0.5)
    }
    onUpdate { value ->
        println("Current value: $value")
    }
    onComplete {
        println("Animation completed!")
    }
}
```

#### Java
```java
Animation animation = new Animation(
    new AnimationConfig()
        .duration(1.0)
        .easing(Easings.CUBIC_BOTH)
        .delay(0.5),
    0.0,
    100.0
)
.onUpdate(value -> System.out.println("Current value: " + value))
.onComplete(() -> System.out.println("Animation completed!"));
```

### Executing Animations

#### Kotlin DSL
```kotlin
val executor = executor {
    fps(60.0)
    parallel(true)
    onUpdate { animations, deltaTime ->
        println("Updating ${animations.size} animations")
    }
}

animation(executor) {
    from(0.0)
    to(100.0)
}
// or you can execute as wel as in java
```

#### Java
```java
AnimationExecutor executor = new SimpleAnimationExecutor();
executor.execute(animation);
```

### Configuring Animations

#### Kotlin DSL
```kotlin
val config = config {
    duration(1.0)
    easing(Easings.CUBIC_BOTH)
    delay(0.5)
}
```

#### Java
```java
AnimationConfig config = new AnimationConfig()
    .duration(1.0)
    .easing(Easings.CUBIC_BOTH)
    .delay(0.5);
```

## Executors ⚙️

### Creating Executors

#### Kotlin DSL
```kotlin
val customExecutor = executor {
    fps(60.0)
    parallel(true)
    onStart {
        println("Animation started")
    }
    onUpdate { animations, deltaTime ->
        println("Updating animations")
    }
    onStop {
        println("Animation stopped")
    }
}
```

#### Java
```java
AnimationExecutor executor = new SimpleAnimationExecutor() {
    @Override
    public void execute(AbstractAnimation animation) {
        // Custom execution logic
        super.execute(animation);
    }
};

// Or using builder pattern
AnimationExecutor customExecutor = new SimpleAnimationExecutor()
    .setFps(60.0)
    .setParallel(true)
    .setOnStart(() -> System.out.println("Animation started"))
    .setOnUpdate((animations, deltaTime) -> System.out.println("Updating animations"))
    .setOnStop(() -> System.out.println("Animation stopped"));
```

### Predefined Executors

The library provides several predefined executors:

```java
Executors.SWING; // Specialized executor for Swing applications
Executors.SIMPLE; // Basic executor for single-threaded animations
Executors.PARALLEL; // Updates each animation in own thread
```

### Configuring Executors

#### Kotlin DSL
```kotlin
val executor = executor {
    fps(120.0)
    parallel(true)
}
```

#### Java
```java
AnimationExecutor executor = new SimpleAnimationExecutor()
    .setFps(120.0)
    .setParallel(true);
```

## Easings 📈

### Easing Description

Easing functions control how animations accelerate and decelerate over time. The library provides various easing functions:

- Linear
- Quadratic
- Cubic
- Quartic
- Quintic
- Sine
- Circular
- Elastic
- Bounce
- Back

### Creating Easings

#### Function-based Easings

##### Kotlin DSL
```kotlin
val customEasing = Easing { value ->
    // Example of BACK_BOTH easing implementation
    if (value < 0.5) {
        val c2 = 1.70158 * 1.525
        Math.pow(2.0 * value, 2.0) * ((c2 + 1.0) * 2.0 * value - c2) / 2.0
    } else {
        val c2 = 1.70158 * 1.525
        (Math.pow(2.0 * value - 2.0, 2.0) * ((c2 + 1.0) * (value * 2.0 - 2.0) + c2) + 2.0) / 2.0
    }
}
```

##### Java
```java
Easing customEasing = value -> {
    // Example of BACK_BOTH easing implementation
    if (value < 0.5) {
        double c2 = 1.70158 * 1.525;
        return Math.pow(2.0 * value, 2.0) * ((c2 + 1.0) * 2.0 * value - c2) / 2.0;
    } else {
        double c2 = 1.70158 * 1.525;
        return (Math.pow(2.0 * value - 2.0, 2.0) * ((c2 + 1.0) * (value * 2.0 - 2.0) + c2) + 2.0) / 2.0;
    }
};
```

#### KeyFrame-based Easings

##### Kotlin DSL
```kotlin
val keyframeEasing = keyFramedEasing {
    keyframe(0.0, 0.0)
    keyframe(0.5, 0.8, Easings.CUBIC_OUT)
    keyframe(1.0, 1.0)
}
```

##### Java
```java
List<KeyFrame> keyframes = Arrays.asList(
    new KeyFrame(0.0, 0.0),
    new KeyFrame(0.5, 0.8, Easings.CUBIC_OUT),
    new KeyFrame(1.0, 1.0)
);
Easing keyframeEasing = new KeyFramesEasing(keyframes);
```

#### Bezier-based Easings

##### Kotlin DSL
```kotlin
// Example of BACK_BOTH bezier easing
val bezierEasing = CubicBezier(0.68, -0.6, 0.32, 1.6)
```

##### Java
```java
// Example of BACK_BOTH bezier easing
Easing bezierEasing = new CubicBezier(0.68, -0.6, 0.32, 1.6);
```

### Predefined Easings

The library provides a rich set of predefined easing functions in the `Easings` class:

```kotlin
// Kotlin
val easing = Easings.BACK_BOTH
```

```java
// Java
Easing easing = Easings.BACK_BOTH;
```

## Beziers

The library provides Bezier curve-based easing functions:

#### Kotlin DSL
```kotlin
val bezierEasing = Beziers.CUBIC_BOTH
```

#### Java
```java
Easing bezierEasing = Beziers.CUBIC_BOTH;
```

## KeyFrames

Keyframe animations allow for complex animation sequences:

#### Kotlin DSL
```kotlin
val keyframeEasing = keyFramedEasing {
    keyframe(0.0, 0.0)
    keyframe(0.3, 0.5, Easings.CUBIC_OUT)
    keyframe(0.7, 0.8, Easings.BOUNCE_OUT)
    keyframe(1.0, 1.0)
}
```

#### Java
```java
List<KeyFrame> keyframes = Arrays.asList(
    new KeyFrame(0.0, 0.0),
    new KeyFrame(0.3, 0.5, Easings.CUBIC_OUT),
    new KeyFrame(0.7, 0.8, Easings.BOUNCE_OUT),
    new KeyFrame(1.0, 1.0)
);
Easing keyframeEasing = new KeyFramesEasing(keyframes);
``` 