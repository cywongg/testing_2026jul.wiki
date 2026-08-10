~~~
This is actually the most important part of async/await, so let's slow down here.

Forget C# for a second.

Imagine:

async Task Foo()
{
    Console.WriteLine("A");

    await Task.Delay(5000);

    Console.WriteLine("B");
}


You can think of the method as:

Part 1
---------
Print A

WAIT

Part 2
---------
Print B


Now imagine the delay is not finished yet.

The runtime asks:

"If I stop executing this method now, how will I know to run Part 2 later?"

This is where continuation comes from.

A continuation is basically:

"What should run after the awaited task completes?"


For the example:

Continuation
    =
Print B


Now let's connect all the pieces.

When await sees an unfinished Task:

await
    ↓
Task not finished


the state machine does:

1. Save locals
   (variables)

2. Save current position
   (I'm stopped at await #1)

3. Register continuation
   (run the code after await later)

4. Return control


So:

Save state


means:

Remember:
- variables
- current execution point


while

Register continuation


means:

Remember:
"What code should execute next?"


For example:

async Task Foo()
{
    int x = 5;

    await Task.Delay(5000);

    Console.WriteLine(x);
}


The compiler-generated state machine must remember:

x = 5


and

Resume at:
Console.WriteLine(x);


Otherwise after 5 seconds it would have no idea where to continue.

This is why I often summarise async/await as:

await
    =
Pause Method

State Machine
    =
Remember Everything
Needed To Continue Later


The state machine is literally the mechanism that lets an async method be "paused" and "resumed".

Based on that picture, what do you think the difference is between:

Thread.Sleep(5000);


and

await Task.Delay(5000);


in terms of whether the method can be paused and resumed later?


Save state
16
Store local variables
17
Register continuation
18
Return control
~~~