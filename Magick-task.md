This task wrap the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line executable.

```groovy
task addShadow(type: com.eowise.imagemagick.tasks.Magick) {
    convert {
        stack {
            +clone
            -background('black')
            -shadow('25x3+0+1.5')
        }
        +swap
        -background('none')
        -layers('merge')
        +repage
    }
    files fileTree('img', { include: '*.png' })
    to 'outputDir'
}
```

## `convert`

`convert` accepts a closure witch is converted to a string and added as arguments to the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line.

You can add a [stack](http://www.imagemagick.org/script/command-line-processing.php#stack) with the `stack` closure.

## `files`

`files` is used to specify the input files processed by the task.

## `to`

## `rename`