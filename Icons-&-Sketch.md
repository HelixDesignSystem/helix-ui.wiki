**TODO: move to internal wiki**

Audience 
----- |
Contributors

# Working with Icons within Sketch

## Configuring SVGO Compressor
To ensure that SVGs exported from Sketch are at the smallest possible file size, please follow instructions below.

1. **Download and install the [SVGO Compressor](https://github.com/BohemianCoding/svgo-compressor) plugin**
2. With Sketch open, go to **Plugins > SVGO Compressor > About SVGO Compressor**
3. In the modal that appears, click **Edit SVGO Settings...**.
    * This should open the configuration file in a text editor.
4. **Add the following plugins to the configuration** (if necessary):
    * `convertShapeToPath`
    * `convertPathData`
5. **Save and close** the configuration.


# Importing a New Icon
To ensure that the Sketch file remains as tidy as possible, please follow instructions below.


## 1. Setup
1. Open [HelixUI-Icons](https://github.com/rackerlabs/helix-ui/raw/design/src/sketch/HelixUI-Icons.sketch) in Sketch

## 2. Creating the Symbol
For each new icon you wish to add:

1. **Open Finder to the location of the icon**
2. **Click and drag the icon from the Finder window into Page 1 of the sketch document**
3. **Ungroup the imported shape** (⌘⇧G) to reveal the shape within.
    * Groups sometimes confuse the SVG export algorithm.
4. **Verify and correct boolean path operations** (union, subtract, etc.)
    * Layers may get rearranged in the import.
5. **Scale** (⌘K) the shape to satisfy the following:
    * Max Height: 32px
    * Max Width: 32px
    * _Do not scale with the resize handles, this will warp the geometry of the paths._
6. With the shape still selected, click **Create Symbol**
7. **Name the symbol appropriately, beginning with `icon/`**
    * _this will automatically sort the exported SVG into an "icon" directory_
      * If possible, try to follow the same naming used in [FontAwesome](http://fontawesome.io/cheatsheet/).
          * This will ease the transition of existing applications, because developers 
            are already familiar with these icon names.
8. **Remove the instance of the symbol from Page 1.**


## 3. Adjusting the Symbol
For each new icon symbol, switch to the `Symbols` page in the Sketch document and follow these steps:

1. Select the newly created symbol in the layer list on the left.
2. Resize the artboard to ensure it is 32px wide by 32px tall.
    * This is important to make sure that all icons are a predictable geometry.
3. Vertically and horizontally center the shape to the artboard.
4. Arrange the new symbol near the rest to keep the Symbols page tidy.
5. Repeat for each new Symbol


## 4. Making the Symbol Exportable
For each new icon symbol:

1. **Select the artboard of the symbol**
    * make sure it's the arboard and _not the shape within it_
2. Click **Make Exportable** on the bottom right of the window
3. **Verify the following export settings:**
    * _Size_: blank
    * _Prefix/Suffix_: blank
    * _Format_: SVG
    * _I'd recommend creating an export preset in Sketch_
4. **Verify the export button displays `Export icon/...`**
    * If the button does not show this, remove the export setting and return to step 1.

## 5. Exporting Icons as SVG
1. In the menu bar, select **Share > Export...** (⌘⇧E)
2. Verify that **Export All** is checked
3. Click **Export** to begin exporting all of the icons.
4. Choose a location to place your exported SVGs
    * The "icon" directory will be created (if not present) upon export because of the name of the Artboard.
5. Click **Export**
    * You will see a notification at the bottom of the window with some stats from
      the SVGO Compressor.
    * For example: `37 SVG files compressed by 66.51%, from 54487 bytes to 18245 bytes`
6. SVGs are now ready to be included into HelixUI
