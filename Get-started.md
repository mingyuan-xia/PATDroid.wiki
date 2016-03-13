# Add PATDroid to the project
Everything starts with cloning the repo

* Intellij: Add as a submodule to your project
* ~~Eclipse: Import to Eclipse and add this project to your project as a "project dependency"~~
* Gradle: Include this project in the top-most `settings.gradle` and add dependency to 'build.gradle'
```gradle
dependencies {
  compile project(':PATDroid')
}
```

* Android Studio: similar to Gradle configuration

# Retrieve framework classes
PATDroid needs framework classes from the Android SDK. Be sure to have Android SDK and several API levels installed.
In the terminal, use below commands to retrieve framework classes:
```
cd apilevels
./gen.sh path/to/android/sdk/
```
The script should start converting all installed API levels and store the resulting files in the `apilevels/` folder.
If any error occurs, please check your Android SDK installation and make sure `dx` is callable in `PATH`.

# A self-explainable example
```java
import patdroid.core.ClassInfo;
import patdroid.core.MethodInfo;
import patdroid.dalvik.Instruction;
import patdroid.smali.SmaliClassDetailLoader;

// load all framework classes, choose an API level installed
SmaliClassDetailLoader.getFrameworkClassLoader(19).loadAll();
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
    counter++;
}
```

Before running this example, make sure `android-<xx>.dex` is available under `apilevels/` folder.
`getFrameworkClassLoader(xx)` would need this file.