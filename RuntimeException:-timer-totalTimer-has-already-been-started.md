```
java.lang.RuntimeException: timer totalTimer has already been started!
	at soot.Timer.start(Timer.java:95)
	at soot.Main.run(Main.java:242)
	at soot.Main.main(Main.java:147)
```
类似的问题(还未解决)<br />
https://mailman.cs.mcgill.ca/pipermail/soot-list/2018-March/008909.html
原因是在一个进程里多次执行 Soot.Main.main()方法导致该错误


# 替代方案
使用命令行模拟执行 如 Python script
```
import os

rootdir = 'yourApkDictionaty'

for (root, dirs, files) in os.walk(rootdir):
	for filename in files:
		if ".apk" in filename:
			#print(filename)
			os.system("java -cp .:./../libs/sootclasses-trunk-jar-with-dependencies.jar pkg.Main " + filename)
```