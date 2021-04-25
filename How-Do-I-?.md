### How do I Create an instance of Dexecutor ?

You can create an instance of [Dexecutor](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/Dexecutor.html) simply by providing two instances.

1. [ExecutorService](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html) : All the tasks would be run using this concurrent service. This in turn should be passed to [ExecutionEngine](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultExecutionEngine.html)
2. [TaskProvider](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/task/TaskProvider.html) : When it comes to task execution, Dexecutor would consult _TaskProvider_ to provide a task to be executed.

Other non mandatory parameters are [Validator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/Validator.html) (Defaults to [CyclicValidator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/CyclicValidator.html)) and [Traversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/Traversar.html) (Defaults to [MergedLevelOrderTraversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/MergedLevelOrderTraversar.html))

Here is the code snippet
```java
   
   ExecutorService executorService = newExecutor();
   ExecutionEngine<Integer, Integer> executionEngine = new DefaultExecutionEngine<>(executorService);

   DexecutorConfig<Integer, Integer> config = new DexecutorConfig<>(executorService, new SleepyTaskProvider());
   DefaultDexecutor<Integer, Integer> executor = new DefaultDexecutor<Integer, Integer>(config);


	private ExecutorService newExecutor() {
		return Executors.newFixedThreadPool(ThreadPoolUtil.ioIntesivePoolSize());
	}

	private static class SleepyTaskProvider implements TaskProvider<Integer, Integer> {

		public Task<Integer, Integer> provideTask(final Integer id) {

			return new Task<Integer, Integer>() {

				public Integer execute() {
					try {
						Thread.sleep(500);
					} catch (InterruptedException e) {
						e.printStackTrace();
					}
					return id;
				}
			};			
		}		
	}
```

