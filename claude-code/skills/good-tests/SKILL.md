---
name: good-tests
description: >
  How to write good tests, what to test, and which tests to leave out or delete.
  Use when writing, reviewing or debugging any form of software test, for example
  unit tests, integration tests, e2e tests, property-based tests or deterministic
  simulation tests, when a change of the code makes a test fail, or when writing
  code that will be tested.
---
A good test captures a property that a consumer of the code relies on: a
contract, a behavior or a side effect of the library, API or application. It
fails when the code breaks the property, and it passes on every other correct
implementation. Before you write or keep a test, think of a correct rewrite of
the code. A test that fails on the rewrite changes along with its code: it slows
down each change and catches no regression.

## What to assert

Take the property from the documentation and the purpose of the code, not from
what the code returns today. For a hash set, "an item that was added and not
removed is in the set" is a property. The iteration order is not, even if the
present code always gives the same one.

Define the property once, separately from the inputs, and check it against many
inputs, generated or exhaustively enumerated. This also covers the adversarial
inputs that nobody thinks of. Get the correct result from a source that does not
repeat the code under test:

- a simple model that runs beside the code, such as a plain list for a set
- a closed form or an independent implementation
- a round trip, a symmetry or a conserved quantity
- an invariant, checked after every step of the test
- for hostile inputs, that nothing crashes and the invariants stay true

Encode the invariants of the code itself as assertions in the code, so that every
test that runs the code checks them.

One example is enough where the example is the contract, such as a documented
file format, or where it is the input of a bug that was fixed.

With random inputs, use _swarm testing_: disable a random subset of the
operations in each run, so that the runs reach states that an even mix never
reaches, such as a set that only grows.

## What to leave out

- A default, a constant, a count, a text, debug output, a private layout or the
  sequence of internal calls. Such a test repeats the code.
- A property that another test covers. Add the new input or operation to the
  generator of that test instead of writing a second test.
- A case that is outside of the task.

A small change needs few lines of tests. When it adds behavior, one test must fail
without the change, and often one more operation and one assertion in a test that
exists are enough. When it only changes a value, such as a default, it needs none.

## When a change makes a test fail

If the change breaks a property that consumers rely on, fix the code. If the
test only repeats what the code did before, delete the test. Do not update it to
the new values: it would fail again at the next intended change, and it would
still catch no bug.

## Time, concurrency and speed

Tests never depend on the physical time of a machine, neither implicitly
(sleeping, polling, busy-waiting, a timeout that detects a hang) nor explicitly
(measuring it), because they become flaky and slow. Inject or simulate the time.

Test concurrent code with a tool that controls the scheduling and runs many
interleavings, exhaustively or at random from a seed, such as loom or shuttle in
Rust.
Racing real threads many times is not such a test.

Keep each test as fast as the property that it checks permits. No single limit
fits every test: a property-based test, a simulation or a model checker finds more
bugs the longer it runs. Make its budget (cases, seeds, steps, search depth) a
parameter, with a default that is small enough to run with every change and a
larger value for CI or a run on request. Always set a bound, because an exhaustive
search of interleavings may never end. Spend a part of the budget on a few long
sequences: some bugs appear only in a large state, such as after a table has grown
or a tree node has split.
