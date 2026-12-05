# geometry.vt — Vortex 2D Geometry Library

> A single-file 2D computational geometry library for the Vortex scripting language: distances, orientations, segment intersection, point-in-polygon, areas, and circles.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Distances** — `dist`, `dist_sq`, `point_segment_distance`
- ✅ **Orientation** — robust `orientation` with an epsilon tolerance
- ✅ **Segments** — `segments_intersect`, including collinear overlap and endpoint contact
- ✅ **Polygons** — `polygon_area` (shoelace), `polygon_perimeter`, `point_in_polygon` (ray casting)
- ✅ **Triangles** — `triangle_area`
- ✅ **Circles** — `circle_area`, `circle_circumference`
- ✅ **Typed exceptions** — degenerate polygons and negative radii raise `ValueError`
- ✅ **Single file** — no build step required; just `import geometry;`

---

## Quick Start

`geometry.vt` is a **single-file module**; copy `src/main.vt` into your project as `geometry.vt`:

```
my_project/
    main.vt
    geometry.vt
```

```vt
import geometry;

print(geometry.dist(0.0, 0.0, 3.0, 4.0));                 # 5
print(geometry.triangle_area(0.0, 0.0, 4.0, 0.0, 0.0, 3.0));   # 6

auto square = [[0.0, 0.0], [1.0, 0.0], [1.0, 1.0], [0.0, 1.0]];
print(geometry.polygon_area(square));                     # 1
print(geometry.point_in_polygon(0.5, 0.5, square));       # true
```

---

## API Reference

Coordinates are passed as separate `double` arguments `(x, y)` or as polygons: a `list` of `[x, y]` pairs.

### Distances

| Function | Returns | Description |
| --- | --- | --- |
| `dist(x1, y1, x2, y2)` | `double` | Euclidean distance |
| `dist_sq(x1, y1, x2, y2)` | `double` | Squared distance (avoids `sqrt`) |
| `point_segment_distance(px, py, ax, ay, bx, by)` | `double` | Shortest distance from point `p` to segment `ab` |

```vt
print(geometry.dist(0.0, 0.0, 3.0, 4.0));                       # 5
print(geometry.point_segment_distance(2.0, 0.0, -1.0, 0.0, 1.0, 0.0));   # 1
```

### Orientation and Intersection

| Function | Returns | Description |
| --- | --- | --- |
| `orientation(ax, ay, bx, by, cx, cy)` | `int` | `1` counter-clockwise, `-1` clockwise, `0` collinear (epsilon `1e-12`) |
| `segments_intersect(ax, ay, bx, by, cx, cy, dx, dy)` | `bool` | Whether segment `ab` and segment `cd` intersect (touching counts) |

```vt
print(geometry.orientation(0.0, 0.0, 1.0, 0.0, 0.0, 1.0));   # 1
print(geometry.segments_intersect(0.0, 0.0, 2.0, 2.0, 0.0, 2.0, 2.0, 0.0));  # true
```

### Triangles and Polygons

| Function | Returns | Description |
| --- | --- | --- |
| `triangle_area(x1, y1, x2, y2, x3, y3)` | `double` | Unsigned triangle area |
| `polygon_area(pts)` | `double` | Unsigned area via the shoelace formula; requires `n >= 3` |
| `polygon_perimeter(pts)` | `double` | Perimeter of a closed polygon; requires `n >= 2` |
| `point_in_polygon(px, py, pts)` | `bool` | Ray-casting point-in-polygon test; requires `n >= 3` |

```vt
auto square = [[0.0, 0.0], [1.0, 0.0], [1.0, 1.0], [0.0, 1.0]];
print(geometry.polygon_area(square));          # 1
print(geometry.polygon_perimeter(square));     # 4
print(geometry.point_in_polygon(0.5, 0.5, square));   # true
print(geometry.point_in_polygon(2.0, 2.0, square));   # false
```

### Circles

| Function | Returns | Description |
| --- | --- | --- |
| `circle_area(r)` | `double` | `π r²`; `r >= 0` |
| `circle_circumference(r)` | `double` | `2 π r`; `r >= 0` |

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `polygon_area` / `point_in_polygon` with fewer than 3 points | `ValueError("Geometry: polygon needs at least three points")` |
| `polygon_perimeter` with fewer than 2 points | `ValueError("Geometry: polygon needs at least two points")` |
| Negative radius | `ValueError("Geometry: radius must be non-negative")` |

---

## Examples

### Convex Hull Sanity Check

```vt
import geometry;

# The first three vertices turn clockwise, so orientation returns -1
auto sq = [[0.0, 0.0], [0.0, 1.0], [1.0, 1.0], [1.0, 0.0]];
print(geometry.orientation(sq[0][0], sq[0][1], sq[1][0], sq[1][1], sq[2][0], sq[2][1]));   # -1
```

### Segment Collision

```vt
import geometry;

bool hit = geometry.segments_intersect(0.0, 0.0, 1.0, 0.0,
                                       0.5, 0.0, 2.0, 0.0);
print(hit);   # true (collinear overlap)
```

### Area of an Irregular Plot

```vt
import geometry;

auto plot = [[0.0, 0.0], [4.0, 0.0], [5.0, 3.0], [2.0, 5.0], [-1.0, 3.0]];
print(geometry.polygon_area(plot));        # 21
print(geometry.polygon_perimeter(plot));   # 17.5356578712647
```

### Error Handling

```vt
import geometry;

try {
    geometry.polygon_area([[0.0, 0.0], [1.0, 1.0]]);
} catch (ValueError e) {
    print("caught:", e);        # caught: Geometry: polygon needs at least three points
}

try {
    geometry.circle_area(-1.0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Geometry: radius must be non-negative
}
```

---

## Design Notes

### Robustness

`orientation` treats values within `1e-12` of zero as collinear, which makes `segments_intersect` tolerant of tiny floating-point noise. This epsilon also means extremely thin configurations may be classified as collinear.

### Boundary Behaviour

- `segments_intersect` returns `true` for touching endpoints and collinear overlaps.
- `point_in_polygon` is a standard ray-casting test; points exactly on an edge or vertex may be classified either way. Offset the query point slightly if boundary membership matters.

### Polygon Convention

Polygons are lists of `[x, y]` pairs; the closing edge from the last point back to the first is implied. `polygon_area` returns the **unsigned** area, so clockwise and counter-clockwise vertex orders give the same result.

### Dependencies

Depends only on the built-in `math` module (`hypot`, `abs`, `min`, `max`, `pi`). No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file**
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep existing function signatures stable — they are part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
