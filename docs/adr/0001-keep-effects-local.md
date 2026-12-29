# 1. Keep side effects local so readers can follow a change

- Status: accepted
- Date: 2026-12-29

## Context

A maintainer working on how a stamp fits a surface should not have to trace
network messages to find out whether a geometry calculation changes game state.
Likewise, someone working on the map cache needs to know which step produces
each part of the cache without searching for writes to shared tables.

Large maps put pressure on memory even during construction. Frequent paint
requests leave little time for temporary allocations. Copying a table at every
function boundary can make ownership clear at a cost we cannot always afford.

## Decision

Make it possible to tell what a function reads and changes from its inputs,
outputs, and stated purpose. Prefer passing inputs and returning results.
When a function fills or updates an existing object, pass that object explicitly
and make clear which parts it changes. For example, a packing function can
update the supplied rectangles in place and return the scale of the layout.

Give persistent state one owning module. Other modules ask the owner to change
it rather than writing directly to shared tables. Keep temporary results local
to the operation that needs them.

Separate calculations from decisions about how to use their results. Computing
a placement should not also send it over the network. Distinct responsibilities
need not mean separate passes, copies, or intermediate tables.

Look first for work or storage that can be eliminated. When a lower-level
optimization makes code harder to follow, justify it with measurements and
keep the complexity local to the operation that benefits.

## Consequences

Readers can trace data flow and check calculations without understanding
unrelated state changes. We can still reuse storage and combine work in a
single traversal. In return, callers must know which arguments may change,
and maintainers must keep those contracts accurate when optimizing a routine.
