Welcome to the HoriGroup wiki!

# 使用
将下列代码添加进project层面的build.gradle文件中
``` gradle

allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' }
    }
}
```

然后在app的build.gradle里面
``` gradle

dependencies {
    //...
    implementation 'com.github.kfdykme:HoriGroup:1.1.6'
}
```