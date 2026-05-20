# Pencil Canvas Buttons

A tiny static webpage that recreates a hand-drawn pencil sketch as a blank white canvas with four clickable buttons:

- Photos
- Draw
- Snake
- Gallery

The buttons are not DOM/CSS rectangles. They are drawn directly into an HTML `<canvas>` with JavaScript:

1. The page creates one fullscreen canvas on a plain white background.
2. JavaScript stores four button rectangles with positions matching the sketch layout.
3. Each rectangle outline is generated from points around the box, but every point gets a tiny seeded random offset. That makes the edges uneven like pencil lines.
4. Each outline is stroked once as a single main pencil line, with no duplicate light-gray outline passes.
5. The handwritten labels are drawn on the same canvas with a cursive system font and faint duplicate offset.
6. Mouse clicks are mapped back into the canvas coordinate system. If the click lands inside a button’s hit area, JavaScript navigates to that button’s subpage.
7. Each subpage is blank white except for a centered hand-drawn back arrow, also drawn on canvas, that returns to the home page.
