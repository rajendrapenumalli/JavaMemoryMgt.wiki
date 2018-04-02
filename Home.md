# Welcome to the JavaMemoryMgt wiki!
JVM<br>
Stack<br>
StackFarme<br>
StackTrace<br>
How to Change Stack Size<br>
Heap<br>
Heapdump<br>
How to Change Heap Size<br>

Garbage Collection<br>
Program Life Cycle<br>
   When Stack Will be Created</br>
   When Heap Will be Created</br>
   When Stack Will be cleared</br>
   When Heap Will be cleared</br>
Components of JVM Memory</br>




JVM Arguments to Set Memory Values:<br>
       -Xss : Stack<br>
       -Xmx : Man Heap Memory <br>
       -Xms : Min Heap Memory<br>
       -Xmn : Min Young gen Heap memory<br>
Note: for Efficient GC -Xmn Must be less than -Xmx<br>

Thread Processors<br>
Heap Memory Mgt in Single threaded Scenario</br>
Stack Memory Mgt in Single threaded Scenario</br>
Heap Memory Mgt in Multithreaded Scenario</br>
Stack Memory Mgt in Multithreaded Scenario</br>

Thread</br>
Thread Processors</br>
Thread Synchronisation</br>
Sharing Memory B/w Threads<br>

### GC 2 Threads<br>
    1. One Light Weight Thread for Cleanup of Young Generation<br> 
 
### Simulations
    2. One for Full GC to sweep entire heap<br> 
 
### Simulations:  
1. Simulate Stack Over Flow Exception and Collect Stack Trace<br>
2. Simulate java.lang.OutOfMemoryError <br>
3. Simulate OutOfMemoryError and Collect HeapDump <br>

### Relation between Processor Bitness and Max Stack and Heap Memory<br>
   32 bit Processor<br>
   64 bit Processor<br>

Objects Life Cycle in Heap<br>
    new operator creates object in heap memory in specific scope<br>

### Tools to Collect Heapdump<br>
      JMAP</br>
      JHAT</br>

### Querying Heap Memory in a Programmatic way Using</br>:
      runtime.maxmemory()<br>
      runtime.totalmemory()<br>
      runtime.freememory()<br>

### Quick Fix For Memory Leaks and Plan of Action
      Restart Server</br>
      Increase Heap</br>
      Capture Heap And Analyse Root Cause and Fix it</br>

### Best Practices for Production Projects:
      Set Xms==Xmx

### Memeory Impact on Server Performance
    1. Heap will be filled fast, due to thread contention
    2. GC frequency Increases
    3. Increase in GC causes JVM Pauses 
    4. This Leads to Slow System Response.

### Surprises
     Rarely total memory consumption of VM may exceed value of -Xmx

### Tools to Monitor Java Process Memory:<br>
     Linux:   top Command<br>
     Windows: Task Manager<br>

### Concept of Thread Contention:
> Thread contention is a condition where one thread is waiting for a lock/object that is currently being held by another thread. Therefore, this waiting thread cannot use that object until the other thread has unlocked that particular object.

### REST Context: Short lived Stateless Objects vs Long lived Stateful Objects  -Memory Usage<br>
   Stateless (JSON/XML) objects shortlived in memory<br>
   Stateful (JSON/XML) objects long lived in memory<br>

### JVM Tuning Setting Xms and Xmx

-Xms<size> - Set initial Java heap size<br>
-Xmx<size> - Set maximum Java heap size<br>

 java -Xms512m -Xmx1024m JavaApp<br>

### Java Stack Size
Size of a Java thread. If a project has a lot of threads processing, try reduce this stack size to avoid running out of memory.<br>
     
### Java Heap Size
The default value for heap size, perm gen, or stack size is differ from different JVMs.<br> 
The best practice is always defining your own value.<br>
 
### Suggested Java Memory
Below is my suggested value for a small to medium Java application</br>
Heap = -Xms512m -Xmx1024m</br>
PermGen = -XX:PermSize=64m -XX:MaxPermSize=128m</br>
Thread = -Xss512k</br>
P.S For most Java projects, 512k for a thread is sufficient.</br>

### Important Point<br>
Do not expect JVM will assign the optimal values for your Java application. 
The best practice is found out your memory detail

###References
1. https://cdn.journaldev.com/wp-content/uploads/2014/08/Java-Heap-Stack-Memory.png