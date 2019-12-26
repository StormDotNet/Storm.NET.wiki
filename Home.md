# Storm.NET - Simple Topologically Ordered Reactive Model

## Introduction

### The diamond dependency diagram problem.

In the diamond dependency diagram there are four nodes:
1. **Input** represent the user input.
2. **A** is a transformation of **Input**.
3. **B** is also a transformation of **Input**.
4. **Output** combine **A** and **B**.

![2019-12-26_13h35_08](https://user-images.githubusercontent.com/9695349/71476317-bae7c680-27e4-11ea-863e-e909b8ce3765.png)

In a classical event driven data model, a modification of **Input** raises a chain of `update` events, in a deep first pattern:
* **Input**
  * **A**
    * **Ouput**
  * **B**
    * **Ouput**

**Output** will raise two `update` events with an intermediate incoherent state.

### The diamond dependency diagram solution.

The *Storm.Net* library is a reactive data model where the `update` events are raised only when all dependencies are up to date and consequently, without intermediate incoherent state.

To achieve this, the `update` event is split in two events:
* `EnterUpdate` To notify an incoming update.
* `LeaveUpdate` To notify the update finalization.

This allow the implementation to count the updating dependencies.

In the diamond dependency diagram, the **Output** node will receive two `EnterUpdate` events then two `LeaveUpdate` events:
1. `EnterUpdate` from *A*. **Output** count 1 incoming update. And raise an unique `EnterUpdate` event to it's listener.
2. `EnterUpdate` from *B*. **Output** count 2 incoming update.
3. `LeaveUpdate` from *A*. **Output** count 1 remaining update finalization.
4. `LeaveUpdate` from *B*. **Output** count 0 remaining update finalization. **Ouput** value is then evaluated on it's updated dependencies and raise an unique `LeaveUpdate` event to it's listener.

Using the *Storm.Net* library, an implementation of the diamond dependency diagram below may be:
```C#
var input = Storm.Input.Create<int>();

// Let's divide input value by 2
var a = Storm.Func.Create(input, aValue => aValue / 2); // a store the quotient
var b = Storm.Func.Create(input, bValue => bValue % 2); // b store the remainder

// Let's build back the input value
var output = Storm.Func.Create(a, b, (aValue, bValue) => aValue * 2 + bValue); // output store the same value as input
```

When **input** is updated, **output** will only raise one **EnterUpdate/LeaveUpdate** event notification.