# Nodezilla

Draws graphs from JSON files or random generation, built with Python and Matplotlib.

> [!NOTE]
> Archived learning project from 2025. Not maintained.

---

## About

Nodezilla loads graphs (nodes and edges) from a JSON file or generates random ones, and draws them in a small desktop window. Positions, labels and colors can be set per node, or once for the whole graph. I built it to learn how to model graphs in code and how to embed Matplotlib in a GUI.

---

## Tech

Python · CustomTkinter · Matplotlib

---

## Getting Started

```bash
pip install customtkinter matplotlib
python main.py
```

---

## Graph Format

```json
"graph3": {
  "global_settings": { "name": "Triangle", "color": "blue" },
  "nodes": [
    { "pos": [0, 3], "id": 1, "label": "A", "color": "blue" },
    { "pos": [-2.5, -2], "id": 2, "label": "B" },
    { "pos": [2.5, -2], "id": 3, "label": "C" }
  ],
  "edges": [
    { "source": 1, "target": 2 },
    { "source": 2, "target": 3 },
    { "source": 3, "target": 1 }
  ]
}
```

| Field | Meaning |
|---|---|
| `global_settings.name` | Graph name (optional) |
| `global_settings.color` | Overrides all node and edge colors (optional) |
| `nodes[].id` | Unique integer id |
| `nodes[].pos` | Position as `[x, y]`, integers or floats |
| `nodes[].label`, `nodes[].color` | Optional |
| `edges[].source`, `edges[].target` | Ids of the connected nodes |

An example file is in `JSONTools/graph.json`.

---

## License

[MIT](LICENSE) © 2025 MrXMrQ
