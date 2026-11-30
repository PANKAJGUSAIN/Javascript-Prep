# Asynchronous JavaScript and the Event Loop

Asynchronous JavaScript interviews often ask candidates to predict the order in which synchronous code, promise callbacks, and timers execute.

## Core pieces

- Call stack: tracks the JavaScript functions currently executing.
- Host environment: provides facilities such as timers, networking, and browser events.
- Task queue: holds callbacks such as timer callbacks when they become ready.
- Microtask queue: holds promise reaction callbacks and other microtasks.
- Event loop: coordinates when queued work can run after the current stack is clear.

The exact host APIs differ between browsers and Node.js, but the core promise-versus-timer ordering is a common interview topic.

## Typical scheduling sequence

1. Run the current synchronous script.
2. When the call stack becomes empty, process pending microtasks.
3. Continue processing microtasks until the microtask queue is empty.
4. Select the next task when the host event loop is ready.
5. After that task completes, process microtasks again.

## Promises

A promise represents an eventual result. Its state is pending, fulfilled, or rejected. Calling then, catch, or finally registers reactions; those reactions run asynchronously as microtasks when scheduled.

A promise executor function passed to new Promise runs synchronously. This distinction is a frequent source of output-order questions.

## Timers

setTimeout schedules a callback to become eligible after at least the requested delay. It does not guarantee that the callback runs at the exact delay. The callback still waits for the current stack and earlier scheduled work.

## async and await

An async function always returns a promise. Await pauses the async function's continuation until the awaited value settles; the continuation is scheduled asynchronously. Awaiting a non-promise value is allowed and still yields control before the continuation proceeds.

## Error handling

- A throw inside an async function rejects the promise returned by that function.
- try/catch can handle an awaited rejection when the await is inside the try block.
- A rejected promise must be handled or deliberately propagated.
- Promise chains can transform failures with catch.

## Output-prediction checklist

For each snippet:
1. Mark all synchronous statements.
2. Mark promise executor code as synchronous.
3. Put promise reactions into the microtask queue.
4. Put timer callbacks into the task queue when they become eligible.
5. Finish the current stack.
6. Drain microtasks before the next task.
7. Explain the ordering rather than memorising a fixed output.

## Practice prompts

- Does the Promise executor run synchronously?
- Why does a resolved promise callback usually run before a zero-delay timer?
- Does setTimeout(..., 0) mean immediate execution?
- What does an async function return?
- How does try/catch handle an awaited rejection?