In the context of this project, a "Living World" (or "World" or "Scene") has a very specific meaning, based on the Living Worlds app: A pixel art window into a scene that feels alive and changes throughout the day, using various old-school color palette tricks like color cycling and palette blending. 

Because of these color palette tricks, the image needs to be an "indexed color" image, where each pixel is just an index into the color palette. [This post](https://iangilman.medium.com/living-worlds-for-ios-android-46b4a4e9b048) gives some good background on what that means.

A Living World is composed of a number of elements:

## Base Pixels

This is the foundation of the scene; an indexed pixel bitmap. There is one of these per scene.

Since the pixels are just indexes into color palette entries, they don't really mean anything without a palette.

## Palettes

This is what gives the scene its colors. It's also where the color cycling information comes from. You can have as many palettes as you want.

Palettes are applied using modes.

## Modes

A mode defines a sequence of palettes for an entire day under a particular weather condition. For instance, you might have one mode for a clear day, and another mode for a cloudy day.

The mode lists what palettes to show with starting an ending times for each. During the gap between one palette's and time and the next palette's start time, the colors fade between them.

## Overlays

You might want additional pixels beyond the base pixels, for instance, a cloud moving across the sky. Overlays use the same color palette as the rest of the scene. You can have as many overlay as you want.

Overlays are added to the scene using events.

## Events

An event is something that happens in the scene. They have an overlay which can appear in a particular location or move across the scene.

Events happen at random throughout the day, and last for whatever duration you give them.