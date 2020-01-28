
#### project/build.gradle:
```sh
allprojects {
    repositories {
        maven { url 'https://dl.bintray.com/iamdangerous/FakeResponse/' }
    }
}
```

#### app/build.gradle:
```sh
android{
    kotlinOptions {
        jvmTarget = JavaVersion.VERSION_1_8.toString()
     }
}
    
implementation ('com.rahullohra.fakeresponse:fakeresponse:$latestVersion')
```