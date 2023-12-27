# Block Picker Mod Compat

To integrate Block Picker into your mod follow these easy steps!
1. Add the following line to your repositories section in your build.gradle file:
```
repositories {
    maven {
        name = "Repsy"
        url = "https://repo.repsy.io/mvn/chappie"
    }
}
```
2. Add the following line to your dependencies section in your build.gradle file: 
```    
dependencies {
    implementation fg.deobf("calibermc:buildify:0.1.0-1.18.2b")
}
``` 