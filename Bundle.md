## Bundle
> /Library/Application Support/N95/THEMENAME.bundle
* The bundle is the folder that contains all of your images and info.plist file.
* The name of this bundle is what will show up in the N95 Theme Picker
* Including it in your deb project you would need to put it in
```
PROJECTFOLDER/layout/Library/Application Support/N95/THEMENAME.bundle
```

The bundle contains: [Mask](https://github.com/nahtedetihw/N95WIKI/wiki/Bundle-Contents#mask), [Overlay](https://github.com/nahtedetihw/N95WIKI/wiki/Bundle-Contents#overlay), [Underlay](https://github.com/nahtedetihw/N95WIKI/wiki/Bundle-Contents#underlay), [BlurMask](https://github.com/nahtedetihw/N95WIKI/wiki/Bundle-Contents#blurmask), [info.plist](https://github.com/nahtedetihw/N95WIKI/wiki/Bundle-Contents#info)

**Note:** Not all of these items are required

The recommended size for all images are **1100x1100** .

Themes can become very hefty, so my recommendation would be to compress all of the images in your theme using a service like [TinyPNG](https://tinypng.com)

## Mask
> Mask.png
* The Mask is used to define the part of the artwork that will show
* The image will be black and transparent: black is the part that will display the artwork, transparent is the part that will not show up

## Overlay
> Overlay.png
* The Overlay is used to display a separate image above the artwork
* The image can be in color

## Underlay
> Underlay.png
* The Underlay is used to display a separate image underneath the artwork
* The image can be in color

## BlurMask
> BlurMask.png
* The BlurMask is used to display a blur effect view underneath all images
* The image will be black and transparent: black is the part that will display the blur, transparent is the part that will not show up
* The blur effect style will need to be defined in the info.plist

## info
> info.plist
* The info.plist is used to obtain information like author, suggestor & blurEffect
* **author** is used to define the theme creator's name which will be presented inside the theme picker of N95 settings
* **suggestor** is used to define the name of the person who suggested a theme for you to make
* **blurEffect** will allow the theme creator to choose between none, dark or light
* `None = 0`
* `Dark = 1`
* `Light = 2`

**Example info.plist**
```objc
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
	<dict>
		<key>author</key>
		<string>Ethan Whited</string>
		<key>suggestor</key>
		<string>Ethan Whited</string>
		<key>blurEffect</key>
		<integer>1</integer>
	</dict>
</plist>
```

## Example theme
> ModernBlur.bundle
* You can download an example theme [here](https://www.dropbox.com/s/nl3s8jxboto9hjf/ModernBlur.bundle.zip?dl=0)