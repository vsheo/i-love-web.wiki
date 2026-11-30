# @function - box shadow

## First Impressions

I was experimenting with the new `@function` rule in CSS and realized it's a perfect tool for creating consistent box shadows. I created a simple function that accepts a color and turns it into a shadow definition:

```CSS
@function --custom-shadow(--color) {
	result: 0 12px 40px var(--color);
}

section:nth-of-type(2) {
	box-shadow: --custom-shadow(blue);
}
```

At first, I thought I could get the same result with standard custom properties (the "old way"):

```CSS
:root {
	/* same as function but the old way */
	--color: black;
	--custom-shadow: 10px 10px 10px
		color-mix(in srgb, var(--color) 30%, transparent);
}

section:nth-of-type(1) {
	box-shadow: var(--custom-shadow);
}
```

However, I quickly ran into a limitation: in this version, I can't easily change the color on the element itself. The `--custom-shadow` variable in `:root` is "locked" to the `--color` defined at that same level. If I redefine `--color` inside a section, the shadow doesn't update. Custom properties flow from parent to child, so the root variable can't "reach down" to see the child's local variable.

`@function` solves this because it runs at the call site, so it can use the specific color passed in at the element level.

## Improvements

To avoid hardcoding colors on every element, I wanted to control the color globally while still using the function.
I tested passing a custom property as an argument to the function:

```CSS
:root {
  --sectrion3: purple;
}

section:nth-of-type(3) {
	box-shadow: --custom-shadow(var(--sectrion3));
}
```

Now I can update the color in `:root`, and the `@function` automatically updates the shadow for every element that uses that variable.

## Fallback

In previous projects, I noticed that advanced colors (like those created with [Relative Color Syntax](https://ishadeed.com/article/css-relative-colors/)) sometimes failed to render in older browsers. To solve this, I combined the function with the `@property` rule for robust fallbacks:

In an earlier project, while testing in older browsers, I noticed that my colors didn't show up everywhere, because I sometimes used a [color function](https://ishadeed.com/article/css-relative-colors/) to create lighter and darker colors.

To solve this, I used the [pseudo-private custom property principle](https://lea.verou.me/blog/2021/10/custom-properties-with-defaults/).

## Conclusion
- Looking for fallbacks for the colors is pointless.
- `@function` is much newer than all the colors that currently exist in CSS.
- If `@function` is supported, I don't need to create fallbacks in case a color isn't supported.
- What I actually needed was a fallback for `@function` itself.
- That is now the first section.

[CodePen](https://codepen.io/vrsh/pen/jEravNv?editors=0100)