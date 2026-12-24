# Point Coordinates – free Revit add-in (Revit 2022–2027)

**by Triple S**

Get the real coordinates of any point, pile or footing corner – like a Revit spot coordinate, but in a **live list**, a **schedule** and **Excel**.

**⬇️ Download:** [Point_Coordinates_V.01.zip](https://github.com/TripleS-BIM/Point-Coordinates/raw/main/Point_Coordinates_V.01.zip)

**🎬 Video guide:** _coming soon_

---

## What it does

- **Relative to Survey Point** (shared / real coordinates) or **Project Base Point**. Switching updates every point.
- **Units:** metres (0.000) or millimetres (0).
- **Three ways to add points**
  - **Point Manually** – click anywhere in a plan; Revit snaps to centres, corners, edges and intersections. Space = finish.
  - **Center of Element** – one point at the centre of each selected pile or column.
  - **Corner of Element** – a point on every corner of each selected footing / pile cap / slab, starting at the south-west corner, anticlockwise (F1 → F1-1 … F1-4).
  - Select elements the normal Revit way (click, Ctrl+click, box). Points appear at once. Click empty space or press Space = done, Esc = cancel.
- **Names:** Next mark + count-up step (P0102 +1 → P0103). Rename by double-click / F2, Renumber…; names stay unique.
- **Live window:** moving, copying, deleting or undoing points in Revit updates the list. Click a row to select the point, double-click a coordinate to move the point by typing.
- **Show labels / Spot coordinates** – live switches; labels are placed without overlapping.
- Points are always visible in the plan you make them in – also for piles and footings cut by the view range.
- **Schedule** "Point Coordinates" and **Export to Excel** (.xlsx) for the surveyor.
- **Marker shape:** compass star (default), survey target or survey station, in Triple S yellow. With nothing selected the shape is used for new points; select points first to change them. Marker size changes live (selected points, or all if none is selected).
- **Tag with:** Text (Mark) is always available; every Generic Model tag family you load (one that shows the Mark) appears in the list too.
- Points are Generic Models – if you can't see them, check Visibility/Graphics: Generic Models and the "Point Coordinates" sub-category must be on (also in the view template). The tool warns you when new points are hidden.

## Install

**Requirement:** Microsoft **.NET 10 SDK** (free). The installer checks for it and asks `Install it now [Y,N]?` – press **Y** and it installs automatically (needed only once).

1. Download the zip and unzip it into a **new** folder. Close Revit.
2. Double-click **`BUILD_AND_INSTALL.bat`** (press **Y** if it asks for the .NET 10 SDK). It builds and installs for every Revit 2022–2027 on your PC.
3. Start Revit and choose **Always Load**.
4. The button is on Revit's **Add-Ins** tab → **Point Coordinates**.

To remove: close Revit and run `UNINSTALL.bat` (your points stay in the models).

> If Revit shows an error about "Results Explorer" at start-up, update Revit with Autodesk Access first, then run `BUILD_AND_INSTALL.bat` again.

## Files in the zip

| File | What it is |
|---|---|
| `BUILD_AND_INSTALL.bat` | builds + installs for every Revit 2022–2027 found |
| `UNINSTALL.bat` | removes the add-in |
| `README.txt` | full user guide |
| `src\` | C# source |

## What's new

**V.01 (24 Dec 2026)** – first release.

## Support

Questions or problems: **tech.sabrisalah@gmail.com**

More free tools from Triple S: [RVT to NWD](https://github.com/TripleS-BIM/RVT-to-NWD) · [Navisworks Coordination Tools](https://github.com/TripleS-BIM) · [YouTube @TripleS-BIM](https://www.youtube.com/@TripleS-BIM)
