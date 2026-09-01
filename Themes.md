DesktopWidget provides a built-in theme system that allows users to change the visual appearance of the desktop widget.

## Built-in Themes

DesktopWidget includes built-in themes that can be selected directly from the theme settings.

Each theme controls the clock background, dial, and clock hands.

## Selecting a Theme

To select a theme:

1. Open **Settings**.
2. Go to the **Theme** page.
3. Select a theme from the theme list.
4. The selected theme will be applied immediately.

## Theme Appearance

Themes can include:

- Background graphics
- Clock face graphics
- Hour hand
- Minute hand
- Second hand

Themes can also work with the application's configurable text color, background color, transparency, and other display settings.

## Importing a Custom Theme

DesktopWidget supports importing custom themes packaged as ZIP files.

To import a theme:

1. Open **Settings**.
2. Go to the **Theme** page.
3. Click **Import Theme**.
4. Select a `.zip` theme package.
5. DesktopWidget will validate the package.
6. If the required files are present, the theme will be imported.

A valid theme must contain both:

- `bg.png`
- `face.png`

Clock hand images are optional. If they are not included, DesktopWidget will use the default clock hands.

## Theme Package Structure

A recommended theme package uses the following structure:

    My Theme.zip
    └── My Theme/
        ├── bg.png
        ├── face.png
        ├── Hour_Hand.png
        ├── Minute_Hand.png
        └── Second_Hand.png

A flat package structure is also supported:

    My Theme.zip
    ├── bg.png
    ├── face.png
    ├── Hour_Hand.png
    ├── Minute_Hand.png
    └── Second_Hand.png

## Theme File Requirements

Theme images must follow these requirements:

- PNG format
- RGBA with transparency support
- 400 × 297 pixels
- Required filenames must match exactly
- `bg.png` and `face.png` are required

For detailed image dimensions, coordinates, layer order, clock hand design rules, and package requirements, see the [Theme Development Guide](https://github.com/Cherish95279/DesktopWidget/blob/main/docs/THEME_DEV_GUIDE_EN.md).

## Theme Name

For a folder-based theme package, the folder name is used as the theme name.

For a flat package, the ZIP filename is used as the theme name.

If an imported theme has the same name as an existing theme, DesktopWidget automatically adds a suffix such as `_2` or `_3` instead of overwriting the existing theme.

## Customization

The appearance of a theme can be combined with DesktopWidget's display settings.

Users can customize:

- Background color
- Transparency
- Theme intensity
- Font
- Font size
- Text color

These settings allow the same theme to be adapted to different desktop styles.

## Creating Your Own Theme

Anyone can create custom themes for DesktopWidget.

If you want to design your own theme, see the [Theme Development Guide](https://github.com/Cherish95279/DesktopWidget/blob/main/docs/THEME_DEV_GUIDE_EN.md) for the complete technical specifications.