# Table of Contents

- [Table of Contents](#table-of-contents)
- [Foreword](#foreword)
  - [Keywords](#keywords)
  - [Requirement Badges](#requirement-badges)
  - [Colors](#colors)
- [Containers](#containers)
  - [Regular Containers](#regular-containers)
  - [Title Containers](#title-containers)
  - [Full Containers](#full-containers)
  - [Fullscreen Containers](#fullscreen-containers)
  - [Container Center](#container-center)
- [Grids / Columns](#grids--columns)
- [Images](#images)
- [Platforms](#platforms)
- [Communication](#communication)
  - [Communication Blocks](#communication-blocks)
    - [Block Center](#block-center)
    - [Block Shadow](#block-shadow)
  - [Billboards](#billboards)
- [Buttons](#buttons)
  - [Button Styles](#button-styles)
  - [Button Sizes](#button-sizes)
  - [Button Groups](#button-groups)
    - [Auto Button Groups](#auto-button-groups)
- [Input](#input)
  - [Input Groups](#input-groups)
  - [Radio / Checkbox](#radio--checkbox)
    - [Checkboxes](#checkboxes)
    - [Radio Inputs](#radio-inputs)
- [Alerts](#alerts)
  - [Closable Alerts (JS)](#closable-alerts-js)
- [Menus](#menus)
- [Lists](#lists)
  - [Active/Disabled Elements](#activedisabled-elements)
  - [Horizontal Lists](#horizontal-lists)
  - [With `.auto`-class](#with-auto-class)
  - [List Colors](#list-colors)
- [Tables](#tables)
  - [Striped](#striped)
  - [Hoverable](#hoverable)
  - [Borderless](#borderless)
- [Notifications / Badges](#notifications--badges)
  - [Rounded Badges](#rounded-badges)
- [Navigation](#navigation)
  - [Navbars (OBS)](#navbars-obs)
    - [Navbar Colors](#navbar-colors)
    - [Navbar Sizes](#navbar-sizes)
- [Animations](#animations)
  - [Simple Animations](#simple-animations)
  - [Page Fades (JS) (WIP)](#page-fades-js-wip)
    - [Page Fades on Leave (JS)](#page-fade-on-leave-js)
    - [Page Fades on Load (JS)](#page-fade-on-load-js)
  - [Animation Groups (JS)](#animation-groups-js)
    - [Animation Group Animations (JS)](#animation-group-animations-js)
- [Utilities](#utilities)
  - [Tooltips](#tooltips)
    - [Tooltip positions](#tooltip-positions)
  - [Code Fields](#code-fields)
  - [Borders](#borders)
    - [Border Sizes](#border-sizes)
    - [Border Colors](#border-colors)
- [Full Examples](#full-examples)

# Foreword

## Keywords

The definition of after-mentioned keywords can be found here:
* `small`: More or less than 576px, depending on the context.
* `medium`: More or less than 766px, depending on the context.
* `large`: More or less than 992px, depending on the context.
* `mega`: More or less than 1200px, depending on the context.

## Requirement Badges

Some titles of following elements have certain requirements. The list goes, as follows:
* `(JS)`: This feature requires `jQuery` and the included `agility-design.js` file to be linked.
* `(WIP)`: This feature is still work in progress and might therefore have several bugs.
* `(OBS)`: This feature is obselete and will be removed in a future release.

## Colors

Most UI elements can be equipped with a color class. If not otherwise specified, these colors are available:
* Black
* White
* Red
* Green
* Yellow
* Blue
* Magenta
* Cyan

# Containers

As the name suggest, containers are made to contain stuff.

## Regular Containers

A regular container is simply a centered `div`-tag with margins at the top and the bottom.

Syntax: `div.container`

## Title Containers

Title containers are simply regular containers, without the centering attribute.

Syntax: `div.title-container`

## Full Containers

Full containers are like regular containers, only that they're 100% of the screen width. So, instead of resizing according to the content, like a regular container would do.

Syntax: `div.container-full`

## Fullscreen Containers

Fullscreen containers are usually used for title pages, as they fill up the entire screen area, without becoming fixed.

Syntax: `div.container-fullscreen`

## Container Center

The container-center class is different from the others, as it is not a container itself, but is used in conjunction with other container classes. The container-center simply centers everything inside the container both horizontally and vertically.

Syntax: `div.[container-type].container-center`

Example: `div.container-fullscreen.container-center`

# Grids / Columns

Agility Design supports grids, as part of the main framework. This mean that you can categorize columns and elements, given a size preset. These grids will also resize, according to their size-preset and the current screen width. Currently, the available size-presets are: _small_, _medium_, _large_ and _mega_.

When defining the columns of the grid, all grid sizes should add up to **12**. While it is also possible to be less than 12, it will make the grid only partially full-width. A single column of size 8, would therefore only take up 66% of the full-width.

To define a grid, the following structure is used:

```
<div class="grid-[size-preset]">
    <div class="col-[column-size]">
        <!-- First column content -->
    </div>
    <div class="col-[column-size]">
        <!-- Second column content -->
    </div>
    <!-- ... -->
</div>
```

Remember to replace the highlighted fields, so that the _[size-preset]_ is either small, medium, large or mega and that _[column-size]_ is less than or equal to 12.

## Grid Alignment

Grids can be aligned, if the column sizes don't equal 12. Current aligmnent classes are:
* `.grid-align-left`: Align the grid to the left.
* `.grid-align-center`: Align the grid to the center.
* `.grid-align-right`: Align the grid to the right.
* `.grid-align-justify`: Gives each column space around, and aligns the outer most columns to the sides.
* `.grid-align-spaced`: Like justify, but also gives the outer most columns space around.

# Images

Images have also gotten multiple utility classes, to help with shapes, positioning and commenting.

The added classes are:
* `.image-rounded`: This makes the corners of the image slightly rounded (5px)
* `.image-circle`: This makes the image into a circle - or oval, depending on the aspect-ratio of the image.
* `.center`: While this doesn't only apply to images, it centers the image horizontally.
* `.image-comment`: This makes a paragraph act like an image-comment. It is usually used in conjunction with `.center`
, as it aligns the text to the center.

# Platforms

To make the website in question more flexible and responsive, some elements might need to be hidden on certain resolutions and shown on others.

The aforementioned classes are:
* `.mobile-only-[size]`: Makes an element invisible under certain screen-widths, depending on the _size_ specified. Available sizes are: small, medium, large and mega.
* `.desktop-only-[size]`: Makes an element invisible above certain screen-widths, depending on the _size_ specified. Available sizes are: small, medium, large and mega.

# Communication

Certain elements are used to grab attention or to send a certain message, through visual elements.

## Communication Blocks

Communication Blocks are used to divide the screen into different vertical segments, depending on the screen size. If the width of the parent element and/or body is too small, the block will shrink and put the content under, instead of to the right.

Communication blocks are defined, as follows:

```
<div class="communication-content-[size]">
    <div class="communication-block">
        <!-- Content -->
    </div>
</div>
```

### Block Center

To put the content of the communication block in the center, add the `.communication-block-center` - in addition to `.communication-block` - to the block.

### Block Shadow

You can also add a block shadow, to make the block more fulfilling. Simply add the `.block-shadow` to the communication block, in addition to previously added classes.

## Billboards

Billboards are large containers to grab attention to certain elements. They resize themselves, when the screen width becomes too small, depending on the size-preset.

```
<div class="billboard">
    <!-- Content -->
</div>
```
# Buttons

Agility Design includes an arsenal of different button styles, to suit your website's theme.

## Button Styles

The different button styles include:
* `.btn-[color]`: A normal, regular button. The most basic version.
* `.btn-outline-[color]`: Like the regular button, but with a transparent background, colored border and text.
* `.btn-clear-[color]`: Like the outlined button, but without the surrounding border.
* `.btn-push-[color]`: Like the regular buttons, but with a push-like effect with material design.
* `.btn-rounded`: Works in conjunction with other button styles. Makes the borders completely rounded.

## Button Sizes

Buttons can also be specified to have other sizes.

Current sizes are:
* `.btn-small`: 12px font-size
* `.btn-medium`: 16px font-size
* `.btn-large`: 20px font-size

The button sizes classes should be added in addition to other previously specified button classes.

**Example:** To get a large outlined button: `<button class="btn btn-outline-blue btn-large">`

## Button Groups

Buttons can also be grouped together, to imply a bond in function. These buttons will sit close together and only have a border radius on the outer-most buttons.

To create a button group, add all the buttons to a `div` with class `.btn-group`, like so:

```
<div class="btn-group">
    <button class="btn btn-blue">First</button>
    <button class="btn btn-blue">Second</button>
    <button class="btn btn-blue">Third</button>
    <button class="btn btn-blue">Fourth</button>
</div>
```

### Auto Button Groups

You can also add the `.btn-group-auto` class, to make the entire button group fit to the width of the parent element - or body width.

```
<div class="btn-group btn-group-auto">
    <button class="btn btn-blue">First</button>
    <button class="btn btn-blue">Second</button>
    <button class="btn btn-blue">Third</button>
    <button class="btn btn-blue">Fourth</button>
</div>
```

# Input

Input fields have also been styled. Simple input fields work the same, but there has also been added new functionalities.

## Input Groups

Currently, input groups are divided up into four parts. None of the parts, except the parent div are required.

```
-┬ div.input-group
 ├-- div.prefix
 ├-- input.input-field
 └-- div.suffix
```

The prefix and suffix can be both paragraphs, buttons, links, etc. They are not required - and the input group will style accordingly - but, can help to indicate the purpose of the text-field.

For optimal visuals, it is recommended to add the appropriate classes to the `div`s and input fields.

## Radio / Checkbox

### Checkboxes

Checkboxes are styled much like Apple's tick boxes. They should have the following structure:

```
<input id="[string0]" class="switch-input" type="checkbox">
<label class="switch-paddle" for="[string0]">
    <div class="switch-knob"></div>
</label>
```
The value _[string0]_ should be the same for both the `input`-tag and the `label`-tag, but should not be replicated over multiple checkboxes. Else, ticking a single checkbox might trigger multiple checkboxes.

### Radio Inputs

Radio Inputs work much like checkboxes, but have additional values to categorize the radio groups.
```
<div class="switch">
	<input id="[string0]" class="switch-input" type="radio" name="[radio-group0]">
	<label class="switch-paddle" for="[string0]">
		<div class="switch-knob"></div>
	</label>
</div>
<div class="switch">
	<input id="[string1]" class="switch-input" type="radio" name="[radio-group0]">
	<label class="switch-paddle" for="[string1]">
		<div class="switch-knob"></div>
	</label>
</div>
``` 

To have the same radio group, set the `name`-variable on all the appropriate `input`-tags. The `id`- and `for`-attributes should be the same for each knob, but not repeat across multiple knobs.

# Alerts

Alerts are usually used to notify the user of a specific action or issue. To create alerts in Agility, simply add the `.alert`-class, with an optional color class (`.alert-[color]`).

```
<div class="alert alert-red">
    <strong>Alert! </strong>
    You have recently visited a website that used <b>Bootstrap!</b> Switch to another site, immedietly!
</div>
```

## Closable Alerts (JS)

Alerts can also be closable, by adding a single button inside the `div.alert`-element and adding a single class.

```
<div class="alert alert-blue closable">
    <strong>Info  </strong>
    This alert is closable. Wow!
    <button class="close" action="alert-close">×</button>
</div>
```

The content inside the `button.close`-element can be changed to your liking. The 'X' merely acts as a default placeholder.

# Menus

To make a simple horizontal menu, simply add the `a`-links to a `div.menu`. For more flexibility, you can use some of the following classes:
* `div.menu-auto`: Scale all elements to fit the width of the parent element.
* `div.menu-left`: Align the menu to the left.
* `div.menu-center`: Align the menu to the center.
* `div.menu-right`: Align the menu to the right.
* `div.menu-[color]`: Sets the color of the links.

# Lists

A simple, basic list can be made, as follows:
```
<ul class="list-group">
    <li class="list-item">First item.</li>
    <li class="list-item">Second item.</li>
    <li class="list-item">Third item.</li>
</ul>
```

## Active/Disabled Elements
The `li.list-item`-element also supports active and disabled elements.

Active:
```
    <li class="list-item active">Active.</li>
```

Disabled:
```
    <li class="list-item disabled">Disabled.</li>
```

## Horizontal Lists

Horizontal lists can be made by appending the `.horizontal` class to the `ul.list-group`-element.

```
<ul class="list-group horizontal">
    <li class="list-item active">First item.</li>
    <li class="list-item">Second item.</li>
    <li class="list-item">Third item.</li>
</ul>
```

### With `.auto`-class

The `.auto`-class can be used in conjunction with `.horizontal` to extend the width of the list.

```
<ul class="list-group horizontal auto">
    <li class="list-item active">First item.</li>
    <li class="list-item">Second item.</li>
    <li class="list-item">Third item.</li>
</ul>
```

## List Colors

Colors are also available:
* `ul.list-group.list-group-[color]`: Simply color the background of active elements with the selected color.
* `ul.list-group.list-group-clear-[color]`: Simply color the active elements with the selected color.

# Tables

Tables are, by default, styled with top- and bottom-borders.

```
<table class="center">
    <caption>This caption is optional.</caption>
    <thead>
        <tr>
            <th>One</th>
            <th>Two</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Uno</td>
            <td>Dos</td>
	</tr>
	<tr>
	    <td>Ein</td>
	    <td>Zwei</td>
	</tr>
    </tbody>
</table>
```

## Striped

To get a striped pattern - having a darker color, every other row - add the `.striped`-class to the `table`-element.

## Hoverable

Table elements can be made hoverable, by adding the `.hover`-class to the `table`-element.

## Borderless

If borders aren't your thing, add the `.borderless`-class to the `table`-element.

# Notifications / Badges

Small notifications - or badges - can be useful to attract the attention of the user, to a specific attribute of the element. Whether a given feature is "New!" or if you have unread messages.

The most basic badge can be created, as such:
```
<span class="notification notification-[color]">Badge Content</span>
```

## Rounded Badges

Sometimes, rounded badges are more applicable to use. In those cases, the setup would look like this:
```
<span class="notification notification-[color] rounded">Badge Content</span>
```

# Navigation

## Navbars (OBS)

Navigation bars are normally used to easily navigate your website. To create a basic navbar, the structure would look similar to this:

```
<nav class="navbar navbar-[color] navbar-[size-preset]">
    <img src="[IMG]" class="icon">
    <a class="navbar-item" href="#">Link 1</a>
    <a class="navbar-item" href="#">Link 2</a>
    <a class="navbar-item">Text</p>
</nav>
```

### Navbar Colors

Available colors are mentioned in the foreword.

### Navbar Sizes

* `.navbar-small`
* `.navbar-medium`
* `.navbar-large`
* `.navbar-mega`

# Animations

Animations are also included in Agility, to make for easy manipulation of movement.

## Simple Animations

The most basic of animations include:
* `.fade-from-left-on-load`: Simply fade from the left, when the page is loaded.
* `.fade-from-top-on-load`: Simply fade from the top, when the page is loaded.
* `.fade-from-right-on-load`: Simply fade from the right, when the page is loaded.
* `.fade-from-bottom-on-load`: Simply fade from the bottom, when the page is loaded.

To change the duration, delay or any other setting of the animation, simply override it with your own class-rules.

## Page Fades (JS) (WIP)

It is possible to have the page fade, each time a linked is clicked and/or when the page loads. The functions can also be used in conjunction with each other. The available functions are listed below.

**Note:** The class is currently only supported on the `body`-tag.

**Note:** The duration of the fade is set in seconds, without the suffixed "s".

### Page Fade on Leave (JS)
```
<body class="fade-on-leave" fade-duration="[duration]">
    <!-- The rest of the document -->
</body>
```

### Page Fade on Load (JS)
```
<body class="fade-on-load" fade-duration="[duration]">
    <!-- The rest of the document -->
</body>
```

## Animation Groups (JS)

If you're looking for more dynamic animations, animation groups might be your answer.

Animation groups delay the children's animations, depending on the index of the child. For example:
```
<div class="container animation-group" data-delay-initial="0.1" data-delay-incremental="0.2">
    <div class="animate-fade-from-left">
        <!-- Element content goes here. -->
    </div>
    <div class="animate-fade-from-left">
        <!-- Element content goes here. -->
    </div>
    <div class="animate-fade-from-left">
        <!-- Element content goes here. -->
    </div>
</div>
```

This will delay each child, depending on their index to the parent, like so: `delay = data-delay-initial + (data-delay-incremental * child_index)`

In the example above, the first child will have index 0, so `delay = data-delay-initial + (data-delay-incremental * 0) = data-delay-initial`. We have set the `data-delay-initial` variable to be `0.1` and the `data-delay-incremental` variable to `0.2`.

* Child 0: `delay = 0.1 + (0.2 * 0) = 0.1 seconds`
* Child 1: `delay = 0.1 + (0.2 * 1) = 0.3 seconds`
* Child 2: `delay = 0.1 + (0.2 * 2) = 0.5 seconds`
* ...
* Child _n_: `delay = 0.1 + (0.2 * n)`

**Note:** Both `data-delay-initial` and `data-delay-incremental` are written in seconds, without the suffixed "s".

### Animation Group Animations (JS)

Current animation group animations include:
* `.animate-fade-from-left`: Fade the element from the left, with the aforementioned delay.
* `.animate-fade-from-top`: Fade the element from the top, with the aforementioned delay.
* `.animate-fade-from-right`: Fade the element from the right, with the aforementioned delay.
* `.animate-fade-from-bottom`: Fade the element from the bottom, with the aforementioned delay.
* `.animate-fade-in`: Fade in the element, with the aforementioned delay.
* `.animate-fade-out`: Fade out the element, with the aforementioned delay.

# Utilities

These elements are not categorized into anything, specifically, but might still be useful.

## Tooltips

Tooltips are used to communicate a message, through selected elements. In laymans terms, it shows text when the mouse is hovering above.

To create a tooltip, follow the structure below:
```
<div class="tooltip tooltip-[position]">
    <!-- Elements that create the tooltip -->
    <p class="tooltip-text">[tooltip-text]</p>
</div>
```

### Tooltip Positions

Current tooltip positions are:
* `tooltop-top`: Display the tooltip above the element.
* `tooltop-right`: Display the tooltip to the right of the element.
* `tooltop-left`: Display the tooltip to the left of the element.
* `tooltop-bottom`: Display the tooltip below the element.

## Code Fields

Code fields can be made using the following structure:
```
<pre class="code-field">
<!-- Code content here -->
</pre>
```

Every other line has been striped, by default.

## Borders

Re-writing simple border-styles everytime you want to test something, might be tirering. The most simple border-class: `.border`.

Truncated view of `misc.css`, containing `.border`-classes.
```
.border {
    border: 1px solid var(--colors-black);
}
```

### Border Sizes

There are _four_ different thicknesses of borders: small, medium, large and mega.

* `.border-small`: 1px width.
* `.border-medium`: 2px width.
* `.border-large`: 4px width.
* `.border-mega`: 6px width.

### Border Colors

All aforementioned colors from the [foreword](#colors) are available.

# Full Examples

To see full examples of Agility Design use-cases, go to the [examples/](https://github.com/madstk1/simplicity-design/tree/master/examples)-folder.

For visual examples, click [here.](https://madstk1.github.io/agility-design/)