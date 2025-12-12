# Public API & Component Documentation

This project is a small **Processing** (Java) sketch that animates four circles (“balls”) moving horizontally across a `640x480` canvas at different speeds.

- **Runtime**: Java + Processing (`org.processing:core:3.3.6`)
- **Entry point**: `Challenge4BallsOops.main(String[] args)`

## Build & run

### Requirements
- Java (a JDK on your PATH)

### Commands

- **Build** (compiles main sources, downloads dependencies):

```bash
./gradlew build
```

- **Run the sketch** (opens a Processing window):

```bash
./gradlew run
```

> If you prefer an IDE: run `Challenge4BallsOops.main(...)`.

## Public APIs

### Class: `Ball`

A simple mutable model representing a ball’s position and size, plus an `update()` method that moves it horizontally and wraps at a fixed maximum x-coordinate.

#### Public fields and constants

- `public static final int WHITE = 255;`
  - **Meaning**: Convenience constant typically used as a grayscale “white” value in Processing.
  - **Notes**: This is not used by `Ball` itself; it’s a shared constant.

- `public double x;`
  - **Meaning**: Current x-coordinate of the ball.
  - **Mutability**: Mutable; may be changed directly.

- `public double y;`
  - **Meaning**: Current y-coordinate of the ball.
  - **Mutability**: Mutable; may be changed directly.

- `public final int width;`
  - **Meaning**: The width used when drawing the ball.
  - **Notes**: In Processing, passing `width`/`height` to `ellipse(...)` represents ellipse diameters.

- `public final int height;`
  - **Meaning**: The height used when drawing the ball.

- `public final int xMAx = 640;`
  - **Meaning**: Wrap boundary for `x`.
  - **Behavior**: When `x >= xMAx`, `update()` resets `x` to `0`.
  - **Notes**: Name is `xMAx` (capital A) as written in code.

#### Constructor

- `public Ball(double x, double y, int width, int height, int speed)`

Creates a ball at the given location with a fixed size and horizontal speed.

- **Parameters**:
  - `x`: initial x-coordinate
  - `y`: initial y-coordinate
  - `width`: ellipse width (diameter)
  - `height`: ellipse height (diameter)
  - `speed`: horizontal speed (pixels per frame)
- **Side effects**: stores all values on the instance.

#### Method

- `public void update()`

Updates the ball’s position by moving it horizontally.

- **Behavior**:
  - Increments `x` by `speed`
  - If `x >= xMAx`, sets `x = 0`
- **Side effects**: Mutates `this.x`.
- **Thread safety**: Not thread-safe (intended for single-threaded animation loops like Processing).

#### Usage examples

**Example: basic movement and wrap**

```java
Ball b = new Ball(0, 100, 10, 10, 5);

for (int i = 0; i < 200; i++) {
    b.update();
    System.out.println(b.x);
}
```

**Example: using a custom wrap width**

`Ball` currently hard-codes `xMAx = 640`. If your canvas is a different width, you can still use `Ball`, but note that it will wrap at 640 unless you change the implementation.

### Component / Sketch: `Challenge4BallsOops`

A Processing sketch (`extends processing.core.PApplet`) that draws and animates four `Ball` instances at different vertical positions and horizontal speeds.

#### Public constants

- `public static final int WIDTH = 640;`
  - Intended canvas width.

- `public static final int HEIGHT = 480;`
  - Intended canvas height.

- `public static final int WHITE = 255;`
  - Used to clear the background each frame: `background(WHITE)`.

#### Entry point

- `public static void main(String[] args)`

Launches the Processing sketch.

- **Behavior**: Calls `PApplet.main("Challenge4BallsOops", args)`.
- **Usage**:

```bash
./gradlew run
```

(or run `main()` from your IDE)

#### Processing lifecycle methods

- `public void settings()` (override)

Configures the Processing window.

- **Behavior**: calls `size(640, 480)`.
- **Notes**:
  - The sketch uses literal values `640, 480` rather than `WIDTH, HEIGHT`.

- `public void draw()` (override)

Renders one frame of animation.

- **Behavior per frame**:
  1. Clears canvas using `background(WHITE)`.
  2. Draws each ball using `ellipse((int)ball.x, (int)ball.y, ball.width, ball.height)`.
  3. Calls `ball.update()` after drawing each ellipse.

- **Side effects**: Advances each ball’s `x` position each frame.

#### Usage / extension examples

**Example: draw a list of balls (refactoring pattern)**

The current sketch draws each `Ball` manually. A common extension is to store them in a collection and loop:

```java
import processing.core.PApplet;
import java.util.List;

public class MySketch extends PApplet {
    private List<Ball> balls;

    @Override
    public void settings() {
        size(640, 480);
    }

    @Override
    public void setup() {
        balls = List.of(
            new Ball(0, height / 5.0, 10, 10, 1),
            new Ball(0, height * 2.0 / 5.0, 10, 10, 2),
            new Ball(0, height * 3.0 / 5.0, 10, 10, 3),
            new Ball(0, height * 4.0 / 5.0, 10, 10, 4)
        );
    }

    @Override
    public void draw() {
        background(255);
        for (Ball b : balls) {
            ellipse((float) b.x, (float) b.y, b.width, b.height);
            b.update();
        }
    }

    public static void main(String[] args) {
        PApplet.main("MySketch", args);
    }
}
```

**Example: changing canvas size**

If you change `size(...)` to something other than `640x480`, be aware that `Ball.update()` wraps at `xMAx = 640` (hard-coded). To keep behavior consistent, update `Ball` to use the sketch width (e.g., pass the wrap width into `Ball`, or set it from `PApplet.width`).

## Notes on API design (current behavior)

- **Public mutable state**: `Ball.x` and `Ball.y` are public and mutable, which is convenient for small sketches but makes invariants harder to enforce.
- **Hard-coded wrap**: `Ball.xMAx` is fixed at `640`, matching the default sketch width.
- **Coordinate types**: `Ball` stores coordinates as `double`, but the sketch casts to `int` before drawing. Using `float` can be more idiomatic for Processing.
