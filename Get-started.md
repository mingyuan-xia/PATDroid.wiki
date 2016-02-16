# Add PATDroid to the project
Everything starts with cloning the repo

* Intellij: Add as a submodule to your project
* Eclipse: Import to Eclipse and add this project to your project as a "project dependency"
* Gradle: Include this project in the top-most `settings.gradle` and add dependency to 'build.gradle'
```gradle
dependencies {
  compile project(':PATDroid')
}
```

* Android Studio: similar to Gradle configuration
 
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
* To execute this example, you need the `patdroid-1.0.jar` and the Android SDK stub jar file ('ReflectionClassDetailLoader`) reads the function prototypes reflectively. It is commonly located at `<android_sdk_home>/platforms/xxx.x.x/android.jar`. The following command illustrates the case:
```
java -cp "patdroid-1.0.jar:android.jar:your_project.jar" <your_main_class_name>
```
