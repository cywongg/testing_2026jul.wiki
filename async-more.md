async
2
↓
3
Compiler generates State Machine
4
 
5
await
6
↓
7
Task complete?
8
 
9
YES
10
↓
11
Continue immediately
12
 
13
NO
14
↓
15
Save state
16
Store local variables
17
Register continuation
18
Return control
19
 
20
Later...
21
↓
22
Task completes
23
↓
24
Continuation runs
25
↓
26
State restored
27
↓
28
Resume after await