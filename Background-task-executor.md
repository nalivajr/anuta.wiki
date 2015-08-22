### Overview
This page describes the part of Anuta, which executes actions in background and notifies UI thread about result. 

### Executors
To execute simple actions in background thread Anuta provides `FixedPoolSizeActionExecutor` and `SingleThreadActionExecutor`. This workers can execute `Runnable` and `Callable` tasks. They are simple wrappers on `Executors` from `java.util.concurrency` package. They distinctive feature, is that they provides result into instance of `ActionCallback` interface.

### ActionCallback
`ActionCallbeck` is a simple interface, which describes two methods, which may be invoked after action was completed. Method `onFinishedSuccessfully(T result)` is called, if taks was finished without errors and result is passed in params. The second method `onErrorOccurred(Throwable error)` is called when something happened during task execution. Both method is invoked in backround thread, if callback was passed to `FixedPoolSizeActionExecutor` or `SingleThreadActionExecutor`.

### UiCallback
One more intresting calback interface is `UiCallback`. This interface is similiar to `ActionCallback`. It declares `onSuccess(T result)`, `onFailed(Throwable t)`, which are similiar `onFinishedSuccessfully(T result)` and `onErrorOccurred(Throwable error)` in `ActionCallback` interface, and one more method, called `onUiThreadRequested(T result, Throwable e)`, which should be invoked in UI thread. Each of `onSuccess(T result)` and `onFailed(Throwable t)` methods returns `boolean` value, which signals (if values is true) that `onUiRequested` method should be invoked.

### AbsctractUiCallback
Anuta provides an abstract class `AbstractUiCallback` implements both `ActionCallback` and `UiCallback`. Using this class with with `FixedPoolSizeActionExecutor` or `SingleThreadActionExecutor`, you may use `onSuccess` or `onFailed` methods to execute some operations on result after task execution was completed, and then pass result to UI. For example, you loads list of entities via Internet. This is backround operation. Then you would like to group it by one criteria and show on Activity A, but for Activity B you would like to group entities by another criteria. Using `AbsctractUiCallback` you may have one method for entity loading and add grouping logic to `onSuccess` method and then pass result to `onUiRequested` method

