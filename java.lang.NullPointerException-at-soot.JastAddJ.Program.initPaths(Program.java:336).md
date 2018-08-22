#命令行执行
```
    java -cp sootclasses-trunk-jar-with-dependencies.jar soot.Main -f J -cp . HHest
```
#报错
```
java.lang.NullPointerException
	at soot.JastAddJ.Program.initPaths(Program.java:336)
	at soot.SootResolver.initializeProgram(SootResolver.java:90)
	at soot.SootResolver.getProgram(SootResolver.java:363)
	at soot.JastAddInitialResolver.formAst(JastAddInitialResolver.java:53)
	at soot.JavaClassSource.resolve(JavaClassSource.java:54)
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
#原因 jdk版本高于1.7

#解决方案 切换jdk版本为1.7