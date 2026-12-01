# Small Joys web map: setup and use

A shared web map for the "Creating the spatial data" part of the lab. Students draw points, lines and polygons on one map, and every feature lands as a row in a shared Google Sheet, which is the attribute table.

- **The map page** (`docs/`) is hosted free on GitHub Pages.
- **The data** lives in a Google Sheet you own. A small Apps Script (`apps-script/Code.gs`) lets the map read and write it.
- **Each tab in the sheet is a layer.** Make one tab per group (Group A to Group E) and a Class tab for the merged table.
- **Row 1 of each tab is that layer's schema.** Whatever field names a group types there become the form students fill in on the map.

Until you connect a sheet, the map runs in **demo mode** with sample data, and edits are saved only in the browser that made them. That's useful for trying it out before class.

## One-time setup (about 15 minutes)

### 1. Make the Google Sheet

1. Create a new Google Sheet, for example "Small Joys class data".
2. Add a tab for each layer. There are two ways to set this up:
   - **One class layer (simplest):** a single `Class` tab. Students draw each joy and fill in its attributes on one shared map, which is how most GIS work happens. If groups build attribute tables first, give them tabs named `_Group A`, `_Group B` and so on. The `_` keeps those tabs off the map. With only one layer, the map hides the Layer menu and the "Show all layers" checkbox.
   - **A layer per group:** tabs named `Group A` … `Group E` plus `Class`. Each group draws its own layer, and **Show all layers** puts them side by side for comparison (see "Running it in class").
3. Leave row 1 empty for now, or type in starting field names. Students can fill in their own during the lab.

### 2. Add the script

Make the script a **standalone** project, not one attached to the sheet. Anyone who can edit a sheet can also open and change the script attached to it, and this script runs as you. A standalone script is a separate file in your Drive that students never see, even if they can edit the sheet.

