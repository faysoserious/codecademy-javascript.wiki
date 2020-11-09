# CSS grid

## Notes

### Configure parent container

The **grid container** will be a parent element that contains **grid items** as children and applies overarching styling and positioning to them.
Set `display` property to `grid` (for a block-level grid) or `inline-grid` (for an inline grid).

#### Create columns

By default, each row contains only one column, if there is new item added, will start a new line.
If want multiple columns in one row, define the columns of our grid by using the CSS property `grid-template-columns`.

```css
/*
*
*/
grid {
  border: 2px blue solid;
  width: 400px;
  height: 500px;
  display: grid;
  grid-template-columns: 100px 50% 200px;
}
```

> This property creates two changes. First, it defines **the number of columns** in the grid; in this case, there are *three*. Second, it sets **the width** of each column. 
> The width can be defined both by number of pixels or the percentage of the parent width.
> The first column will be 100 pixels wide and the second column will be 50% of the parent container wide. The third column will be 200px.

#### Create rows


`grid-template-rows` to define the numbers and size of rows.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  width: 400px;
  height: 500px;
  grid-template-columns: 100px 50% 200px;
  grid-template-rows: 40% 50% 50px;
}
```

> By default, the rows are sized to fit evenly inside the grid.

> When using percentages in these two properties, remember that **rows** are defined as a percentage of **the grid’s height**, and ****columns** are defined as a percentage of its width**.

#### Grid Template

the values before the slash will determine the size of each row. The values after the slash determine the size of each column.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  width: 400px;
  height: 500px;
  grid-template: 40% 50% 50px / 100px 50% 200px;
}
```

#### Fraction

`fr`(fraction) define the size of columns and rows as a fraction of the grid’s length and width.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  width: 400px;
  height: 500px;
  grid-template: 1fr 1fr 1fr / 3fr 50% 1fr;
}
```

> In this example, the grid will have 3 rows and 3 columns. The rows are splitting up the available 400 pixels of height into 3 evenly parts. Each row will take one part.

> Each column’s width is a fraction of the available space. When use **`fr`** with other units, each **`fr`** represents a fraction of the available space. 
> In this example, 50% (200px) is taken by the second column. Therefore the first and third columns have 200px available to split between them. The first column gets three fractions and the third column gets only one fraction of the total.

#### Repeat

`repeat(n, size)`
The repeat function will duplicate the specifications(`size`) for rows or columns a given number (`n`) of times.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  width: 400px;
  height: 500px;
  /*grid-template: 1fr 1fr 1fr / 3fr 50% 1fr;*/
  //split the grid into 3 equal rows.
  grid-template: repeat(3, 1fr) / 3fr 50% 1fr;

}
```

The second parameter of `repeat()` can have multiple values.

```css
grid-template-columns: repeat(2, 20px 50px);
```

This code will create four columns where the first and third columns will be 20 pixels wide and the second and fourth will be 50 pixels wide.

#### minmax

In some circumstances, the size of grid maybe need to change according to the size of the browser.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  height: 500px;
  grid-template: repeat(3, 1fr) / 3fr minmax(50px,300px) 1fr;
}
```

> In this example, the first and third columns will always split the rest width, no matter the size of the grid. The second column, however, will vary in size as the overall grid resizes. The second column will always be between 50px and 300px pixels wide.

#### Grid gap

`grid-row-gap` and `grid-column-gap` will put blank space between every row and column in the grid.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  height: 500px;
  width:400px;
  grid-template: repeat(3, 1fr) / 3fr 50% 1fr;
  grid-row-gap: 20px;
  grid-column-gap: 5px;
}
```

It is important to note that grid gap does not add space at the beginning or end of the grid. 

`grid-gap` can set the row and column gap at the same time. This shorthand does NOT take a `/` between values! If only one value is given, it will set the column gap and the row gap to that value.

```css
.grid {
  display: grid;
  border: 2px blue solid;
  height: 500px;
  width:400px;
  grid-template: repeat(3, 1fr) / 3fr 50% 1fr;
  grid-gap: 20px 5px;
}
```

### Configure child item

#### Multiple row items

`grid-row-start` and `grid-row-end` can make single grid items take up multiple rows. Row grid lines and column grid lines start at 1 and end at a value that is 1 greater than the number of rows or columns the grid has. The value for `grid-row-start` should be the row at which you want the grid item to begin. The value for `grid-row-end` should be one greater than the row at which you want the grid item to end. 
[Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-row-start)

```css
.grid {
  display: grid;
  border: 2px blue solid;
  height: 500px;
  width: 500px;
  grid-template: repeat(4, 1fr 2fr) / repeat(4, 3fr 2fr);
  grid-gap: 5px;
}

.a {
  grid-row-start: 5;
  grid-row-end: 7;
}

.box {
  background-color: beige;
  color: black;
  border-radius: 5px;
  border: 2px dodgerblue solid;
}
```

