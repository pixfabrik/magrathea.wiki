That's what Magrathea is for! But it's not set up for that yet. Meanwhile, some other options:

## Fully color cycled

If your file is a standard .iff file (or a dpaint.json file), you could put it somewhere online and use the viewer integrated in Dpaint.js to offer people a link. For example (where the url after "file=" would be the url to your image):

https://dpaint.app/?file=https://www.stef.be/dpaint/gallery/color-cycle/sacks/20000LeaguesUnderTheSea_Shipwreck.iff&zoom=1&play=1&presentation=1

That should work with any image.

In terms of where to put the file, you need to put it up somewhere where it can be served directly as the file that it is, rather than converted somehow or embedded in a webpage. That doesn't have to be a whole website, but some sort of server would do it. There are probably services that can do it as well. 

Image hosting sites like Flickr wouldn't be good for that, though, because they probably don't support .iff or dpaint.json files.

You could you could probably use https://neocities.org/.

https://app.netlify.com/drop looks like another option.

## Video

If you convert it to a video (either within your creation tool or by screen recording), you can upload it to YouTube or social media. It's not the full experience, but it can reach an audience that might not otherwise see it.

A couple things to consider:

* The color cycles probably won't quite match up for a smooth loop; do a little crossfade at the end back to the beginning to get it to loop properly if you're posting on a platform that loops videos, like Instagram or TikTok.
* To make the pixel art come through without getting too mushed, make sure each pixel from your art is scaled up to multiple pixels in the video, using sharp (nearest neighbor) scaling. If you're screen capturing from your art program, it may already be doing this for you.
