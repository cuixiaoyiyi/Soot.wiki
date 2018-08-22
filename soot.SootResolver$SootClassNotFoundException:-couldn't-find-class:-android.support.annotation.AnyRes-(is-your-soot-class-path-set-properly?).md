#MACOS X 命令行执行 解析APK
```
java -cp sootclasses-trunk-jar-with-dependencies.jar soot.Main -android-jars /Users/***/Library/Android/sdk/platforms -process-dir app-debug.apk -output-dir  /Users/***/Desktop/isca/workspace/outputsoot/app-debug
```
#报错 <br />
```
APK file on process dir, but chosen src-prec does not support loading APKs
Found dex file 'classes.dex' with 2185 classes in '/Users/***/Desktop/isca/workspace/app-debug.apk'
WARNING: Multiple dex files detected, only processing 'classes.dex'. Use '-process-multiple-dex' option to process them all.
soot.SootResolver$SootClassNotFoundException: couldn't find class: android.support.annotation.AnyRes (is your soot-class-path set properly?)
	at soot.SootResolver.bringToHierarchyUnchecked(SootResolver.java:228)
	at soot.SootResolver.bringToHierarchy(SootResolver.java:208)
	at soot.SootResolver.bringToSignatures(SootResolver.java:266)
	at soot.SootResolver.processResolveWorklist(SootResolver.java:170)
	at soot.SootResolver.resolveClass(SootResolver.java:133)
	at soot.Scene.loadClass(Scene.java:853)
	at soot.Scene.loadClassAndSupport(Scene.java:839)
	at soot.Scene.loadNecessaryClasses(Scene.java:1594)
	at soot.Main.run(Main.java:250)
	at soot.Main.main(Main.java:147)<br />
```
#解决方案 <br />
添加 -src-prec  apk （该参数用于指定类型， Sets source precedence to format files）
修改为：
```
java -cp sootclasses-trunk-jar-with-dependencies.jar soot.Main -android-jars /Users/***/Library/Android/sdk/platforms -process-dir app-debug.apk -output-dir  /Users/***/Desktop/isca/workspace/outputsoot/app-debug -src-prec  apk 
```