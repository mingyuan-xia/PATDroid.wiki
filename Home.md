Get started with PATDroid.

# Add PATDroid to the project
Everything starts with cloning the repo

## Intellij
* Add as a submodule to your project

## Eclipse
* Import to Eclipse
* Add this project to your project as a "project dependency"

## Gradle
* Include this project in the top-most `settings.gradle`
* Add dependency
```gradle
dependencies {
  compile project(':PATDroid')
}
```

## Android
* Add PATDroid as a module (see Gradle section)
 
# A self-explainable example
```java
import patdroid.core.ClassInfo;
import patdroid.core.MethodInfo;
import patdroid.core.ReflectionClassDetailLoader;
import patdroid.dalvik.Instruction;
import patdroid.smali.SmaliClassDetailLoader;

// when a class is not loaded, load it with reflection
ClassInfo.rootDetailLoader = new ReflectionClassDetailLoader();
// pick an apk
ZipFile apkFile = new ZipFile(new File("path/to/your/apk"));
// load all classes, methods, fields and instructions from an apk
// we are using smali as the underlying engine
new SmaliClassDetailLoader(apkFile, true).loadAll();
// get the class representation for the MainActivity class in the apk
ClassInfo c = ClassInfo.findClass("com.example.MainActivity");
// find all methods with the name "onCreate", most likely there is only one
MethodInfo[] m = c.findMethodsHere("onCreate");
// print all instructions
int counter = 0;
for (Instruction ins : m[0].insns) {
    System.out.println("[" + counter + "]" + ins.toString());
}
```

# A Sublime plugin, with PATDroid
Next we will present a Sublime plugin that uses PATDroid to navigate through an Android app project.