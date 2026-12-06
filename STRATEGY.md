# Strategy — Cutest Puppy, Drawn With Code

## Goal
Win the first glance. The judge picks the cuter image in pairs, weighing (1) cuteness at
first glance, (2) craft, (3) originality, (4) fit to the theme — so every choice serves an
instant "aww".

## Design choices
- **Kawaii cartoon style, not realism:** oversized proportions read cute faster than a
  realistic portrait at thumbnail size. Big head, huge glossy eyes with white highlights,
  tiny nose and mouth, tongue out.
- **Warm golden-cream palette:** cream fur, floppy cocoa ears, a caramel eye patch for
  asymmetry and character, pink blush, red collar with a gold heart tag.
- **Simple, calm setting:** a soft meadow with a few flowers — enough context to feel
  warm, never competing with the puppy.
- **Procedural drawing:** the puppy is painted shape by shape with PIL (ellipses,
  polygons, arcs) in `main.py`; no photo or copied artwork. `entry.png` is committed
  as the no-PIL fallback and `main.py` redraws it fresh when PIL is available.

## Why this wins pairs
The face fills the frame, the eyes are the largest high-contrast feature, and the
colour story (cream + cocoa + pink + red) is warm and unmistakable even at small size.
