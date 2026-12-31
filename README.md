# Wing nuts

Wing nut with rounded wings, dimensions after DIN 315, M4 to M24, thread 7H. `Limits` chooses the middle, the upper or the lower limits of the dimensions.

## Use it in MitCad

**From the Community library** (needs a MitCad Cloud account):

1. Open **Insert from Library** and set **Source** to **Community**.
2. Search for "wing nut", select **Download**, then **Insert**.

**From GitHub** (no account needed):

1. Open **Tools > Libraries > Library Sources...**, add `https://github.com/zrudomino/mitcad-wing-nuts` and select **Fetch**.
2. Open **Insert from Library** and search for "wing nut".

Use one of the two, not both. Choose `Size` and `Limits` and place the nut on a hole.

Tested with MitCad 0.99.0. The parts list counts nuts with different `Limits` in one row, because the designation names the size only.

## Where the dimensions come from

The standard itself was not read, and this library does not claim that the nut conforms to it. The dimensions come from published data sheets and tables for DIN 315:

- [Böllhoff, product data sheet](https://eshop-hu.boellhoff.com/out/media/pdf/DIN_315_Messing___en.pdf): M5 to M12, minimum and maximum
- [Blohm, data sheet B0603](https://www.blohm-gmbh.de/): M4 to M20, the main dimensions
- [fasteners.eu](https://www.fasteners.eu/standards/din/315-D/): all sizes, minimum and maximum, and the radii

Where they give the same dimension, they agree. The minimum values of M4, M16, M20 and M24, all values of M24 and the radii come from fasteners.eu alone. The table at [fasten.it](https://www.fasten.it/en/norms/norm/din_315) was used for comparison; its height of M12 differs and was not used.

The thread's minor diameter is calculated from the basic profile of the ISO metric thread. The tolerance 7H follows DIN's published list of changes for the 2016 edition.

## This library's own choice

- The middle values: halfway between minimum and maximum.
- The edge radius of M4 to M8, for which the table only says "rounded".
- The root radius of M20: 7.8 mm. The table says about 8 mm.
- The other radii are the approximate values of the fasteners.eu table.

## Problems

Report them at https://github.com/zrudomino/mitcad-wing-nuts/issues.

## License

Apache-2.0, see `LICENSE`.
