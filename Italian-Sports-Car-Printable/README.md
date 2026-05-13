# Italian-Inspired Printable Sports Car

This is an original FreeCAD project for a 3D-printable detailed sports car model inspired by Italian supercar proportions. It is not an exact replica of any Ferrari model and does not include Ferrari logos, badges, or protected branding.

## Features

- Low sports car body shell
- Wheel arches and side intakes
- Separate spoked wheels
- Printable axle pins
- Front splitter
- Rear diffuser
- Rear wing and pylons
- Side mirrors
- Headlight and tail light inserts
- Visual glass inserts
- Optional STL export from the FreeCAD macro

## Folder Structure

| Folder | Purpose |
|---|---|
| `CAD` | FreeCAD macro that generates the car |
| `STL` | Export destination for printable STL files |
| `Docs` | BOM, print settings, assembly notes, and portfolio text |
| `Images` | Place screenshots/renders/photos here |

## Run In FreeCAD

1. Open FreeCAD.
2. Go to `Macro > Macros...`.
3. Copy `CAD/italian_sports_car_printable.FCMacro` into your FreeCAD macro folder.
4. Select the macro.
5. Click `Execute`.

## Export STL Files

Open the macro and change:

```python
EXPORT_STL = False
```

to:

```python
EXPORT_STL = True
```

Run the macro again. Printable STL files will be exported into the `STL` folder.

## Important

This is an original educational/portfolio model. Do not market it as a Ferrari replica or use Ferrari names, logos, badges, or exact body styling for commercial sales.

