# [Using the Animation class](https://github.com/Z3R0x24/jani/blob/main/src/main/java/io/github/z3r0x24/jani/Animation.java)

The `Animation` class is responsible for doing the heavy lifting of your animations. It holds the relevant data about them, interpolates the values and updates the GUI each time a new frame has to be drawn. Assuming you already know how to handle the `Keyframes` class, the rest should be pretty much self-explanatory (except for a couple methods, maybe), but I'll detail it just in case.

## Instantiation
To create an `Animation` instance simply use one of the constructors, I'll take the one with all the arguments as an example, the other are just shortcuts with default values for it:
```java
Animation(Keyframes kf, float durationSeconds, float delaySeconds, boolean loops, Easing easing)
```

* _**kf**_: Your `Keyframes` object. Of course, with the necessary key frame information.

* _**durationSeconds**_: The duration of the animation in seconds.

* _**delaySeconds**_: The duration of the initial delay, this amount of time will pass before the animation starts after you play it.

* _**loops**_: Determines if the animation will loop. Setting this to true means the animation will loop infinitely until manually stopped.

* _**easing**_: Easing function for the interpolation. Please refer to the `Default` enum in the `Easing` class [here](https://github.com/Z3R0x24/jani/blob/main/src/main/java/io/github/z3r0x24/jani/Easing.java) for the predefined functions, you can find all of them [here](https://easings.net/) if you need more info on them.

Example:
```java
Animation animation = new Animation(keyframes, 3.5f, 1, Easing.Default.Linear)
```

## Methods to call
Once you have created an instance, it's as easy as calling the method for what you want to do, these are the most important:
* `play(skipDelay)`: Starts the animation, if you set a delay, that amount of time will pass before it actually starts after you call this method. If skipDelay is true, it will ignore the initial delay regardless of value. `play()` is equivalent to `play(false)`.

* `pause()`: Pauses the animation. Can be resumed by calling `play()` again. Initial delay is reapplied after pausing.

* `stop()`: Stops the animation. Once stopped, animations reset to the start. Calls `onAnimationFinished()`.

* `cancel()`: The same as `stop()`, however, does _not_ call `onAnimationFinished()`.

* `forward(skipDelay)`: The same as `play()`, but will _always_ play the animation forward.

* `backward(skipDelay)`: The same as `play()`, but will _always_ play the animation backward.

* `revert()`: Reverts the animation, without affecting its current state, that is to say, if it's playing, it will change directions, if not, it will start playing in the opposite direction when you start it.

* `setBackToStart(backToStart)`: This is a little more complicated, it only affects looping animations and only those that will play backwards at some point. If set to true, the animation will only go back to the start when played backwards, instead of looping the same amount of times. For example, let's say your animation plays forward and loops 5 times, then you revert it, if false: the animation will loop back 5 times before stopping, if true: the animation won't loop back.

* `freeze(b)`: This one will be familiar if you have worked with SVGs, because it's essentially the same. It determines if the animation should return to its initial state (if `b` is false) after ending or retain the end state (if `b` is true).

## Methods to override
You might have noticed that `Animation` is an abstract class, that is because you _need_ to override one of the `update()` methods for it to actually do something. The methods themselves aren't abstract for convenience (because usually you only need to override one of them). There are four variants, corresponding to the four types of data supported by the `Keyframes` class:

* `update(int x)`

* `update(double x)`

* `update(Point p)`

* `update(Dimension dim)`

You only need to override the one that corresponds to your `Keyframes` object, that is to say, if your object has `int` values, then override `update(int x)`. You should try to only put the essentials to update the component inside this method since it's wrapped in `SwingUtilities.invokeLater()`, meaning it runs on the EDT.

There's one more method you should be aware of: `onAnimationFinished()`. As its name implies, this will run when the animation finishes playing. Be careful with the code inside, as it will run on the animation thread `stop()` is called. This means the animation thread for animations that finish on their own, and whatever thread you called `stop()` in for animations that you stop manually.

## Example: 
This is how you would create the animation if you wanted to make a panel flash white:

```java
public class Example {
    private static int flashOpacity = 0;

    public static void main(String[] args) {

        JPanel panel = new JPanel() {
            @Override
            protected void paintComponent(Graphics g) {
                super.paintComponent(g);
                g.setColor(new Color(255, 255, 255, flashOpacity));
                g.fillRect(0, 0, getWidth(), getHeight());
            }
        };

        panel.setPreferredSize(new Dimension(500, 500));

        String flash_string = "{0%: 0; 50%: 255; 100%: 0}";

        Keyframes flash_kframes = Keyframes.parse(flash_string);

        Animation flashAnimation = new Animation(flash_kframes, 0.5f) { // Short for: new Animation(flash_kframes, 0.5f, 0, false, Easing.Default.LINEAR)
            @Override
            protected void update(int x) {
                flashOpacity = x;
                panel.repaint();
            }
        };
    }
}
```

All that's left is showing the panel on screen and playing the animation via a button or some other action. If you want a more complete example, please refer to the `Demo` class [here](https://github.com/Z3R0x24/jani/blob/main/src/main/java/io/github/z3r0x24/jani/Demo.java).

## Other important information

### Framerate and frameskip
The default framerate is 60 FPS and frameskip on. If you wish to change that, take a look at the `Animator` class page [WIP].

### Threading
You don't need to worry about creating threads for your animations since they run on their own threads, and, as stated above, the update happens on the EDT, so you can focus on the animation itself and nothing else.

One thing to note, though, is that Windows is a little special when it comes to `sleep()` times. To circumvent this issue, the first time you play an animation, it will create a daemon thread that does nothing (you can check that [here](https://github.com/Z3R0x24/jani/blob/main/src/main/java/io/github/z3r0x24/jani/Animator.java#L54)). This could affect your other timers, but it's not something you should worry about unless you tried to account for the inaccurate sleeps manually, which you shouldn't be doing anyway. If anything, timers on Windows should be more accurate after playing one animation.