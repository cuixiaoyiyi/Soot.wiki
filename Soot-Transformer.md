Transformer.java源代码什么都没有
```
/**
 * An abstract class which acts on some Soot object. Transformers are generally expected to supply some sort of transform()
 * method.
 */
public abstract class Transformer {
}
```
直接子类：BodyTransformer, SceneTransformer
```
/**
 * An abstract class which acts on a Body. This class provides a harness and acts as an interface for classes that wish to
 * transform a Body. Subclasses provide the actual Body transformation implementation.
 */

public abstract class BodyTransformer extends Transformer {

  private Map<String, String> enabledOnlyMap = Collections.singletonMap("enabled", "true");

  /**
   * Called by clients of the transformation. Acts as a generic interface for BodyTransformers. Calls internalTransform with
   * the optionsString properly set up. That is, the options in optionsString override those in the Scene.
   *
   * @param b
   *          the body on which to apply the transformation
   * @param phaseName
   *          phaseName for the transform. Used to retrieve options from the Scene.
   */
  public final void transform(Body b, String phaseName, Map<String, String> options) {
    if (!PhaseOptions.getBoolean(options, "enabled")) {
      return;
    }

    internalTransform(b, phaseName, options);
  }

  public final void transform(Body b, String phaseName) {
    internalTransform(b, phaseName, enabledOnlyMap);
  }

  public final void transform(Body b) {
    transform(b, "");
  }

  /**
   * This method is called to perform the transformation itself. It is declared abstract; subclasses must implement this
   * method by making it the entry point to their actual Body transformation.
   *
   * @param b
   *          the body on which to apply the transformation
   * @param phaseName
   *          the phasename for this transform; not typically used by implementations.
   * @param options
   *          the actual computed options; a combination of default options and Scene specified options.
   */
  protected abstract void internalTransform(Body b, String phaseName, Map<String, String> options);

}
```
```
/** An abstract class which acts on the whole Scene. */
public abstract class SceneTransformer extends Transformer {
  /** Performs the transformation on the Scene, under the given phaseName. */
  public final void transform(String phaseName, Map<String, String> options) {
    if (!PhaseOptions.getBoolean(options, "enabled")) {
      return;
    }

    internalTransform(phaseName, options);
  }

  public final void transform(String phaseName) {
    HashMap<String, String> dummyOptions = new HashMap<String, String>();
    dummyOptions.put("enabled", "true");
    transform(phaseName, dummyOptions);
  }

  public final void transform() {
    transform("");
  }

  /** Performs the transformation on the Scene, under the given phaseName and with the given Options. */
  protected abstract void internalTransform(String phaseName, Map<String, String> options);

}
```
BodyTransformer的直接子类（灰常多）
```
AbstractStaticnessCorrector, AddJSRs, AddSwitches, Aggregator, ArithmeticTransformer, ArrayBoundsChecker, AvailExprTagger, BAFCounter, BafLineNumberer, BAFPrintout, BusyCodeMotion, CallGraphTagger, CastAndReturnInliner, CastCheckEliminatorDumper, CFGViewer, ClinitElimTransformer, CollectJimpleLocals, CommonSubexpressionEliminator, ConditionalBranchFolder, CondTransformer, ConstantCastEliminator, ConstantPropagatorAndFolder, ConstructorConfuser, ConstructorFolder, CopyPropagator, Counter, CriticalEdgeRemover, DeadAssignmentEliminator, DexArrayInitReducer, DexJumpChainShortener, DexNullArrayRefTransformer, DexNullInstanceofTransformer, DexNullThrowTransformer, DexReturnPacker, DexReturnValuePropagator, DexTransformer, DexTrapStackFixer, DominatorsTagger, DuplicateCatchAllTrapRemover, EmptySwitchEliminator, ExceptionChecker, FastDexTrapTightener, FieldRWTagger, FieldTagger, FindDuplicateSequences, FixUndefinedLocals, GotoInstrumenter, IdentityCastEliminator, IdentityOperationEliminator, IfNullToTryCatch, IndirectIfJumpsToCaughtGotos, Jimple2BafLocalBuilder, JimpleConstructorFolder, LazyCodeMotion, LiveVarsTagger, LoadStoreOptimizer, LocalNameStandardizer, LocalPacker, LocalSplitter, LocalsToBitField, LockAllocationBodyTransformer, LoopConditionUnroller, LoopFinder, LoopInvariantFinder, MoveLoadsAboveIfs, NopEliminator, NullCheckEliminator, NullPointerChecker, NullPointerColorer, ParameterAliasTagger, ParityTagger, PartialConstructorFolder, PeepholeOptimizer, ProfilingGenerator, ReachingDefsTagger, RemoveRedundantPushStores, SConstantPropagatorAndFolder, SideEffectTagger, StoreChainOptimizer, SynchronizedMethodTransformer, TagAggregator, ThisInliner, TrapSplitter, TrapTransformer, TryCatchCombiner, TypeAssigner, UnconditionalBranchFolder, UnreachableCodeEliminator, UnreachableMethodTransformer, UnusedLocalEliminator, UpdateConstantsToFields, WrapSwitchesInTrys
```
SceneTransformer的直接子类（灰常多）
```
BadFields, BuildIntermediateAppClasses, CallGraphGrapher, CHATransformer, ClassRenamer, CollectConstants, ConstantInitializerToTagTransformer, ConstantInvokeMethodBaseTransformer, ConstantValueToInitializerTransformer, DumpNumAppReachableMethods, FieldRenamer, InnerClassTagAggregator, IPaddleTransformer, LibraryMethodWrappersBuilder, LineNumberAdder, LockAllocator, MethodRenamer, MhpTransformer, PaddleHook, PurityAnalysis, RectangularArrayFinder, ReflectiveCallsInliner, RenameDuplicatedClasses, ShimpleTransformer, SparkTransformer, StaticInliner, StaticMethodBinder, TightestQualifiersTagger, UnreachableFieldsTagger, UnreachableMethodsTagger
```
