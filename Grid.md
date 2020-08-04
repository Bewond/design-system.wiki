![Grid](https://github.com/Bewond/design-system/blob/master/docs/assets/grid01.svg)

## Grid
It’s fundamental to everything we design. The Grid is the geometric foundation of all the visual elements of Bewond Design, from typography to columns, boxes, icons, and illustrations. It provides structure and guidance for all creative decision-making.

## Atom unit
The basic unit of Grid geometry is the 8-pixel square atom unit. Multiples of atom units compose the dimensions of columns, rows, boxes, along with their margins and padding. The atom unit adapts to your content while maintaining a consistent visual rhythm.

## Grid fundamentals
The core concept of the 2x Grid is to divide or multiply by two, forming a visual rhythm. Fluid grids are built by division, whereas fixed grids are built with multiplication.

![](https://github.com/Bewond/design-system/blob/master/docs/assets/grid02.svg)

### Fluid grid
A fluid grid divides space by twos. This division is immediately evident in the 2x column structure. Within a breakpoint, the column count is constant, and unit size scales with screen size. Choose a column count by starting with one, then divide by two as needed:

### Fixed grid
A fixed grid starts with a fixed unit size from the sizing scale, then tiles and wraps as needed, like text. To employ the 2x concept, multiply box sizes by two and mix them together. \
When tiling fixed boxes, the column count is not known in advance, but a grid emerges visually due to the use of a consistent sizing scale. On breakpoint boundaries, fixed sizing scales match column sizes.

### Hybrid grid
Hybrid grids are also frequent in practice, and hybrid boxes have properties of both.