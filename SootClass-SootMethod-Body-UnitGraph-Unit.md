#Soot框架为静态扫描工具 <br />
相当于用IDE静态查看代码<br />
#注意事项
```
   Chain<SootClass> sootClasses = sootClassesScene.v().getClasses();
    /***
        这种方式获取的sootClasses是不完整的，其sootClasses、sootMethod获取没有问题，
        但是Body不会取到，都是null，调用Body会报错“No method source set for method”
        这种方式适合只有SootClass和SootMethod的分析，涉及到每行代码则无能为力
    **/       
```
官方的获得Body的方式是自定义Transformer
```
public class YourTransformer extends BodyTransformer {
	@Override
	protected void internalTransform(Body body, String phaseName, Map<String, String> options) {

           //do sth with the body
           //值得注意的是，soot解析使用的是多线程，internalTransform会在不同线程中执行，因此注意多线程问题

        }

```
使用YourTransformer
```
Pack pack = PackManager.v().getPack("jtp");
YourTransformer transformer = new YourTransformer();
String phaseName = "jtp.yourAndroidApk");
Transform transform = new Transform(phaseName, transformer);
pack.add(transform);
soot.Main.main(soot_args);
```
###框架疑惑
```
一直有个不明白的问题，理论上来讲，如果拿到SootClass集合，对SootClass集合做遍历会很方便
SootClasses->SootClass->SootMethod->Body->UnitGraph->Unit->Expression
但是目前的框架并不支持这种自上而下的遍历，而是需要从internalTransform方法中利用Body自己构建整个SootClass集合
有人提了相同的问题，但是官方团队不置可否（认为这是一个内部问题）
https://mailman.cs.mcgill.ca/pipermail/soot-list/2015-July/008165.html
```
所有的.java 被解析为 SootClass
## SootClass中有
```
getFields() //class成员变量集合
getInterfaces() //class实现的接口集合
getMethods() //class的方法集合
getName() //类名
getSuperclass()//父类
```
## SootMethod中有
```
getActiveBody()   retrieveActiveBody()//获取Body 推荐retrieveActiveBody
getDeclaringClass() //获取SootClass
getName() //获取方法名
getParameterCount() //获取方法参数的数量
getParameterTypes() //获取方法参数的类型
getReturnType()//获取返回类型
```
## Body为代码块
```
getLocals() //局部变量
getMethod() //SootMethod对象
``` 
## UnitGraph比较复杂
抽象类，implements DirectedGraph<Unit> ，所以可认为是Unit的集合，直接子类有
```
BriefUnitGraph
EnhancedUnitGraph
ExceptionalUnitGraph
    CompleteUnitGraph
TrapUnitGraph
    ClassicCompleteUnitGraph
    SimpleExceptionalGraph
```
其生成为
```
   UnitGraph unitGraph = new BriefUnitGraph(body);
```
## Unit 每行代码
```
All Superinterfaces:
Context, Host, Serializable, Switchable
All Known Subinterfaces:
AddInst, AndInst, ArrayLengthInst, ArrayReadInst, ArrayWriteInst, AssignStmt, BreakpointStmt, CmpgInst, CmpInst, CmplInst, DefinitionStmt, DivInst, Dup1_x1Inst, Dup1_x2Inst, Dup1Inst, Dup2_x1Inst, Dup2_x2Inst, Dup2Inst, DupInst, DynamicInvokeInst, EnterMonitorInst, EnterMonitorStmt, ExitMonitorInst, ExitMonitorStmt, FieldArgInst, FieldGetInst, FieldPutInst, GotoInst, GotoStmt, IdentityInst, IdentityStmt, IdentityUnit, IfCmpEqInst, IfCmpGeInst, IfCmpGtInst, IfCmpLeInst, IfCmpLtInst, IfCmpNeInst, IfEqInst, IfGeInst, IfGtInst, IfLeInst, IfLtInst, IfNeInst, IfNonNullInst, IfNullInst, IfStmt, IncInst, Inst, InstanceCastInst, InstanceOfInst, InterfaceInvokeInst, InvokeStmt, JSRInst, LoadInst, LookupSwitchInst, LookupSwitchStmt, MethodArgInst, MonitorStmt, MulInst, NegInst, NewArrayInst, NewInst, NewMultiArrayInst, NoArgInst, NopInst, NopStmt, OpTypeArgInst, OrInst, PopInst, PrimitiveCastInst, PushInst, RemInst, RetInst, RetStmt, ReturnInst, ReturnStmt, ReturnVoidInst, ReturnVoidStmt, ShlInst, ShrInst, SpecialInvokeInst, StaticGetInst, StaticInvokeInst, StaticPutInst, Stmt, StoreInst, SubInst, SwapInst, SwitchStmt, TableSwitchInst, TableSwitchStmt, TargetArgInst, ThrowInst, ThrowStmt, UshrInst, VirtualInvokeInst, XorInst
All Known Implementing Classes:
AbstractBranchInst, AbstractDefinitionStmt, AbstractInst, AbstractOpStmt, AbstractOpTypeBranchInst, AbstractOpTypeInst, AbstractRefTypeInst, AbstractStmt, AbstractSwitchStmt, AbstractUnit, ASTControlFlowNode, ASTDoWhileNode, ASTForLoopNode, ASTIfElseNode, ASTIfNode, ASTLabeledBlockNode, ASTLabeledNode, ASTMethodNode, ASTNode, ASTStatementSequenceNode, ASTSwitchNode, ASTSynchronizedBlockNode, ASTTryNode, ASTUnconditionalLoopNode, ASTWhileNode, BAddInst, BAndInst, BArrayLengthInst, BArrayReadInst, BArrayWriteInst, BCmpgInst, BCmpInst, BCmplInst, BDivInst, BDup1_x1Inst, BDup1_x2Inst, BDup1Inst, BDup2_x1Inst, BDup2_x2Inst, BDup2Inst, BDupInst, BDynamicInvokeInst, BEnterMonitorInst, BExitMonitorInst, BFieldGetInst, BFieldPutInst, BGotoInst, BIdentityInst, BIfCmpEqInst, BIfCmpGeInst, BIfCmpGtInst, BIfCmpLeInst, BIfCmpLtInst, BIfCmpNeInst, BIfEqInst, BIfGeInst, BIfGtInst, BIfLeInst, BIfLtInst, BIfNeInst, BIfNonNullInst, BIfNullInst, BIncInst, BInstanceCastInst, BInstanceOfInst, BInterfaceInvokeInst, BJSRInst, BLoadInst, BLookupSwitchInst, BMulInst, BNegInst, BNewArrayInst, BNewInst, BNewMultiArrayInst, BNopInst, BOrInst, BPopInst, BPrimitiveCastInst, BPushInst, BRemInst, BReturnInst, BReturnVoidInst, BShlInst, BShrInst, BSpecialInvokeInst, BStaticGetInst, BStaticInvokeInst, BStaticPutInst, BStoreInst, BSubInst, BSwapInst, BTableSwitchInst, BThrowInst, BUshrInst, BVirtualInvokeInst, BXorInst, DAbruptStmt, DAssignStmt, DDecrementStmt, DIdentityStmt, DIncrementStmt, DShortcutAssignStmt, DVariableDeclarationStmt, GAssignStmt, GEnterMonitorStmt, GExitMonitorStmt, GIdentityStmt, GIfStmt, GInvokeStmt, GLookupSwitchStmt, GReturnStmt, GTableSwitchStmt, GThrowStmt, JAssignStmt, JBreakpointStmt, JEnterMonitorStmt, JExitMonitorStmt, JGotoStmt, JIdentityStmt, JIfStmt, JInvokeStmt, JLookupSwitchStmt, JNopStmt, JRetStmt, JReturnStmt, JReturnVoidStmt, JTableSwitchStmt, JThrowStmt, PlaceholderInst, PlaceholderStmt
```