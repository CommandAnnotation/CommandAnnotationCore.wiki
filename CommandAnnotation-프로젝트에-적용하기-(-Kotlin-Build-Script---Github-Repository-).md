### CommandAnnotation 프로젝트에 적용하기 ( Kotlin Build Script / Github Repository )
CommandAnnotation을 Github Repository로 적용하는 방법을 안내합니다. <br>
다음의 과정을 거치면 안정적으로 GitHub Repository에서 개발중인 프로젝트로 CommandAnnotation을 적용할 수 있습니다.<br>

#### 1. 그래들 프로젝트를 만듭니다. <br>
#### 2. 레포지토리에 다음과 같이 추가합니다.<br>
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
#### 3. 디펜덴시와 다음 중 하나를 골라 입력합니다.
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
#### 4. gradle.properties 파일을 프로젝트 루트에 만들고, 다음과 같이 작성합니다. <br><>으로 감싸진 내용은 <> 안의 내용으로 교체해 주세요.<br>
####    만약 깃허브 토큰을 만드는 방법을 모르신다면, [이 링크]()에서 확인하세요.
```kotlin
github.username=<깃허브 아이디>
github.token=<깃허브 토큰>
```
#### 5. 프로젝트를 다시 불러옵니다. CommandAnnotation의 최신 빌드가 디펜덴시에 추가되었으면 성공입니다.