```
public class YourTransformer extends BodyTransformer {

	private static Set<SootClass> mSootClasses = new HashSet<SootClass>();

	@Override
	protected void internalTransform(Body body, String phaseName,
			Map<String, String> options) {
		SootClass sootClass = body.getMethod().getDeclaringClass();
		if (Condition) {
			synchronized (mSootClasses) {
				mSootClasses.add(sootClass);
			}
		}
	}
}
```
该方法被异步执行，神奇的是这种方式执行完之后mSootClasses->SootClass->SootMethod->Body 依然会报下面的错误，原因待查
```
java.lang.RuntimeException: No method source set for method <com.shunshunliuxue.FreeApplyActivity: void onResume()>
	at soot.SootMethod.getBodyFromMethodSource(SootMethod.java:123)
	at soot.SootMethod.retrieveActiveBody(SootMethod.java:385)
```