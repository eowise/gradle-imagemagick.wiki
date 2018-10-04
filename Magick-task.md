* [Methods](#magick-methods)
  * convert
  * into
  * actions
* Examples

This task wrap the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line executable. To use the Magick task, you must provide a set of files to process with the `convert()` method, and a sequence of actions applied to theses files with the `actions()` method. You can also provide an output directory for processed files which can be renamed on the fly. 

There is an exemple of Magick task :

<a name="example"></a>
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
## Magick methods

### `convert`

```groovy
public void convert(String path, PatternSet pattern)
```

`convert` is used to specify the input files processed by the task.

<dl>
  <dt>path</dt>
  <dd>This is the base path where are input files</dd>

  <dt>pattern</dt>
  <dd>A <a href="https://www.gradle.org/docs/current/javadoc/org/gradle/api/tasks/util/PatternFilterable.html">PatternFilterable</a> used to select input files</dd>
</dl>

### `into`

```groovy
public void into(String path)
public void into(Closure closure)
```

### `actions`

```groovy
public void actions(Closure closure)
```
`actions` closure is converted to a string and added as arguments to the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line.

The example [above](#example) is translated to `-background none test.png -resize 50% test.png`.

You can add a [stack](http://www.imagemagick.org/script/command-line-processing.php#stack) with the `stack` closure.
