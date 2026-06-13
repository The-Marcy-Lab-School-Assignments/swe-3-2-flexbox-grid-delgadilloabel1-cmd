# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**

A flex container is the parent element that holds everything, while flex items are the direct children inside that parent that get rearranged. you turn an element into a flex container by adding `display: flex` or `display: inline-flex` to its CSS. Once you do that, all of its immediate child elements automatically become flex items.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**

The main axis is the primary direction that your flex items are laid out (horizontal by default with `flex-direction: row`), and the cross axis runs perpendicular to it. `justify-content` handles the spacing and alignment of items along that main axis, while `align-items` controls how they line up along the cross axis. if you change the `flex-direction` to `column`, these axes switch directions.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**

Flexbox is best for one-dimensional layouts where you're arranging items in a single row or column, while CSS grid is built for complex, two-dimensional layouts with both rows and columns. For example, you'd use flexbox to align items inside a simple navigation bar, but you'd use grid to build an entire page layout or an instagram-style photo gallery.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**

The `fr` unit stands for a fraction of the available free space left over inside the grid container. writing `grid-template-columns: 1fr 2fr 1fr` creates a three-column layout where the middle column takes up twice as much space as the left and right columns. The grid basically divides the total space into 4 equal parts and distributes them accordingly.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**

A media query is a CSS block that lets you apply different styles depending on things like screen size or device resolution, which is essential for making responsive sites. it lets you adjust your layout so it looks good on both phones and monitors. here's an example:

```js
@media (min-width: 768px) { /\* styles for tablets and desktops go here \*/ }
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**

Mobile-first design means you write your base CSS for smaller mobile screens first, and then use media queries with `min-width` to add styles as the screen gets larger. It's awesome because it keeps your code much cleaner and lighter, since mobile styles are usually simpler than complex desktop layouts. Plus, it forces you to prioritize your content and performance from the start.
