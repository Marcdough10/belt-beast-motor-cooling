# Belt Beast Motor Cooling

CPAP-fed heatsink ducts for the X and Y motors of the **IdeaFormer IR3 V2** belt printer, by **Marcus Doughten** and **Native Research**.

![Motor cooling ducts](images/motor-cooling.png)

Works with the stock toolhead or the [Belt Beast toolhead](https://github.com/Marcdough10/belt-beast-toolhead).

## Build guide

**[Belt Beast Motor Cooling Build Guide (PDF)](Build%20Guide/Belt%20Beast%20Motor%20Cooling%20Build%20Guide.pdf)**

- **Steps 1-9:** motor cooling
- **Steps 10-13:** part-cooling blower for the Belt Beast toolhead. Skip these with the stock toolhead.

## How it works

- Three heatsinks on each motor, held by printed clamps that also duct the air.
- Air goes **in at the orange connector clamp** and **out through the blue top cap**.
- One CPAP blower feeds both motors through a Y connector. It has its own speed knob, so nothing changes in Klipper.
- Left and right parts are mirrored. Print one set of each.

| CPAP housing | Hoses |
|---|---|
| <img src="images/cpap-housing.png" width="380"> | <img src="images/hoses.png" width="380"> |

## What's here

| Folder | Contents |
|---|---|
| `Build Guide/` | Guide as PDF and HTML |
| `Print/` | Print-ready 3MF files: motor cooling, CPAP housing, hose parts, back-wall pass-through |
| `STEP/` | The same parts as STEP |
| `CAD/` | FreeCAD source files |
| `BOM.txt`, `BOM.csv` | Every printed and bought part, with screw sizes |

Print the **cuff fit test ring** before the cuff adapter, and check it on your hose.

## Credits

See [CREDITS.md](CREDITS.md).

## License

Models, CAD and docs: **[CC BY-NC-SA 4.0](LICENSE)**. Build it, remix it, share it. Please don't sell it.
