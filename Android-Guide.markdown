# Use FeatherCNN in an Android Studio Project

This is an example for beginners to use FeatherCNN in Android Studio 3.1. We start with a blank project which checked "**C++ support**". Current version Android Studio will generate a project using Gradle and CMake. For the Android.mk case, please refer to [**this site**](https://developer.android.com/ndk/guides/prebuilts).
In the following, we illustrate necessary steps to add models and libraries to the project.

### Add library to the project
- In the project navigator, expand the file hierarchy and find the **libs** folder.
- Right click or hold **control** key and click (macOS) on **libs** and open this folder in the popup window.
- Copy the compiled library to this folder. If it is compiled with source code, find your library in `build-android/install/feather`.
- After copy, you should be able to see the library in the navigator.
![android-guide-add-libs-finder.png](/uploads/2A02ECEC51A441DFB19BA4A385A4D963/android-guide-add-libs-finder.png)
![android-guide-add-libs-finish.png](/uploads/268548C4A4D748E2A74ECA77B562EADB/android-guide-add-libs-finish.png)

### Edit CMakeLists.txt
- Open CMakeLists.txt
- Edit the lines as illustrated in the figure.
- The `target_include_directories` tells cmake where to find lib headers.
- The `target_link_libraries` part links our library with your project.
![android-guide-edit-cmakelists.png](/uploads/8FDBBDB21C404C59B99FE77283DDA84C/android-guide-edit-cmakelists.png)

### Edit build.gradle
- Open build.gradle file in the module, NOT that one for the project.
- Add `-fopenmp` flag for the project in case link errors.
- Add `abiFilters` to tell Android Studio only compile supported ABIs. 

![android-guide-edit-gradle.png](/uploads/7D68FB8BA9FB41F38C24AD0ED058AF23/android-guide-edit-gradle.png)
Your project should be able to build with FeatherCNN now.

### Add model to the resources
We need to set up a raw folder in the resources. 
![android-guide-add-raw-folder-menu.png](/uploads/02053E532349487AACE3B74FCA842FAD/android-guide-add-raw-folder-menu.png)
![android-guide-add-raw-folder-popup.png](/uploads/117F282699FC46C8A65B5B597B48BD5D/android-guide-add-raw-folder-popup.png)
Just open the File Explorer or Finder to copy your model here.
![android-guide-add-raw-folder-finish.png](/uploads/17037EBCD29E48A1868944939790F030/android-guide-add-raw-folder-finish.png)

### JNI function calls
In current Android Studio version (3.1), you can see a **cpp** folder with native-libs.cpp in it. Lets begin with the JNI code.
- In the C++ side, it needs to accept a `byte[]` from the Java code with the feathermodel data.
- We copy the data from the JNI, and initialize our net.
- Note that this code snippet put the `forward_net` in a local variable. In real production situations, you should make it persistent through function calls.
 
![android-guide-jni-interface-cpp.png](/uploads/DAABF3D242CA4889BB862FF1C0143C7D/android-guide-jni-interface-cpp.png)
The C++ code snippet:
```C++
extern "C"
JNIEXPORT void
JNICALL
Java_com_tencent_lan_feather_MainActivity_initFeatherNet(
		JNIEnv *env,
		jobject,
		jbyteArray modelData) {
	jsize modelDataLen = env->GetArrayLength(modelData);
	jbyte *modelDataElem = env->GetByteArrayElements(modelData, NULL);
	char *buffer = (char*) malloc(sizeof(char) * modelDataLen);
	memcpy(buffer, modelDataElem, sizeof(char) * modelDataLen);
	env->ReleaseByteArrayElements(modelData, modelDataElem, 0);
	/* Init feather net */
	int num_threads = 1;
	feather::Net net(num_threads);
	net.InitFromBuffer(buffer);
}
```

- At the Java side, we get the feathermodel from resource manager and fill that into a single byte array.
- Pass that byte array to the JNI function.
- Don't forget to declare the JNI interface.

![android-guide-jni-interface-java.png](/uploads/6C29AF8176E34C089BAF3FB3DC1CD6AF/android-guide-jni-interface-java.png)
The code snippet
```Java
InputStream is = getResources().openRawResource(R.raw.mobilenet);
try{
	byte[] modelData = new byte[is.available()];
	is.read(modelData);
	initFeatherNet(modelData);
} catch (IOException e){
	//Handle file exception here.
}
```
Now the net is properly initialized. You can perform inference computation with the Forward method through JNI.