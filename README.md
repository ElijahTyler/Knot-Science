# Knot Science

Modeling a <u>knot</u> on a 2D grid - and then doing <u>science</u>

## KnotEditor

The fun part! You get to draw out your knots. To make sure KnotSolver behaves as intended, make sure:

1. you have <u>one</u> continuous line
2. the knot is <u>open</u> (use end pieces) or <u>closed</u> (no loose ends)

## KnotSolver

A sandbox for you to play around with your knot you just drew (or loaded from the knots/ folder).

## Knot

Guys reidemeister() freaking identifies slipknots by making Reidemeister moves in a way that is provably analogous to ambient isotopies in 3D space

Now, I know what you're thinking. "Erm in English please?"

Human moves a knot in real life while conserving the knot structure -> Code moves a knot in grid while conserving the knot structure in the same way

### Controls

**Mouse**:

| Button | Function |
| --- | --- |
| left | place tile |
| middle | swap (for tiles with 2 paths) |
| right | delete tile |

**Keyboard**:

| | | | | |
| --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 4 | ![Keyboard guide](assets/keyboard_guide_row1.png) |
| Q | W | E | R | ![Keyboard guide](assets/keyboard_guide_row2.png) |
| A | S | D | F | ![Keyboard guide](assets/keyboard_guide_row3.png) |
| Z | X | C | V | ![Keyboard guide](assets/keyboard_guide_row4.png) |

- 1, 2: straight pieces
- 3, 4: crossings
- Q, W, E, R: corners
- A, S: double corners
- D, X, C, V: end pieces
- F: dot (no purpose when drawing a knot)
- Z: blank

## TODO

- **How do you define a knot?**

    - Conway notation might be the answer, do more research
    - twist knots vs. torus knots: maybe tell which is which?

- potentially implement live feed of knot's properties in terminal output (update when props change)

- poke around katlas more

## Credits

Michael Reed: for getting me excited about tying rope into fun shapes

Wikipedia: for providing a parametric equation of a figure-8 knot in 3D space

Kurt Reidemeister: for coming up with the moves 💯

And you! Just kidding you didn't do any of the work
