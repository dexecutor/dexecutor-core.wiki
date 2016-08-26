### How do I Create an instance of Dexecutor ?

You can create an instance of [Dexecutor](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/DefaultDependentTasksExecutor.html) simply by providing two instances.

1. [ExecutorService](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html) : All the tasks would be urn using this concurrent service.
2. [TaskProvider](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/TaskProvider.html) : When it comes to task execution, Dexecutor would consult _TaskProvider_ to provide a task to be executed.

Other non mandatory parameters are [Validator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/graph/Validator.html) (Defaults to [CyclicValidator](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/graph/CyclicValidator.html)) and [Traversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/graph/Traversar.html) (Defaults to [LevelOrderTraversar](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/graph/LevelOrderTraversar.html))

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
Use [DependentTasksExecutor.addDependency](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/DependentTasksExecutor.html#addDependency(T,%20T)) method

```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();

    executor.addDependency(1, 2);
    executor.addDependency(2, 3);
    executor.addDependency(3, 4);
    executor.addDependency(4, 5);

    executor.execute(ExecutionBehavior.TERMINATING);
```
The above code would generate the following graph
```
   => 1--2--3--4--5
```
Which means task#1 would start first, once it finishes task#2 would start, once it finishes task#3 would start and so on...

### How do I run tasks Parallelly?

Use [DependentTasksExecutor.addIndependent](https://dexecutor.github.io/current/apidocs/com/github/dexecutor/executor/DependentTasksExecutor.html#addIndependent(T)) method
```java
    DefaultDependentTasksExecutor<Integer, Integer> executor = newTaskExecutor();

    executor.addIndependent(1);
    executor.addIndependent(2);
    executor.addIndependent(3);
    executor.addIndependent(4);

    executor.execute(ExecutionBehavior.TERMINATING);
```
The above code would generate the following graph
```
   => 1
   => 2
   => 3
   => 4
```
Which means tasks #1,#2,#3 and #4 all would run in parallel independently

### How do I run tasks sequentially/Parallelly?



### How do I continue on tasks errors?



### How do I stop on task errors?



### How do I retry task execution?



### While having retry logic, How do I make sure when to consider errors?



### How do I execute tasks conditionally based on the result of parent task(s)?


### How do I print the graph ?


### How do I provide custom Validator ?


### How do I provide custom Traversar?


