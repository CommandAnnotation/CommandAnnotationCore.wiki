### Applying CommandAnnotation to your project ( Kotlin Build Script Github Repository )
This page informs how to apply CommandAnnotation to your project. <br>
If you follow these steps, you can apply CommandAnnotation on github repository to your project with <b>Kotlin Build Script</b> .<br>

#### 1. Create a project with Kotlin build script. <br>
#### 2. Add repository to your project.<br>
```kotlin
repositories {
    maven("https://maven.pkg.github.com/milkyway0308/CommandAnnotation") {
        credentials {
            username = properties["gpr.user"] as String
            password = properties["gpr.key"] as String
        }
    }
}
```
#### 3. Select one of these, and write on your build script.
```kotlin
dependencies {
    // Always use lastest version of CommandAnnotation.
    // It is dangerous if CommandAnnotation's major build is changed, but always get lastest version.
    compileOnly("skywolf46:commandannotation:latest.release") {
        isChanging = true
        isTransitive = false
    }
    // Use lastest version of CommandAnnotation 2.
    compileOnly("skywolf46:commandannotation:2+") {
        isChanging = true
        isTransitive = false
    }

}
```
#### 4. Create <b>gradle.properties</b> to project root. Replace <> wrapped item to your content.<br>
####    If you don't know how to make github token, [see here]().
```kotlin
github.username=<Github ID>
github.token=<Github Token>
```
#### 5. Reload project. If lastest build applied to your project, it's done.