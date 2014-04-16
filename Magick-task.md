* [Methods](#magick-methods)
  * convert
  * files
  * into
  * rename
* Examples

This task wrap the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line executable. To use the Magick task, you must provide a set of files to process with the `files()` method, and a sequence of actions applied to theses files with the `convert()` method. You can also provide an output directory for processed files witch can be renamed on the fly. 

There is an exemple of Magick task :

```groovy
task addShadow(type: com.eowise.imagemagick.tasks.Magick) {
    convert {
        -resize('50%')
    }
    files fileTree('img', { include: '*.png' })
    to 'outputDir'
}
```
## Magick methods

### `convert`

##### Signature

```groovy
public void convert(Closure closure)
```
`convert` accepts a closure witch is converted to a string and added as arguments to the [ImageMagick convert](http://www.imagemagick.org/script/convert.php) command line.

##### Parameters

You can add a [stack](http://www.imagemagick.org/script/command-line-processing.php#stack) with the `stack` closure.

### `files`

##### Signature

```groovy
public void files(String path, PatternSet pattern)
```

`files` is used to specify the input files processed by the task.

##### Parameters

<dl>
  <dt>path</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>pattern</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

### `into`

##### Signature

```groovy
public void into(String path)
public void into(Closure closure)
```

### `rename`

##### Signature

```groovy
public void rename(Closure closure)
```