### How do I run tasks sequentially ?
Use [Dexecutor.addDependency](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#addDependency-T-T-) method

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
    //Building
    executor.addDependency(1, 2);
    executor.addDependency(2, 3);
    executor.addDependency(3, 4);
    executor.addDependency(4, 5);
    //Execution
    executor.execute(ExecutionConfig.TERMINATING);
```
The above code would generate the following graph

[![dexecutor-sequential-graph.png](https://i.postimg.cc/J0SCFvd8/dexecutor-sequential-graph.png)](https://i.postimg.cc/J0SCFvd8/dexecutor-sequential-graph.png)

Which means task#1 would start first, once it finishes task#2 would start, once it finishes task#3 would start and so on...

### How do I run tasks Parallelly?

Use [DefaultDexecutor.addIndependent](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#addIndependent-T-) method
```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
    //Building
    executor.addIndependent(1);
    executor.addIndependent(2);
    executor.addIndependent(3);
    executor.addIndependent(4);
    //Execution
    executor.execute(ExecutionConfig.TERMINATING);
```
The above code would generate the following graph

[![dexecutor-parallel-graph.png](https://i.postimg.cc/HnFjtSwc/dexecutor-parallel-graph.png)](https://i.postimg.cc/HnFjtSwc/dexecutor-parallel-graph.png)

Which means tasks #1,#2,#3 and #4 all would run in parallel independently

### How do I run tasks sequentially/Parallelly?

Use combination of [DefaultDexecutor.addIndependent](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#addIndependent-T-) 
and [DefaultDexecutor.addDependency](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#addDependency-T-T-) methods

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();

    executor.addDependency(1, 2);
    executor.addDependency(1, 2);
    executor.addDependency(1, 3);
    executor.addDependency(3, 4);
    executor.addDependency(3, 5);
    executor.addDependency(3, 6);
    
    executor.addDependency(2, 7);
    executor.addDependency(2, 9);
    executor.addDependency(2, 8);
    executor.addDependency(9, 10);
    executor.addDependency(12, 13);
    executor.addDependency(13, 4);
    executor.addDependency(13, 14);
    executor.addIndependent(11);

    executor.execute(new ExecutionConfig().immediateRetrying(2));
```

This would generate the following graph

[![dexecutor-graph.png](https://i.postimg.cc/hvNb71hM/dexecutor-graph.png)](https://i.postimg.cc/hvNb71hM/dexecutor-graph.png)

This means tasks # 1 , 12 and 11 would run in parallel, once one of them finishes its dependent tasks would kick off, for  example once task#1 finishes, its dependent tasks #2 and  #3 would kick off

### How do I continue on tasks errors?

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(ExecutionConfig.NON_TERMINATING);

```

### How do I stop on task errors?

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(ExecutionConfig.TERMINATING);

```

### How do I retry (immediately) task execution?

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(new ExecutionConfig().immediateRetrying(2));

```
In the above code retry would happen twice (As 2 is passed as parameter to immediateRetrying method)

### How do I retry (schedule) task execution?

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(new ExecutionConfig().scheduledRetrying(4, new Duration(1, TimeUnit.NANOSECONDS)));
```
In the above code retry would happen four times (As 4 is passed as parameter to scheduledRetryingmethod)



### How do I print the graph ?

```java
    DefaultDexecutor<Integer, Integer> executor = newTaskExecutor();
		executor.addDependency(1, 2);
		StringBuilder builder = new StringBuilder();
		executor.print(new LevelOrderTraversar<Integer, Integer>(), new StringTraversarAction<Integer, Integer>(builder));
		assertThat(builder.toString(), equalTo("Path #0\n1[] \n2[1] "));

```

### How do I provide custom Validator ?

Set [DexecutorConfig.setValidator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DexecutorConfig.html#setValidator-com.github.dexecutor.core.graph.Validator-) with your custom implementation and use this constructor [DefaultDexecutor(com.github.dexecutor.core.DexecutorConfig)](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#DefaultDexecutor-com.github.dexecutor.core.DexecutorConfig-) to create dexecutor

### How do I provide custom Traversar?

Set [DexecutorConfig.setTraversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DexecutorConfig.html#setTraversar(com.github.dexecutor.core.graph.Traversar)) with your custom implementation and use this constructor [DefaultDexecutor(com.github.dexecutor.core.DexecutorConfig<T, R>)](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDexecutor.html#DefaultDexecutor(com.github.dexecutor.core.ExecutionEngine,%20com.github.dexecutor.core.task.TaskProvider)) to create dexecutor

### While having retry logic, How do I make sure when to consider errors?

Consider [Task.shouldConsiderExecutionError](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/task/Task.html#shouldConsiderExecutionError--) method

### How do I execute tasks conditionally based on the result of parent task(s)?

Override [Task.shouldExecute](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/task/Task.html#shouldExecute-com.github.dexecutor.core.task.ExecutionResults-) method, as shown below

```java
@Test
public void testDependentTaskExecution() {

    DefaultDexecutor<String, String> = newTaskExecutor();

    executor.addDependency("A", "B");
    executor.addIndependent("C");

    executor.execute(new ExecutionConfig().immediateRetrying(2));

}

private static class SleepyTaskProvider implements TaskProvider<String, String> {

    public Task<String, String> provideTask(final String id) {

        return new Task<String, String>() {

            @Override
            public String execute() {
                try {
                    //Perform some task
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                String result = id + "processed";
                return result;
            }

            @Override
            public boolean shouldExecute(ExecutionResults<String, String> parentResults) {
                ExecutionResult<String, String> firstParentResult = parentResults.getFirst();
                //Do some logic with parent result
                if ("B".equals(id) && firstParentResult.isSkipped() && firstParentResult.getResult() == "No") {
                    return false;
                }
                return true;
            }
        };          
    }

}
```
### How do I Get Notified of task executions ?
Use `com.github.dexecutor.core.ExecutionListener`

Here is how you can do it

```
DexecutorConfig<Integer, Integer> config = new DexecutorConfig<>(executorService, new SleepyTaskProvider());
config.setExecutionListener(newTaskExecutionListener());
DefaultDexecutor<Integer, Integer> executor = new DefaultDexecutor<Integer, Integer>(config);

```

### How do I Get Dexecutor execution errors?

```
ExecutionResults<Integer, Integer> errors = executor.execute(ExecutionConfig.NON_TERMINATING);
			
```

### How do I distribute the execution of tasks using infinispan?

you have to change the execution engine to InfinispanExecutionEngine, to do that follow this steps

#### Step 1: Add dexecutor-infinispan dependency
```xml
  <dependency>
	<groupId>com.github.dexecutor</groupId>
	<artifactId>dexecutor-infinispan</artifactId>
	<version>LATEST_RELEASE</version>
  </dependency>
```
#### Step 2: Build the cache manager

#### Step 3: Create the distributed Executor service using the cache manager

#### Step 4: Use that Distributed Executor Service to construct Distributed execution engine.

Here is the [Sample code](https://github.com/dexecutor/dexecutor-infinispan/blob/master/src/test/java/com/github/dexecutor/infinispan/Node.java) from 
 [this project](https://github.com/dexecutor/dexecutor-infinispan)

### How do I Get Any other tasks result from within a task

Just call `this.getResult(id)` from within a task
Refer [this](https://github.com/dexecutor/dexecutor-core/blob/ac620ce494b7c7f1be6b36943a78b9e755d14f25/src/test/java/com/github/dexecutor/core/DexecutorRecoveringTest.java#L95)   as an example

### Spring support

Refer [this](https://github.com/dexecutor/dexecutor-spring-example) for spring support

### Timeout Support

Refer [this](https://github.com/dexecutor/dexecutor-core/blob/master/src/test/java/com/github/dexecutor/core/DexecutorTimeoutTest.java) example

Basically override the `getTimeout` method of `Task`

````
  @Override
  public Duration getTimeout() {
     return Duration.ofMillis(1);
  }

````

And honor the interrupt signal

Future.cancel(...) delivers an interrupt signal to the thread asking it to stop. You must ensure that your tasks respect the interrupt signals
e.g. checks for Thread.currentThread().isInterrupted() at regular intervals.

````
for (int i = 2; i <= 8000; i++) {
						// Future.cancel(...) delivers an interrupt signal to the thread asking it to stop. 
						// You must ensure that your tasks respect the interrupt signals
						// e.g. checks for Thread.currentThread().isInterrupted() at regular intervals.
						if (Thread.currentThread().isInterrupted()) {
							logger.warn("Task #{} Interrupted, returning.....", id);
							break ;
						}
						factValue = factValue.multiply(BigInteger.valueOf(i));
					}
````


