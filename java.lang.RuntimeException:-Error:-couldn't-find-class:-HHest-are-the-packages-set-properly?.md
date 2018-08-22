#命令行执行 MAC OSX
```
java -cp sootclasses-trunk-jar-with-dependencies.jar soot.Main  -cp . HHest
```
#报错 <br />
```
java.lang.RuntimeException: Error: couldn't find class: HHest are the packages set properly?
	at soot.JastAddInitialResolver.resolveFromJavaFile(JastAddInitialResolver.java:104)
	at soot.JavaClassSource.resolve(JavaClassSource.java:57)
	at soot.SootResolver.bringToHierarchyUnchecked(SootResolver.java:235)
	at soot.SootResolver.bringToHierarchy(SootResolver.java:208)
	at soot.SootResolver.bringToSignatures(SootResolver.java:266)
	at soot.SootResolver.processResolveWorklist(SootResolver.java:170)
	at soot.SootResolver.resolveClass(SootResolver.java:133)
	at soot.Scene.loadClass(Scene.java:853)
	at soot.Scene.loadClassAndSupport(Scene.java:839)
	at soot.Scene.loadNecessaryClass(Scene.java:1569)
	at soot.Scene.loadNecessaryClasses(Scene.java:1582)
	at soot.Main.run(Main.java:250)
	at soot.Main.main(Main.java:147)
```
#暂无解决方案<br />
官方文档表示soot有自己的相对路径，想要改变路径，建议再 -cp 后加 . 代表当前路径（上述命令已加，但并未生效）
猜想：因为soot eclipse 插件可以执行，因此猜想soot命令行后的文件路径&包名路径