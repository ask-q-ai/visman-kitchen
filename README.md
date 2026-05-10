# VisMan Kitchen

Reusable 3D kitchen appliance components for VisMan scenes. All components use `context: threejs` and are composed from `box` and `cylinder` primitives.

## Components

### `fridge`

Tall body with a door panel and a vertical handle.

| Binding | Type | Description |
|---------|------|-------------|
| `bodyColor` | string (hex) | Color for the main fridge body and door |
| `handleColor` | string (hex) | Color for the door handle |

### `stove`

Cooktop body with four burner rings and a control panel strip.

| Binding | Type | Description |
|---------|------|-------------|
| `bodyColor` | string (hex) | Color for the stove body |
| `burnerColor` | string (hex) | Color for the burner rings |

### `kettle`

Tapered cylinder body with a spout, a handle, and a lid.

| Binding | Type | Description |
|---------|------|-------------|
| `bodyColor` | string (hex) | Color for the kettle body and spout |
| `accentColor` | string (hex) | Color for the handle and lid |

### `blender`

Motor base with a transparent jug and a fitted lid.

| Binding | Type | Description |
|---------|------|-------------|
| `baseColor` | string (hex) | Color for the motor base and lid |
| `jugColor` | string (hex) | Color for the blender jug |

### `utensils`

A cylindrical holder containing three utensil handles of varying heights.

| Binding | Type | Description |
|---------|------|-------------|
| `holderColor` | string (hex) | Color for the holder container |
| `utensilColor` | string (hex) | Color for the utensil handles |

## Demo Scenes

- **`scenes/kitchen-counter-demo.yaml`** — Kettle, blender, and utensils arranged on a kitchen counter with a stove positioned behind. Warm lighting.
- **`scenes/appliance-showroom-demo.yaml`** — All 5 appliances in a row on a neutral studio floor, each with a canvas label. Even studio lighting.

## Usage — `componentRef` import example

```yaml
objects:
  - id: my-kettle
    from:
      githubUser: ask-q-ai
      repo: visman-marketplace
      path: packages/visman-kitchen/components/kitchen.yaml
      name: kettle
    position:
      x: 0
      y: 0
      z: 0
    bindings:
      bodyColor: "#C0392B"
      accentColor: "#2C2C2C"
```
