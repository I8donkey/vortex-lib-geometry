# geometry.vt — Vortex 二维几何库

> 面向 Vortex 脚本语言的单文件二维计算几何库：距离、方向判定、线段相交、点在多边形内、面积与圆。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **距离** — `dist`、`dist_sq`、`point_segment_distance`
- ✅ **方向** — 带 epsilon 容差的 `orientation`
- ✅ **线段** — `segments_intersect`，包含共线重叠与端点相触
- ✅ **多边形** — `polygon_area`（鞋带公式）、`polygon_perimeter`、`point_in_polygon`（射线法）
- ✅ **三角形** — `triangle_area`
- ✅ **圆** — `circle_area`、`circle_circumference`
- ✅ **类型化异常** — 退化多边形与负半径抛出 `ValueError`
- ✅ **单文件** — 无需构建，`import geometry;` 即可使用

---

## 快速开始

`geometry.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `geometry.vt`：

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

## API 参考

坐标以独立的 `double` 参数 `(x, y)` 传入；多边形为 `[x, y]` 对的 `list`。

### 距离

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `dist(x1, y1, x2, y2)` | `double` | 欧氏距离 |
| `dist_sq(x1, y1, x2, y2)` | `double` | 距离平方（避免开方） |
| `point_segment_distance(px, py, ax, ay, bx, by)` | `double` | 点 `p` 到线段 `ab` 的最短距离 |

```vt
print(geometry.dist(0.0, 0.0, 3.0, 4.0));                       # 5
print(geometry.point_segment_distance(2.0, 0.0, -1.0, 0.0, 1.0, 0.0));   # 1
```

### 方向与相交

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `orientation(ax, ay, bx, by, cx, cy)` | `int` | `1` 逆时针、`-1` 顺时针、`0` 共线（容差 `1e-12`） |
| `segments_intersect(ax, ay, bx, by, cx, cy, dx, dy)` | `bool` | 线段 `ab` 与 `cd` 是否相交（相触也算） |

```vt
print(geometry.orientation(0.0, 0.0, 1.0, 0.0, 0.0, 1.0));   # 1
print(geometry.segments_intersect(0.0, 0.0, 2.0, 2.0, 0.0, 2.0, 2.0, 0.0));  # true
```

### 三角形与多边形

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `triangle_area(x1, y1, x2, y2, x3, y3)` | `double` | 无符号三角形面积 |
| `polygon_area(pts)` | `double` | 鞋带公式计算无符号面积；要求 `n >= 3` |
| `polygon_perimeter(pts)` | `double` | 闭合多边形周长；要求 `n >= 2` |
| `point_in_polygon(px, py, pts)` | `bool` | 射线法判断点在多边形内；要求 `n >= 3` |

```vt
auto square = [[0.0, 0.0], [1.0, 0.0], [1.0, 1.0], [0.0, 1.0]];
print(geometry.polygon_area(square));          # 1
print(geometry.polygon_perimeter(square));     # 4
print(geometry.point_in_polygon(0.5, 0.5, square));   # true
print(geometry.point_in_polygon(2.0, 2.0, square));   # false
```

### 圆

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `circle_area(r)` | `double` | `π r²`；`r >= 0` |
| `circle_circumference(r)` | `double` | `2 π r`；`r >= 0` |

### 异常

| 场景 | 抛出 |
| --- | --- |
| `polygon_area` / `point_in_polygon` 点数少于 3 | `ValueError("Geometry: polygon needs at least three points")` |
| `polygon_perimeter` 点数少于 2 | `ValueError("Geometry: polygon needs at least two points")` |
| 半径为负 | `ValueError("Geometry: radius must be non-negative")` |

---

## 示例

### 方向判定

```vt
import geometry;

# 前三个顶点顺时针转向，orientation 返回 -1
auto sq = [[0.0, 0.0], [0.0, 1.0], [1.0, 1.0], [1.0, 0.0]];
print(geometry.orientation(sq[0][0], sq[0][1], sq[1][0], sq[1][1], sq[2][0], sq[2][1]));   # -1
```

### 线段碰撞

```vt
import geometry;

bool hit = geometry.segments_intersect(0.0, 0.0, 1.0, 0.0,
                                       0.5, 0.0, 2.0, 0.0);
print(hit);   # true（共线重叠）
```

### 不规则地块面积

```vt
import geometry;

auto plot = [[0.0, 0.0], [4.0, 0.0], [5.0, 3.0], [2.0, 5.0], [-1.0, 3.0]];
print(geometry.polygon_area(plot));        # 21
print(geometry.polygon_perimeter(plot));   # 17.5356578712647
```

### 异常处理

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

## 设计说明

### 鲁棒性

`orientation` 把绝对值不超过 `1e-12` 的结果视为共线，从而让 `segments_intersect` 能容忍微小的浮点噪声；这也意味着极细的构型可能被判定为共线。

### 边界行为

- `segments_intersect` 对端点相触和共线重叠都返回 `true`。
- `point_in_polygon` 使用标准射线法；恰好在边或顶点上的点可能被判为内或外。若关心边界归属，可对查询点做微小偏移。

### 多边形约定

多边形是 `[x, y]` 对的列表，最后一顶点回到第一顶点的闭合边是隐含的。`polygon_area` 返回**无符号**面积，因此顺时针与逆时针顶点顺序结果相同。

### 依赖

仅依赖内置 `math` 模块（`hypot`、`abs`、`min`、`max`、`pi`）。没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**
2. 提交前用 `vortex` 解释器验证行为
3. 保持现有函数签名稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
