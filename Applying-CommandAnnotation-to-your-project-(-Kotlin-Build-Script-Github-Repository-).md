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
    // 항상 CommandAnnotation의 최신 빌드를 사용합니다.
    // CommandAnnotation의 메이저 빌드가 변경될 경우 API가 들어엎어지기 때문에 위험하지만, 항상 최신 버전을 가져올 수 있습니다.
    compileOnly("skywolf46:commandannotation:latest.release") {
        isChanging = true
        isTransitive = false
    }
    // CommandAnnotation 2 빌드의 가장 마지막 빌드를 가져옵니다.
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