#### Grid row

`grid-row` is shorthand for `grid-row-start` and `grid-row-end`. The ending row is exclusive; this grid item will occupy rows four and five.
When an item spans multiple rows or columns using these properties, it will also include the `grid-gap` if any exists.

```css
//...

.a {
  
  grid-row: 5 / 7;
}

//...
```

#### Grid column

`grid-column-start`, `grid-column-end` and `grid-column` allow a grid item to span multiple columns. The keyword `span` to start or end a column or row relative to its other end.

```css
.a {
  grid-row: 5 / 7;
  grid-column: 1 / span 2;
}

.box {
  background-color: beige;
  color: black;
  border-radius: 5px;
  border: 2px dodgerblue solid;
}

.b {
  grid-column: 2 / span 6;
  grid-row: 2 / span 3;
}
```

#### Grid Area 

`grid area`

1. `grid-row-start`
2. `grid-column-start`
3. `grid-row-end`
4. `grid-column-end`

```css
.grid {
  display: grid;
  border: 2px blue solid;
  height: 500px;
  width: 500px;
  grid-template: repeat(4, 1fr 2fr) / repeat(4, 3fr 2fr);
  grid-gap: 5px;
}

.a {
  grid-area: 5 / 1 / span 2 / span 2;
}

.b {
  /*
  grid-column: 2 / span 6;
  grid-row: 2 / span 3;
  */
  grid-area: 2 / 2 / span 3 / span 6;
}
.c {
  grid-area: 6 / 8 / span 3 / span 1;
}
.box {
  background-color: beige;
  color: black;
  border-radius: 5px;
  border: 2px dodgerblue solid;
}
```

### Advanced CSS grid

#### Grid template areas

The `grid-template-areas` property allows you to name sections of your web page to use as values in the `grid-row-start`, `grid-row-end`, `grid-col-start`,`grid-col-end`, and `grid-area` properties.

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <title>Grid Stuff</title>
  <link rel="stylesheet" type="text/css" href="style.css" />
</head>

<body>
  <div class="container">
    <header>
      <h1>Header</h1>
    </header>
    <nav>
      <h1>Nav</h1>
    </nav>
    <section class="left">
      <h2>Left</h2>
    </section>
    <section class="right">
      <h2>Right</h2>
    </section>
    <footer>
      <h1>Footer</h1>
    </footer>
  </div>
</body>

</html>
```

```css
.container {
  display: grid;
  max-width: 900px;
  position: relative;
  margin: auto;
  grid-gap: 10px;
  grid-template-areas: "header header"
                        "nav nav"
                        "left right"
                        "footer footer";
  grid-template-columns: 200px 400px;
  grid-template-rows: 150px 200px 600px 200px;

}

h1, h2 {
  font-family: monospace;
  text-align: center;
}

header {
  background-color: dodgerblue;
  grid-area: header;
}

nav {
  background-color: beige;
  grid-area: nav;
}

.left {
  background-color: dodgerblue;
  grid-area: left;
}

.right {
  background-color: beige;
  grid-area: right;
}

footer {
  background-color: dodgerblue;
  grid-area: footer;
}
```

> In the example above, the HTML creates a web page with five distinct parts.
>The grid-template-areas declaration in the `.container` rule set creates a 2-column, 4-row layout.
>The `grid-template-rows` declaration specifies the height of each of the four rows from top to bottom: 150 pixels, 200 pixels, 600 pixels, and 200 pixels.
>The grid-template-columns declaration each column from left to right: 200px, 400px.
>In each rule set below `.container`, we use the `grid-area` property to tell that section to cover the portion of the page specified. The `header` element spans the first row and both columns. The `nav` element spans the second row and both columns. The element with class `.left` spans the third row and left column. The element with class `.right` spans the third row and right column. The `footer` element spans the bottom row and both columns.

#### Overlapping Elements

When overlapping elements, it is generally easiest to use grid line names and the `grid-area` property.
The `z-index` property tells the browser to render the image element on top of the services and info sections so that it is visible.

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <title>Grid Stuff</title>
  <link rel="stylesheet" type="text/css" href="style.css" />
</head>

<body>
  <div class="container">
    <header>
      <h1>Header</h1>
    </header>
    <nav>
      <h1>Nav</h1>
    </nav>
    <section class="left">
      <h2>Left</h2>
    </section>
    <div class="overlap">
      <h3>Overlap!</h3>
    </div>
    <section class="right">
      <h2>Right</h2>
    </section>
    <footer>
      <h1>Footer</h1>
    </footer>
  </div>
</body>

</html>
```

