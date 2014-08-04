# Create Android assets from SVG

```groovy
[
    [ variant: 'mdpi', size: '32x32' ],
    [ variant: 'hdpi', size: '48x48' ],
    [ variant: 'xhdpi', size: '64x64' ],
    [ variant: 'xxhdpi', size: '96x96' ]
].each {
    item ->
        task("buildIcons${item.variant.capitalize()}", type: com.eowise.imagemagick.tasks.Magick) {
            convert 'resources/icons', { include: '*.svg' }
            into "app/src/main/res/drawable-${item.variant}"
            actions {
                -background('none')
                inputFile()
                -resize(item.size)
                outputFile { filename, extension -> "${filename}.png" }
            }
        }
}
```
