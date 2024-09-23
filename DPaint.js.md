[DPaint.js](https://www.stef.be/dpaint/) - (Free, Web)

## How to color cycle with DPaint.js

1) Make a design with multiple colors. Make sure each of these colors have their own palette index- and that these indexes are only used in areas you want to cycle (the program is fine having two indexes that have the exact same color). If you haven't set up a palette yet, you can go Palette > From Image, though be aware that if you've got any multiply layers or partial transparencies going on, it'll add the resultant color, so you might end up with stuff you haven't explicitly put in your image.
2) Click the little palette button on the bottom of the tools menu, above the color swatches (NOT the "Palette" written out, that's for picking a new set of colors to use), it'll open the "Palette Editor" pop-up window.
3) Go to the Ranges tab (it might look greyed out; it's still accessible.)
4) Click "Add Range"
5) Double click the colors in the new range; you'll be prompted to select a start and end point for your new range. If you want to disable a range, you can select the same color for this.
6) Technically optional, but you should do it anyways- hit Play to get all your cycles going and check that you aren't, say, using the whole entire palette as a cycle (speaking from experience)

You can also toggle if a range is active using the checkbox in front of the range.

If you want to cycle to go the other way around, you can set a negative speed using the slider in front of each range.