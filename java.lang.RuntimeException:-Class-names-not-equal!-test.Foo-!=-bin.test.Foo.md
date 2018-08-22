#MACOS X 命令行执行
```
java -cp sootclasses-trunk-jar-with-dependencies.jar soot.Main -process-dir Test 
```
#报错 <br />
```
Soot started on Thu Aug 16 11:09:28 CST 2018
java.lang.RuntimeException: Class names not equal! test.Foo != bin.test.Foo
	at soot.asm.SootClassBuilder.visit(SootClassBuilder.java:101)
	at org.objectweb.asm.ClassReader.accept(ClassReader.java:622)
	at org.objectweb.asm.ClassReader.accept(ClassReader.java:506)
	at soot.asm.AsmClassSource.resolve(AsmClassSource.java:62)
	at soot.SootResolver.bringToHierarchyUnchecked(SootResolver.java:235)
	at soot.SootResolver.bringToHierarchy(SootResolver.java:208)
	at soot.SootResolver.bringToSignatures(SootResolver.java:266)
	at soot.SootResolver.processResolveWorklist(SootResolver.java:170)
	at soot.SootResolver.resolveClass(SootResolver.java:133)
	at soot.Scene.loadClass(Scene.java:853)
	at soot.Scene.loadClassAndSupport(Scene.java:839)
	at soot.Scene.loadNecessaryClasses(Scene.java:1594)
	at soot.Main.run(Main.java:250)
	at soot.Main.main(Main.java:147)
```
#暂无解决方案 <br />