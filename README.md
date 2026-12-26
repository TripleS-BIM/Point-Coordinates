# Point Coordinates – free Revit add-in (Revit 2022–2027)

**by Triple S**

Get the real coordinates of any point, pile or footing corner – like a Revit spot coordinate, but in a **live list**, a **schedule** and **Excel**.

**⬇️ Download:** [Point_Coordinates_V.01.zip](https://github.com/TripleS-BIM/Point-Coordinates/raw/main/Point_Coordinates_V.01.zip)

**🎬 Video guide:** [Point Coordinates for Revit – how to use it (2 min)](https://youtu.be/JWuew60PAUs)  
**🛠️ Install video (same steps):** [How to install a Triple S Revit add-in](https://youtu.be/G6gZSmLL3XI)

---

## What it does

- **Relative to Survey Point** (shared / real coordinates) or **Project Base Point**. Switching updates every point.
- **Units:** metres (0.000) or millimetres (0).
- **Three ways to add points**
  - **Point Manually** – click anywhere in a plan; Revit snaps to centres, corners, edges and intersections. Esc = stop.
  - **Center of Element** – one point at the centre of each selected pile or column.
  - **Corner of Element** – a point on every corner of each selected footing / pile cap / slab, starting at the south-west corner, anticlockwise (F1 → F1-1 … F1-4). A slab with many separate parts gets the corners / centre of every part.
  - Select elements the normal Revit way (click, Ctrl+click, box). Points appear at once. Esc or the button again = stop (points stay; Ctrl+Z removes them).
  - Points **belong to their element**: move or rotate the footing / pile and its points follow; delete it and its points (and labels) go too.
- **Names:** element points take the element's Mark (or the next free name). Next mark always shows the first free name (P01 …) + count-up step (P0102 +1 → P0103). Rename by double-click / F2, Renumber…; duplicate names are refused.
- **Live window:** moving, copying, deleting or undoing points in Revit updates the list. Click a row to select the point, double-click a coordinate to move the point by typing.
- **Show labels / Spot coordinates** – live switches; labels are placed without overlapping.
- Points are **2D Detail Items**: only in the view where you place them – nothing in 3D, Navisworks or IFC. **Copy to view…** shows the same points in other plans.
- **Schedule** "Point Coordinates" and **Export to Excel** (.xlsx) for the surveyor.
- **Marker shape:** C Circle + cross (default), D Filled dot, G Survey target. Shape and Marker size are live: the selected points, or all points if none is selected – and every new point.
- **Tag with:** Text (Mark) is always available; every Detail Item tag family loaded in the project appears in the list too (use one whose label shows the Mark).
- Can't see the points? Turn on **Detail Items** in Visibility/Graphics or the view template. The tool warns you when a new point is hidden and can turn Detail Items on for you.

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

**V.01 (26 Dec 2026)** – first release: points as 2D Detail Items, marker shapes C / D / G, points follow their element, no overlapping labels, Copy to view…, Esc to stop.

## Support

Questions or problems: **tech.sabrisalah@gmail.com**

More free tools from Triple S: [RVT to NWD](https://github.com/TripleS-BIM/RVT-to-NWD) · [Navisworks Coordination Tools](https://github.com/TripleS-BIM) · [YouTube @TripleS-BIM](https://www.youtube.com/@TripleS-BIM)