```css
.container {
  display: grid;
  max-width: 900px;
  position: relative;
  margin: auto;
  grid-gap: 10px;
  grid-template: repeat(12, 1fr) / repeat(6, 1fr);
}

h1, h2, h3 {
  font-family: monospace;
  text-align: center;
}

header {
  background-color: dodgerblue;
  grid-area: 1 / 1 / 3 / 7;
}

nav {
  background-color: beige;
  grid-area: 3 / 1 / 4 / 7;
}

.left {
  background-color: dodgerblue;
  grid-area: 4 / 1 / 9 / 5;
}

.right {
  background-color: beige;
  grid-area: 4 / 5 / 9 / 7;
}

.overlap {
  background-color: lightcoral;
  grid-area: 6 / 4 / 8 / 6;
  z-index: 5;
}

footer {
  background-color: dodgerblue;
  grid-area: 9 / 1 / 13 / 7;
}
```

### Two-dimensional grid-based layout

There are two axes in a grid layout — the column (or block) axis and the row (or inline) axis. **The column axis** stretches from top to bottom across the web page. **The row axis** stretches from left to right across the web page.

#### Justify items(position elements within their columns.)

*This property is declared on grid containers.*

`justify-items` is a property that positions grid items along the inline, or row, axis. This means that it positions items from left to right across the web page.

`justify-items` accepts these values:

1. `start` — aligns grid items to the left side of the grid area
1. `end` — aligns grid items to the right side of the grid area
1. `center` — aligns grid items to the center of the grid area
1. `stretch` — stretches all items to fill the grid area

#### Justify content (position a grid within its parent element)

`justify-content` to position the entire grid along the row axis. It accepts these values:

1. `start` — aligns the grid to the left side of the grid container
1. `end` — aligns the grid to the right side of the grid container
1. `center` — centers the grid horizontally in the grid container
1. `stretch` — stretches the grid items to increase the size of the grid to expand horizontally across the container
1. `space-around` — includes an equal amount of space on each side of a grid element, resulting in double the amount of space between elements as there is before the first and after the last element
1. `space-between` — includes an equal amount of space between grid items and no space at either end
1. `space-evenly` — places an even amount of space between grid items and at either end

#### Align items

*This property is declared on grid containers.*
`align-items` is a property that positions grid items along the block, or **column axis**. This means that it positions items from top to bottom.
`align-items` accepts these values:

1. `start` — aligns grid items to the top side of the grid area
1. `end` — aligns grid items to the bottom side of the grid area
1. `center` — aligns grid items to the center of the grid area
1. `stretch` — stretches all items to fill the grid area

Without setting the `align-items` property, the child elements will span the height of the row they are in.
By setting the `align-items` property, the child elements will change to different sizes that fit its content.

#### Align content

*This property is declared on grid containers.*

`align-content` positions the rows along the column axis, or from top to bottom.It accepts these positional values:

1. `start` — aligns the grid to the top of the grid container
1. `end` — aligns the grid to the bottom of the grid container
1. `center` — centers the grid vertically in the grid container
1. `stretch` — stretches the grid items to increase the size of the grid to expand vertically across the container
1. `space-around` — includes an equal amount of space on each side of a grid element, resulting in double the amount of space between elements as there is before the first and after the last element
1. `space-between` — includes an equal amount of space between grid items and no space at either end
1. `space-evenly` — places an even amount of space between grid items and at either end

#### Justify and align self

*Applied to child grid item*
`justify-self` specifies how an individual element should position itself with respect to the row axis. This property will override `justify-items` for any item on which it is declared.

`align-self` specifies how an individual element should position itself with respect to the column axis. This property will override `align-items` for any item on which it is declared.

They both accept these four properties: 

1. start — positions grid items on the left side/top of the grid area
2. end — positions grid items on the right side/bottom of the grid area
3. center — positions grid items on the center of the grid area
4. stretch — positions grid items to fill the grid area (default)

### Implicit grid

#### Grid Auto Rows and Grid Auto Columns

`grid-auto-rows` specifies the height of implicitly added grid rows. `grid-auto-columns` specifies the width of implicitly added grid columns.

#### Grid auto flow

*This property is declared on grid containers.*

`grid-auto-flow` specifies whether new elements should be added to rows or columns.

`grid-auto-flow` accepts these values:

1. row — specifies the new elements should fill rows from left to right and create new rows when there are too many elements (default)
1. column — specifies the new elements should fill columns from top to bottom and create new columns when there are too many elements
1. dense — this keyword invokes an algorithm that attempts to fill holes earlier in the grid layout if smaller elements are added

You can pair row and column with dense, like this: `grid-auto-flow: row dense`;.

### Project

Practiced overlapping using grid, as well as make use of `display: none` to controll elements.

