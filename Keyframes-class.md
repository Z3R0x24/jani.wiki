# [Using the Keyframes class](https://github.com/Z3R0x24/jani/blob/main/src/main/java/io/github/z3r0x24/jani/Keyframes/Keyframes.java)
As its name implies, a `Keyframes` object is supposed to hold the key frames for your animation. If you don't know what key frames are or how to use them, you can take a look at the Key frames page [WIP].

Currently there are two ways of creating a `Keyframes` object:
## Instantiation
You can create an instance of `Keyframes` directly like this:
```java
Keyframes frames = new Keyframes(type, unit);
```
Where `type` is the data type held and `unit` is the unit for the key frame instant (as in time). These should be values of the `Type` and `Unit` enums respectively (refer to [Supported data types](https://github.com/Z3R0x24/jani/wiki/Keyframes-class#supported-data-types) and [Supported instant units](https://github.com/Z3R0x24/jani/wiki/Keyframes-class#supported-instant-units) for more information). For example:

```java
Keyframes frames = new Keyframes(Keyframes.Type.INT, Keyframes.Unit.PERCENT);
```
This would create an object that receives integers as values and percentages as instants.

By using this approach, you'll have to enter every key frame like this:

```java
frames.addKeyframe(instant, value);
```
Where `instant` indicates _when_ `value` will occur. For example:

```java
frames.addKeyframe(33.33f, 25)
```

Considering the above declaration, this would mean that at `33.33%` (roughly a third of the animation) the value should be `25`. You can keep adding key frames like this until you get the desired result, you don't have to worry about the order since they will arrange themselves by instant in ascending order; you don't have to worry about invalid instant values either, but have in mind the duration of your animation when using `SECOND` units (see [Instant unit constraints](https://github.com/Z3R0x24/jani/wiki/Keyframes-class#instant-unit-constraints) for some extra info on this).

All right, so this way of creating the object is well and all, but calling the function so many times gets tedious real fast, so you might prefer the second way, described next.

## Parsing
Instead of passing values to a function several times, you also have the option of writing a string that contains all the information necessary to create the `Keyframes` object, then you can easily create the object as such:

```java
Keyframes frames = Keyframes.parse(string);
```

There are two main advantages to this:

* It is faster than calling `addKeyframe()` several times.
* You can save your key frames in a text file and read them into the program easily.

Great! But how do you write such string? Read below.

### Key frames string syntax
A string containing all the key frames' information follows this syntax:

```
{
	[instant1][unit]: [value1];
	[instant2][unit]: [value2];
	[instant3][unit]: [value3];
	...
}
```

**Instants** are always floating points, just enter the numbers; again, you don't have to worry about the order.

**Units** can be either `%` or `s`, and writing units after the first one is optional, the parser will just apply the same unit since you can't mismatch them anyway.

**Values** are a little bit more complicated, though. You can use one of the four supported data types, and each has its own syntax:
* `int`: A number _without_ a floating point (e.g. `5`).
* `double`: A number _with_ a floating point (e.g. `5.2`).
* `Point`: `point(x, y)` with `x` and `y` being the respective values for the coordinates of the point (e.g. `point(200, 500)`).
* `Dimension`: `dim(w, h)` with `w` and `h` being the values for width and height respectively (e.g. `dim(400, 600)`).

You can't mismatch types and the parser will assume the type of the first value (previous to sorting). You should keep that in mind specially when working with doubles, you'll see why in the examples below.

**Line breaks** and **spaces** shouldn't matter, the symbols are the separators. The last semicolon is optional.

Finally, **braces** are optional, but I think they look cool. Don't leave braces unclosed, though.

Bellow are some examples of both valid and invalid strings.

#### Valid syntax examples

```
{
	0.0%: 0;
	25.0%: 50;
	50.0%: 100;
	75.0%: 150;
	100.0%: 200;
}
```

```
{0%: 0; 50%: 255; 100%: 0}
```

```
{
	0%: 0;
	22.5: 50;
	45: 100;
	75.5: 150;
	100: 200;
}
```

```
0s: 0; 1.2s: 5; 3.5s: 10
```

```
{
	2.5s: 50;
	10: 200;
	0: 0;
	7.5: 150;
	5.0: 100;
}
```

#### Invalid syntax examples

**Why?** - Instant unit is not specified, add either `%` or `s` to the first instant.
```
{
	0: 0;
	25: 50;
	50: 100;
	75: 150;
	100: 200;
}
```

**Why?** - Value type mismatch. Due to the first value, type is assumed to be `int`, however the second value is a `double`. Write `0.0` instead.
```
{
	0%: 0;
	25%: 5.5;
	50%: 11.0;
	75%: 16.5;
	100%: 22.0;
}
```

**Why?** - Missing a semicolon after the third value. Same would happen if you forget a colon.
```
{
	0.0%: 0;
	25.0%: 50;
	50.0%: 100
	75.0%: 150;
	100.0%: 200;
}
```

These are just some common mistakes I can think about.

## Supported data types
These indicate the data type a `Keyframes` (and, by extension, the `Animation`) object will work with. Currently there are four data types supported:
* `int`
* `double`
* `Point`
* `Dimension`

The compatible types are also listed in the `Type` enum in the `Keyframes` class.

## Supported instant units
These determine the way the key frames calculate the instant at which a specific value should be delivered. These can be:
* `PERCENT` - relative units, values will adjust to the length of the animation.
* `SECONDS` - absolute units, values will retain their positions regardless of duration.

These are also listed in the `Unit` enum in the `Keyframes` class.

## Instant unit constraints
Instant units are constrained to avoid unpredictable results during the animation, with one exception. While `PERCENT` units have both a lower and upper bound (they can't be less than `0` nor exceed `100`), `SECOND` units only have a lower bound (can't be less than 0). The reason behind this is that a `Keyframes` object can't know the duration of the animation it will be applied to beforehand. While setting an instant higher than the animation duration (say, a key frame set at second 5 while the animation only lasts 3.5 seconds) is valid, a better aproach would be to extend the animation duration and set all key frames within it; however, know that option exists.