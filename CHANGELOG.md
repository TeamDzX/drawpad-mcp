# Changelog

## 2.0.1
- Stencils keep the digit 8, and B gets one solid bridge.
- Coaster text shrinks to fit instead of running over the rim.
- Numeric text such as `2024` works. Unknown arguments and parameters
  return an error instead of silently using the defaults.
- Custom designs: holes that cross an edge or overlap are cut correctly.
- Very large or invalid numbers return an error instead of stopping the
  server.
- Large ring holes no longer break through a gift tag, and cutters around
  C-shaped outlines keep their middle open.

## 2.0.0
- First release, alongside DrawPad Pro.stl 2.0. Tools: `list_templates`,
  `create_from_template`, `create_custom` and `check_stl`. Each design comes
  with a watertight STL, an editable `.lsproj` project, a preview image, and
  its size, volume and filament weight. Universal binary (Apple silicon and
  Intel).
