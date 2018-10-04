Latest Build
```groovy
buildscript {
    repositories {
        mavenCentral()
    }

    dependencies {
        classpath 'com.eowise:gradle-imagemagick:0.4.0'
    }
}

```
Snapshot Build
```groovy
buildscript {
    repositories {
        maven {
            url 'https://oss.sonatype.org/content/repositories/snapshots/'
        }
    }

    dependencies {
        classpath 'com.eowise:gradle-imagemagick:0.3.0-SNAPSHOT'
    }
}
```
