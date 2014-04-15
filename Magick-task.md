This task wrap the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line executable. To use the Magick task, you must provide a set of files to process with the `files()` method, and a sequence of actions applied to theses files with the `convert()` method. You can also provide an output directory for processed files witch can be renamed on the fly. 

There is an exemple of Magick task :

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
## Magick methods

### `convert`

`convert` accepts a closure witch is converted to a string and added as arguments to the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line.

You can add a [stack](http://www.imagemagick.org/script/command-line-processing.php#stack) with the `stack` closure.

### `files`

`files` is used to specify the input files processed by the task.

### `to`

### `rename`