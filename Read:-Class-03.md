## Hoisting

hoisting is a feature of java script language that can not be disabled , variable and functions get hoisted in the top of the code this means that no matter where functions and variables are declared, they are moved to the top of their scope regardless of whether their scope is global or local . 


## The Call Stack

what is call stake ? 
we can say what last in is first out , this is call stake and how it works . so its mechanism for an interpreter to keep track of its place in a script that calls multiple functions .


## The Callback Queue
so what is callback queue ? 
> A queue callback is a flow option presented to a caller waiting in a queue. After waiting a specified length of time, the caller can choose to receive a callback from an agent when their request reaches the top of the queue instead of waiting on the phone.

so when we call an asynchronous function for example getting data from API what happen is the function pushed onto the V8 call stack because its need a time to get data so java script will keep it running while he going through , once he get the data , it will pass any results into the callback and enqueue the callback on V8 ;



