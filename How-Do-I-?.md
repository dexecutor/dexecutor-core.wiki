### How do I Create an instance of Dexecutor ?

You can create an instance of [Dexecutor](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDependentTasksExecutor.html) simply by providing two instances.

1. [ExecutorService](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html) : All the tasks would be urn using this concurrent service.
2. [TaskProvider](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/TaskProvider.html) : When it comes to task execution, Dexecutor would consult _TaskProvider_ to provide a task to be executed.

Other non mandatory parameters are [Validator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/Validator.html) (Defaults to [CyclicValidator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/CyclicValidator.html)) and [Traversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/Traversar.html) (Defaults to [LevelOrderTraversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/graph/LevelOrderTraversar.html))

Here is the code snippet
```java
   private DefaultDependentTasksExecutor<Integer, Integer> newTaskExecutor() {
		return new DefaultDependentTasksExecutor<Integer, Integer>(newExecutor(), new SleepyTaskProvider());
	}

	private ExecutorService newExecutor() {
		return Executors.newFixedThreadPool(ThreadPoolUtil.ioIntesivePoolSize());
	}

	private static class SleepyTaskProvider implements TaskProvider<Integer, Integer> {

		public Task<Integer, Integer> provid(final Integer id) {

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
Use [DependentTasksExecutor.addDependency](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutor.html#addDependency(T,%20T)) method

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();

    executor.addDependency(1, 2);
    executor.addDependency(2, 3);
    executor.addDependency(3, 4);
    executor.addDependency(4, 5);

    executor.execute(ExecutionBehavior.TERMINATING);
```
The above code would generate the following graph

