You can find the app at https://magrathea.onrender.com/. I'm using free hosting at the moment, so you may have to wait a minute for the server to wake up. 😅

Here's a basic "Getting Started":

- To start, hit the "**Load Base Pixels**" button. Currently we support LBM (from Deluxe Paint and hopefully other tools… Pro Motion maybe?) and DPaint.JSON (from [DPaintJS](https://www.stef.be/dpaint/)). This will load an image, including its palette and any color cycles it has.
- Next, expand the **Palettes** section. You'll see it already has the palette from the first image you loaded. Now press the Load Palette button to load a palette from another image (LBM and DPaint.JSON work, and also BBM, which is another Deluxe Paint format). You'll see it appear on the side below the first palette.
- Click the "Go to end" button on the first palette to watch it fade from the first palette to the second.
- Load as many palettes as you want.
- Edit the start and end times of the palettes. They automatically reorganize themselves to keep their start times in order. The idea is to arrange a full day. Each palette will be on steady for some period of time (between its start and end time). Leave a gap in between the end time of one palette and the start of the next… that gap is when they will be fading from one to the other. If the times don't make sense to the app, it'll highlight the palette background in dark red.
- Expand the **Overlays** section and hit the "Load Overlay Pixels" button. It supports the same formats as the "Load Base Pixels" button. It doesn't load the palette, just the pixels. Pixels with a 0 index are considered transparent.
- To see your overlay, you'll need to create an **Event**. Hit the "Add" button in the Events section. Select your overlay in the overlay menu and use the start/end X/Y sliders to it. Hit the "trigger" button to see it in action.
- Note that at the top of the panel on the right is a **view/edit** toggle. By default you're an edit mode, but if you switch to view mode, it'll behave like the consumer app will, populating the timeline with random events.
- Also note near the top of the panel is a slider for the current **time of day**. It moves forward in real time, but you can also slide it around to see other times of day.
- Just above the slider are **import and export** buttons so you can share your worlds with others or make backups for yourself.

I'm sure you'll have lots of questions, and no doubt you'll find bugs… Please let me know! You can comment on [Discord](https://discord.gg/YZ9yrTZedY) or post them here on GitHub and the [issues](https://github.com/pixfabrik/magrathea/issues) or [discussions](https://github.com/pixfabrik/magrathea/discussions). Also, if you're a coder, you're welcome to check out the code, make pull requests, etc!