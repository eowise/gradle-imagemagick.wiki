```groovy
task resize(type: com.eowise.imagemagick.tasks.Magick) {
    convert 'img', { include '*.png' }
    into 'outputDir'
    actions {
        -background('none')
        inputFile()
        -resize('50%')
        outputFile()
    }
}
```