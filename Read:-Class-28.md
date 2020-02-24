## What is props and state?

Props are used to pass data from parent to child or by the component itself. 
They are immutable and thus will not be changed. 
State is used for mutable data, or data that will change.



## What is the difference between State and props in ReactJs?

The difference is all about which component owns the data. 
State is owned locally and updated by the component itself. 
Props are owned by a parent component and are read-only. 
Props can only be updated if a callback function is passed to the child to trigger an upstream change.