1. Go to [script.google.com](https://script.google.com) and click **New project**. Rename it, for example "Small Joys map backend".
2. Delete the placeholder code, paste in everything from `apps-script/Code.gs`, and click **Save**.
3. Set `SHEET_ID` near the top of the script to your sheet's ID. That's the long code between `/d/` and `/edit` in the sheet's web address.
4. Optional: to keep the map private to your class, set a class code too, for example `const CLASS_CODE = 'joys2026';`. Students type it once, and their browser remembers it. The code is stored only in the script, never in the public web page.

If students will never have edit access to the sheet, you can instead paste the script into the sheet itself (**Extensions > Apps Script**) and leave `SHEET_ID` empty. That version also adds a "Small Joys map" menu to the sheet.

### Locking the system columns

If you share the sheet with students (for example, so groups can type their own field names in row 1), protect the grey `fid`, `geom_type` and `geometry` columns on each tab:

1. Select columns A–C on the tab.
2. Choose **Data > Protect sheets and ranges > Add a sheet or range**.
3. Click **Set permissions** and choose **Only you**.

The script runs as you, so the web map can still write those columns. Students can still edit their own fields. Because a protected column runs through every row, students can't delete whole rows in the sheet either. They delete features from the map instead.

### Moving everything to another Google account

To move the setup to a different account (for example, from a personal Gmail account to another one):

1. Share the sheet and the script project with the other account, or download them and upload them again. Then, signed in to the other account, use **File > Make a copy** on each one.
2. In the copy of the script, set `SHEET_ID` to the copied sheet's ID.
3. Deploy the copied script as a new web app (step 3 below) and put its new URL in `docs/config.js`. Deployments and their URLs don't come along with a copy.
4. Check that the column protections were copied. If any are missing, redo them.

### 3. Deploy it as a web app

1. Click **Deploy > New deployment**. Click the gear icon and choose **Web app**.
2. Set **Execute as: Me** and **Who has access: Anyone**.
3. Click **Deploy** and authorize it. Google will warn that the app isn't verified, because you wrote it yourself. Click **Advanced > Go to (project name)**.
4. Copy the **Web app URL**, which ends in `/exec`.

> If a university-managed Google account doesn't allow "Anyone" access, use a personal Google account to own the sheet and script. Students don't need Google accounts either way.

### 4. Connect the map and publish it

1. Open `docs/config.js` and paste the URL between the quotes: `scriptUrl: 'https://script.google.com/macros/s/.../exec'`.
2. Commit and push to GitHub.
3. On GitHub, go to **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/docs`, and save.
4. After a minute or two, the map is live at `https://<your-username>.github.io/<repository-name>/`. GitHub Pages on a free account needs the repository to be public.

Tip: give your class map its own repository (copy `docs/` and `apps-script/` into it) rather than publishing from a copy of this guide. That keeps your class's settings separate from the shared materials.

**If you change the script later:** go to **Deploy > Manage deployments**, click the pencil icon, choose **New version**, and deploy. This keeps the same URL. Choosing "New deployment" would create a different URL.

## Adding a scanned paper map to trace over

You can put one georeferenced scan, such as a demo FieldPapers map you've marked up yourself, under the drawing layers. It demonstrates heads-up digitizing: you or the class trace its markings on screen, the way they would in desktop GIS. Students don't need their own maps scanned, because they know where their joys are and can draw them straight onto the basemap. A box at the top right of the map lets them turn the scan on and off, change its transparency, and zoom to it.

**1. Georeference the scan in QGIS**

1. Add an OpenStreetMap basemap (**Browser panel > XYZ Tiles > OpenStreetMap**) so you have something to match against.
2. Open **Layer > Georeferencer** and load the scan.
3. Add at least 4 control points spread across the scan (building corners and path intersections work well). For each one, click the point on the scan, choose **From Map Canvas**, and click the same spot on the basemap.
4. In **Transformation Settings**, choose **Polynomial 1** (or **Thin Plate Spline** if the paper was warped), and set **Target CRS: EPSG:3857**. This is important, because 3857 is the projection the web map uses. Pick an output file and start georeferencing.

If you use FieldPapers instead, download its GeoTIFF and continue from step 2. If the GeoTIFF isn't in EPSG:3857, choose that CRS when you save in step 2.

**2. Save it as a web image**

Browsers can't display GeoTIFFs, so save a copy as a JPG:

1. Right-click the georeferenced layer and choose **Export > Save As…**
2. Set **Format: JPEG** and **CRS: EPSG:3857**, and set the **Resolution** so the image is about 2000–3000 px wide. Aim for under 5 MB so it loads quickly on lab computers.
3. Save it into the repository as `docs/overlays/demo_map.jpg`.

**3. Tell the map where it goes**

1. Load the JPG in QGIS, then open **Layer Properties > Information** and copy the **Extent** line. It looks like `-8584612.11,4710601.70 : -8583797.56,4711284.82`.
2. In `docs/config.js`, replace `overlay: null` with:

   ```js
   overlay: {
     name: 'Demo paper map',
     image: 'overlays/demo_map.jpg',
     extent: 'PASTE THE EXTENT HERE',
     opacity: 0.7
   },
   ```

3. Commit and push. Once GitHub Pages updates, the scan appears for everyone.

**4. Pick a basemap that doesn't match the scan**

A FieldPapers print is built from OpenStreetMap-style tiles. If the web map uses the same street map, the scan and the basemap look nearly identical, and it's hard to see what's being traced. In `docs/config.js`, set `basemap` to one that looks different:

| Setting | What it shows |
| --- | --- |
| `'light'` (default) | Light gray Esri map: quiet background, buildings still visible |
| `'imagery'` | Aerial photo: good for comparing the drawing with what's really on the ground |
| `'topo'` | Esri topographic map |
| `'streets'` | OpenStreetMap: closest to a FieldPapers print |
| `'none'` | Blank background: students see only the scan and their own shapes |

Students can switch basemaps from the **Basemap** menu in the top bar. Each student's choice only changes their own screen.

It's worth a quick look in class at how closely the scan lines up with the basemap. The mismatch is the georeferencing error, and where students choose to trace (the scan or the "real" building underneath) is another place where a person is making the data.

## Limiting where students can map

To keep shapes on or near campus, set a box in `docs/config.js`:

```js
editBounds: [[38.9310, -77.0965], [38.9490, -77.0780]],   // [[south, west], [north, east]]
```

The map then shades everything outside the box, outlines it with a dashed line, and stops students from panning far away. A point, line or polygon with any part outside the box is rejected with a message explaining why. That includes reshaping an existing shape so it crosses the edge.

To find the numbers, right-click a spot on Google Maps or OpenStreetMap to copy its latitude and longitude. Use the south-west corner of the area you want, then the north-east corner.

The map page's check can be bypassed by anyone who knows how. To make the sheet reject outside shapes as well, set `EDIT_BOUNDS` near the top of the Apps Script to the same box, then redeploy (**Deploy > Manage deployments > Edit > New version**).

## Setting up fields (the attribute table)

- **Field names go in row 1** of a tab, to the right of the grey `fid`, `geom_type` and `geometry` columns. The script adds those three columns itself. Students can rename, add or delete fields at any time; they show up on the map after the next refresh.
- **Dropdowns:** select the column, including row 2, and use **Data > Data validation > Dropdown**. The map turns it into a drop-down menu. Use this for controlled vocabularies like category or time of day.
- **Checkboxes:** **Insert > Checkbox** on the column becomes a yes/no box on the map.
- **Number rules** (for example "is between 1 and 5") become number boxes with that range.
- Any other column is free text.
- **To take a tab off the map**, hide it or start its name with `_` (for example `_scratch`).
- **Rows can be typed in before mapping.** If a group builds its table in the sheet first (for example, combining members' paper tables into a group table), those rows show on the map as having no geometry, and students click **Add shape** in the attribute table to draw each one. This matches the lab's order: tabular data first, then spatial data.

Don't edit the `geometry` column by hand. It holds each shape as GeoJSON text.

## Running it in class

The steps below are for the layer-per-group setup. With a single `Class` layer, students just draw and fill in attributes, and the comparison step happens in the group attribute tables instead.

**Group stage.** Each group picks its tab from the **Layer** menu and draws its 20 joys. The drawing tools are on the left of the map: marker (point), line and polygon. The map checks for classmates' edits every 15 seconds, and **Refresh** checks right away.

**Comparing.** Tick **Show all layers** to see every group's layer in its own color, with one combined attribute table. In that table:

- **n/a** means the layer doesn't have that field at all.
- **A blank cell** means the field exists but nobody filled it in.

That difference (no field versus no value) is a ready way into talking about null values, and the combined table shows directly what has to be reconciled to merge the groups' data.

**Class stage.** Once the class agrees on a schema, type those field names into row 1 of the `Class` tab. Then students either redraw onto the Class layer, or you copy rows over in the sheet. The geometry text copies with them.

**Into desktop GIS.** **Download GeoJSON** saves the layer you're looking at (or all of them) as a file that QGIS or ArcGIS Pro can open. In QGIS, mixed points, lines and polygons load as three sublayers. The sheet itself can be downloaded as CSV from **File > Download**.

## Teaching hooks built into the tool

- **fid vs. your own ID.** The map gives every row an automatic `fid`, like FID or OBJECTID in a GIS. Any ID scheme your students devise (for example, number + initials + group letter) still needs its own field, which they design. It's a good moment to ask why the software's ID and the class's ID are different things.
- **Precision.** Coordinates are rounded to 6 decimal places (about 10 cm), which is still far more precise than a hand-drawn joy. That's a ready example of false precision.

## Privacy

The map page is public. Without a class code, anyone who finds the web app URL could see the data. Set `CLASS_CODE` if that matters for your class, and pair it with the data-swapping step from the lab. You keep full control in the sheet: delete rows, hide tabs, or disable the deployment (**Deploy > Manage deployments > Archive**) when the unit ends.

## Student quick guide

1. Open the class map link (enter the class code if asked).
2. Choose your group in the **Layer** menu. If there's a scanned paper map, use the box at the top right to turn it on or off and to change its transparency so you can trace its markings.
3. Pick a tool on the left of the map: **marker**, **line** or **polygon**. Click to place it. For lines and polygons, click each corner, then click the last point again to finish.
4. Fill in your group's fields and click **Save**.
5. Click any shape to edit its attributes, reshape it or delete it. Click a row in the table to zoom to it.