[![dexecutor-sequential-graph.png](https://s6.postimg.org/mq8zexngx/dexecutor_sequential_graph.png)](https://postimg.org/image/nfrrrao0d/)

Which means task#1 would start first, once it finishes task#2 would start, once it finishes task#3 would start and so on...

### How do I run tasks Parallelly?

Use [DependentTasksExecutor.addIndependent](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutor.html#addIndependent(T)) method
```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();

    executor.addIndependent(1);
    executor.addIndependent(2);
    executor.addIndependent(3);
    executor.addIndependent(4);

    executor.execute(ExecutionBehavior.TERMINATING);
```
The above code would generate the following graph

[![dexecutor-parallel-graph.png](https://s6.postimg.org/uk9l0bv9t/dexecutor_parallel_graph.png)](https://postimg.org/image/761loedcd/)

Which means tasks #1,#2,#3 and #4 all would run in parallel independently

### How do I run tasks sequentially/Parallelly?

Use combination of [DependentTasksExecutor.addIndependent](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutor.html#addIndependent(T)) 
and [DependentTasksExecutor.addDependency](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutor.html#addDependency(T,%20T)) methods

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();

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

    executor.execute(ExecutionBehavior.RETRY_ONCE_TERMINATING);
```

This would generate the following graph

[![dexecutor-graph.png](https://s6.postimg.org/7wubu6fpt/dexecutor_graph.png)](https://postimg.org/image/9onap2z2l/)

This means tasks # 1 , 12 and 11 would run in parallel, once one of them finishes its dependent tasks would kick off, for  example once task#1 finishes, its dependent tasks #2 and  #3 would kick off

### How do I continue on tasks errors?

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(ExecutionBehavior.NON_TERMINATING);

```

### How do I stop on task errors?

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(ExecutionBehavior.TERMINATING);

```

### How do I retry task execution?

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    executor.execute(ExecutionBehavior.RETRY_ONCE_TERMINATING);

```


### How do I print the graph ?

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();
                   :
                   :
    StringWriter writer = new StringWriter();
    executor.print(writer);
    System.out.println(writer);  

```

### How do I provide custom Validator ?

Set [DependentTasksExecutorConfig.setValidator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutorConfig.html#setValidator(com.github.dexecutor.core.graph.Validator)) with your custom implementation and use this constructor [DefaultDependentTasksExecutor(com.github.dexecutor.core.DependentTasksExecutorConfig)](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDependentTasksExecutor.html#DefaultDependentTasksExecutor(com.github.dexecutor.core.DependentTasksExecutorConfig)) to create dexecutor

### How do I provide custom Traversar?

Set [DependentTasksExecutorConfig.setTraversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DependentTasksExecutorConfig.html#setTraversar(com.github.dexecutor.core.graph.Traversar)) with your custom implementation and use this constructor [DefaultDependentTasksExecutor(com.github.dexecutor.core.DependentTasksExecutorConfig)](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/DefaultDependentTasksExecutor.html#DefaultDependentTasksExecutor(com.github.dexecutor.core.DependentTasksExecutorConfig)) to create dexecutor

### While having retry logic, How do I make sure when to consider errors?

Consider [TaskProvider.Task.shouldConsiderExecutionError](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/TaskProvider.Task.html#shouldConsiderExecutionError()) method

### How do I execute tasks conditionally based on the result of parent task(s)?

Override [TaskProvider.Task.shouldExecute](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/core/TaskProvider.Task.html#shouldExecute(com.github.dexecutor.core.ExecutionResults)) method, as shown below

```java
@Test
public void testDependentTaskExecution() {

    DefaultDependentTasksExecutor<String, String> executor = newTaskExecutor();

    executor.addDependency("A", "B");
    executor.addIndependent("C");

    executor.execute(ExecutionBehavior.RETRY_ONCE_TERMINATING);

}

private DefaultDependentTasksExecutor<String, String> newTaskExecutor() {
    return new DefaultDependentTasksExecutor<String, String>(newExecutor(), new SleepyTaskProvider());
}

private ExecutorService newExecutor() {
    return Executors.newFixedThreadPool(ThreadPoolUtil.ioIntesivePoolSize());
}

private static class SleepyTaskProvider implements TaskProvider<String, String> {

    public Task<String, String> provid(final String id) {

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

### How do I distribute the execution of tasks using infinispan?

you have to change the execution engine to InfinispanExecutionEngine, to do that follow this steps

#### Step 1: Add dexecutor-infinispan dependency
```xml
  <dependency>
	<groupId>com.github.dexecutor</groupId>
	<artifactId>dexecutor-infinispan</artifactId>
	<version>0.0.1</version>
  </dependency>
```
#### Step 2: Build the cache manager

#### Step 3: Create the distributed Executor service using the cache manager

#### Step 4: Use that Distributed Executor Service to construct Distributed execution engine.

```java
   @Test
	public void testDistrutedExecutorService() {

		DefaultCacheManager cacheManager = buildCacheManager();
		
		// Create a distributed executor service using the distributed cache to determine the nodes on which to run
		DefaultExecutorService distributedExecutorService = new DefaultExecutorService(cacheManager.getCache());

		try {
			DefaultDependentTasksExecutor<Integer, Integer> dexecutor = newTaskExecutor(distributedExecutorService);

			buildGraph(dexecutor);
			printGraph(dexecutor);
			dexecutor.execute(ExecutionBehavior.RETRY_ONCE_TERMINATING);
			System.out.println("*** Done ***");
		} finally {
			try {
				// Shuts down the cache manager and all associated resources
				cacheManager.stop();
				distributedExecutorService.shutdownNow();
				distributedExecutorService.awaitTermination(1, TimeUnit.SECONDS);
			} catch (InterruptedException e) {

			}
		}
	}

	private void buildGraph(DefaultDependentTasksExecutor<Integer, Integer> dexecutor) {
		dexecutor.addDependency(1, 2);
		dexecutor.addDependency(1, 2);
		dexecutor.addDependency(1, 3);
		dexecutor.addDependency(3, 4);
		dexecutor.addDependency(3, 5);
		dexecutor.addDependency(3, 6);
		// executor.addDependency(10, 2); // cycle
		dexecutor.addDependency(2, 7);
		dexecutor.addDependency(2, 9);
		dexecutor.addDependency(2, 8);
		dexecutor.addDependency(9, 10);
		dexecutor.addDependency(12, 13);
		dexecutor.addDependency(13, 4);
		dexecutor.addDependency(13, 14);
		dexecutor.addIndependent(11);
	}

	private void printGraph(DefaultDependentTasksExecutor<Integer, Integer> dexecutor) {
		StringWriter writer = new StringWriter();
		dexecutor.print(writer);
		System.out.println(writer);
	}

	private DefaultCacheManager buildCacheManager() {
		// Setup up a clustered cache manager
		GlobalConfigurationBuilder global = GlobalConfigurationBuilder.defaultClusteredBuilder();
		// Make the default cache a distributed one
		ConfigurationBuilder builder = new ConfigurationBuilder();
		builder.clustering().cacheMode(CacheMode.DIST_SYNC);
		// Initialize the cache manager
		DefaultCacheManager cacheManager = new DefaultCacheManager(global.build(), builder.build());
		// Obtain the default cache
		return cacheManager;
	}

	private DefaultDependentTasksExecutor<Integer, Integer> newTaskExecutor(DistributedExecutorService executorService) {
		DependentTasksExecutorConfig<Integer, Integer> config  = new DependentTasksExecutorConfig<Integer, Integer>(new InfinispanExecutionEngine<Integer, Integer>(executorService), new SleepyTaskProvider());
		return new DefaultDependentTasksExecutor<Integer, Integer>(config);
	}

	private static class SleepyTaskProvider implements TaskProvider<Integer, Integer> {

		public Task<Integer, Integer> provid(final Integer id) {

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
For more details refer (this project)[https://github.com/dexecutor/dexecutor-infinispan](this project)
