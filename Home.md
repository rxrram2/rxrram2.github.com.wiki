Welcome to the rxrram2.github.com wiki!

## Algorithm Framework
<h3>
  <a id="algorithm" class="anchor" href="#algorithm" aria-hidden="true"></a>How to choose Algorithm ?</h3>
There are so many algorithms and you might have probably learnt many in your undergrad and graduate courses.
Often when problems are presented in interviews, the key factor is to identify which one is the right algorithm for the problem. 

Recipe for choosing Algorithm approaches:  
Step 1. What kind of problem is it ?  
     Sorting  
     Searching   
     Streaming Related Problem  
     Optimization Problem   
     
Step 2. If Sorting Problem   
       Quick Sort o(nlogn)  
       Merge Sort o(nlogn) with additional Space  
       Heap Sort  o(nlogn)  

Step 3. If Searching Problem,  
       Linear Search o(n)  
       Binary Search o(logn)  
       Hashing o(1)  

Step 4.   
      Brute force approach first.   

Step 5.   
      Can the problem be divided into sub problems ?. Overlapping sub problems ?.   
      If yes, use dynamic programming  
      else use DAC (Divide and Conquer) approach  

Step 6.   
      If none, check Greedy or Backtracking approach works.   