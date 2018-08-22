```
java.lang.RuntimeException: error: target android.jar (/Users/***/Library/Android/sdk/platforms/android-18/android.jar) does not exist.
	at soot.Scene.getAndroidJarPath(Scene.java:354)
	at soot.Scene.defaultAndroidClassPath(Scene.java:587)
	at soot.Scene.defaultClassPath(Scene.java:525)
	at soot.Scene.getSootClassPath(Scene.java:283)
	at soot.SourceLocator.getClassSource(SourceLocator.java:168)
	at soot.Scene.tryLoadClass(Scene.java:812)
	at soot.Scene.loadBasicClasses(Scene.java:1496)
	at soot.Scene.loadNecessaryClasses(Scene.java:1579)
	at soot.Main.run(Main.java:250)
	at soot.Main.main(Main.java:147)
```
#解决方案 <br />
下载对应的jar包，可以通过Android SDK Manager 或者
https://github.com/sourcegraph/android-sdk-jars/tree/master/platforms