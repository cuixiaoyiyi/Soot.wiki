```
Soot started on Wed Aug 29 10:11:20 CST 2018
java.lang.RuntimeException: Error when looking for manifest in apk: java.util.zip.ZipException: zip END header not found
	at soot.Scene.getTargetSDKVersion(Scene.java:424)
	at soot.Scene.getAndroidAPIVersion(Scene.java:388)
	at soot.Scene.getAndroidJarPath(Scene.java:347)
	at soot.Scene.defaultAndroidClassPath(Scene.java:587)
	at soot.Scene.defaultClassPath(Scene.java:525)
	at soot.Scene.getSootClassPath(Scene.java:283)
	at soot.SourceLocator.getClassSource(SourceLocator.java:168)
	at soot.Scene.tryLoadClass(Scene.java:812)
	at soot.Scene.loadBasicClasses(Scene.java:1496)
	at soot.Scene.loadNecessaryClasses(Scene.java:1579)
	at soot.Main.run(Main.java:250)
	at soot.Main.main(Main.java:147)
	at cn.ac.ios.main.Main.main(Main.java:60)
```