```html
<html>
  <head>
    <link href="https://fonts.googleapis.com/css?family=Playfair+Display:400,700|Roboto+Slab:300,400" rel="stylesheet">
    <link rel="stylesheet" type="text/css" href="reset.css" media="screen" />
    <link rel="stylesheet" type="text/css" href="style.css" media="screen" />
  </head>

  <body>
    <div id = "app">

      <div class="headLine">
       <img src="https://content.codecademy.com/courses/learn-css-grid/project-iii/media/group-2.png">
        <p> An architecture blog </p>
      </div>

      <!-- the grid -->
      <div class="grid">
        <!--   section 1 -->
        <div class="box a">
          <img  src="https://content.codecademy.com/courses/learn-css-grid/project-iii/media/pexels-big.jpg">
        </div>
        <div class="box b title">
          Repurposed Living
        </div>
        <div class="box c">
          Bassicarella Architectes, Hamburg, Germany Repurposed Housing
        </div>

        <!--   section 2 -->
        <div class="box d">
          <img  src = "https://content.codecademy.com/courses/learn-css-grid/project-iii/media/pexels-2.jpg">
        </div>
        <div class="box e title">
          Angles de Pyramid Interiors
        </div>
        <div class="box f">
          Bassicarella Architectes,
          Madrid, Spain
          Office Building
        </div>

        <!--   section 3-->
        <div class="box g">
          <img  src = "https://content.codecademy.com/courses/learn-css-grid/project-iii/media/pexels-3.jpg">
        </div>
        <div class="box h title">
          Intricate Patter Play
        </div>
        <div class="box i">
          Bassicarella Architectes, Dubai, UAE Museum
        </div>


        <!--   section 4-->
        <div class="box j">
          <img  src = "https://content.codecademy.com/courses/learn-css-grid/project-iii/media/pexels-4.jpg">
        </div>
        <div class="box k title">
          Healing House Path
        </div>
        <div class="box l">
          Bassicarella Architectes,
          Beijing, China
          Temple
        </div>

        <!--   section 5-->
        <div class="box m">
          <img  src = "https://content.codecademy.com/courses/learn-css-grid/project-iii/media/pexels-5.jpg">
        </div>
        <div class="box n title">
          Curved Perfection
        </div>
        <div class="box o">
          Bassicarella Architectes,
          Buenos Aires, Argentina
          Condominium
        </div>
      </div>
    </div>
  </body>

</html>
```

```css
body {
  font-size: 1.2em;
}

#app {
  width: 90%;
  margin: auto;
}


.grid {
    width: 900px;
    height: 3000px;
    margin: auto;
    display: grid;
    grid-template: repeat(30, 1fr) / repeat(12, 1fr);

}

img {
  max-width: 100%;
}

/*.d, .e, .f, .g, .h, .i, .j, .k, .l, .m, .n, .o {
  display: none;
}*/
/*.e, .f,  .h, .i, .k, .l, .n, .o {
  display: none;
}*/
/* set 1: repurposed living */
.a {
  grid-area: 1 / 3 / 5 / 13;
}

.b {
    grid-area: 1 / 2 / 2 / 4;
}

.c {
    grid-area: 5 / 2 / 6 / 5; 
}

/* set 2: angles */

.d {
    grid-area: 5 / 1 / 12 / 7;
}

.e {
    grid-area: 7 / 6 / 9 / 10;
}

.f {
    grid-area: 9 / 7 / 10 / 10;
}

/* set 3: pattern play */

.g {
    grid-area: 11 / 3 / 16 / 13;
}

.h {
    grid-area: 12 / 2 / 14 / 5;
}

.i {
    grid-area: 14 / 1 / 15 / 4;
}

/* set 4: healing house */

.j {
    grid-area: 15 / 1/ 22 / 7;
}

.k {
    grid-area: 17 / 6 / 19 / 10;
}

.l {
    grid-area: 19 / 7 / 20 / 9;
}

/* set 5: curved perfection */

.m {
    grid-area: 21 / 3 / 27 / 13;
}

.n {
    grid-area: 22 / 2 / 24 / 5;
}

.o {
    grid-area: 24 / 1 / 26 / 4;
}

.headLine {
  margin-top: 5vh;
  height: 20vh;
  text-align: center;
  font-family: 'Roboto Slab', serif;
  font-weight: 300;
  font-size: 120%;
  margin-bottom: 10vh;
}

.box {
  font-family: 'Roboto Slab', serif;
  font-size: 90%;
}

.title {
  font-weight: 700;
  font-size: 180%;
  font-family: 'Playfair Display', serif;
  text-decoration: underline;
}

/* media queries */ 

@media (min-width: 1150px) {
  #app {
    width: 80%;
    margin: auto;
  }
}

@media (max-width: 650px) {
  .grid {

  }
  
  .title {
    width: 65%;
    font-size: 120%;
  }
}
```