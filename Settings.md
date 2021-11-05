![](https://github.com/Bob-Rust/Bob-Rust-Java/blob/wiki/images/settings.jpg)

# Generator settings
## Background Color
This option changes what background the generator will draw the image on.
You can specify a custom color by pressing `Background Color > Custom` or one of the ingame colors with the selection menu.
If you want to use an unpainted canvas as the default background press `Background Color > Default`. This will use the average color of the empty sign texture. *(This value is hardcoded and cannot be changed)*

## Sign Type
Opens a sign picker dialog. Each sign has a different pixel grid so it is important that you pick the correct sign type.

## Alpha Index
***This option might disappear in the future.***
This is the alpha index that will be used when drawing the image.
To draw an image with moderatly good quality use an index of `2`. This will create a good image in around `5-10` minutes.
To draw an image with high quality use an alpha index of `1`. This yeilds the best result but will take a long time to draw. Usually more than 30 minutes.

## Scaling Type
This option changes how an image is rescaled and drawn.
Depending on what image you want to draw you should choose different options.
For pixelart you should use `NEAREST`.
For images with small artifacts or tears use `BILINEAR` or `BICUBIC`.

## Max Shapes
This is the max amount of shapes that should be generated.
The more shapes that are generated the higher quality the resulting image will be.

## Callback Interval
How often the gui will tool gui will update when generating shapes.

## Clicks Per Second
This is how many times per second the tool will click on the screen when drawing an image.

## Autosave Interval
This is how many clicks between each save the tool should perform.
*Note:* making this interval low could make the drawing process slower. For better drawing times keep this value above `100`.

# Editor settings
Cosmetic settings. These settings will not change how the application draws images.
## Border Color
This is the border color that surounds the screen when the application is fullscreen.

## Toolbar Color
This is the toolbar color.

## Label Color
This is the labal color.

## Reset Editor
This will reset all editor settings to their default states.