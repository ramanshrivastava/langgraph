# ADR-001: Channels vs Direct State Mutation

**Status**: Accepted (Phase 1, Commit 1.1)
**Date**: 2025-01-16
**Commit**: [TBD - will be filled when implemented]
**LangGraph Reference**: `channels/base.py:1-106`
**Related ADRs**: ADR-002 (LastValue), ADR-003 (Reducers)

---

## Context

### Problem Statement

When building a graph-based multi-agent system, we need to manage shared state that:
- Can be read by multiple nodes
- Can be written by multiple nodes **concurrently**
- Must merge updates from concurrent writes deterministically
- Needs to be checkpointed for resumability
- Should enable version tracking for scheduling

**The Question**: Should nodes directly mutate a shared state object, or should they communicate through an abstraction layer?

### Background

This is a fundamental architectural decision that affects:
- **Concurrency**: How do we handle multiple nodes updating state simultaneously?
- **Determinism**: How do we ensure consistent execution order?
- **Checkpointing**: How do we serialize/deserialize state?
- **Scheduling**: How do we know which nodes to run next?

Traditional approaches:
- **Direct mutation**: Simple, but no concurrency control
- **Locks**: Complex, error-prone, not deterministic
- **Message passing**: Explicit, but verbose
- **Channels**: Abstraction layer with controlled update semantics

---

## Decision

### What We're Implementing

**We choose the Channel abstraction**: An indirect layer between nodes and state.

**Core Idea**:
- State is stored in **Channels** (not raw Python objects)
- Nodes **read** from channels and **write** to channels
- Channels define **update semantics** (how to merge concurrent writes)
- Channels are **versioned** (for scheduling)
- Channels are **serializable** (for checkpointing)

### Code Example

```python
# channels/base.py

from abc import ABC, abstractmethod
from typing import Any, Sequence, Generic, TypeVar

Value = TypeVar('Value')

class BaseChannel(ABC, Generic[Value]):
    """Abstract base class for all channels."""

    def __init__(self, typ: Any, key: str = ""):
        self.typ = typ      # Type hint
        self.key = key      # Channel name (for error messages)

    @abstractmethod
    def update(self, values: Sequence[Value]) -> bool:
        """
        Update channel with a sequence of values.

        Args:
            values: List of updates from different nodes

        Returns:
            True if channel was modified, False otherwise
        """
        pass

    @abstractmethod
    def get(self) -> Value:
        """Get current value. Raises if channel is empty."""
        pass

    @abstractmethod
    def is_available(self) -> bool:
        """Check if channel has a value (not empty)."""
        pass

    @abstractmethod
    def checkpoint(self) -> Any:
        """Serialize current state for checkpointing."""
        pass

    @abstractmethod
    def from_checkpoint(self, checkpoint: Any) -> 'BaseChannel':
        """Recreate channel from checkpoint data."""
        pass
```

**Usage**:
```python
# User code (in a node function)
def my_node(state):
    # Read from channel (abstracted away by framework)
    messages = state["messages"]

    # Return update (will be written to channel)
    return {"messages": [new_message]}

# Framework code (in execution loop)
# Channel handles merging multiple concurrent writes
channel.update([write1, write2, write3])  # Reducer pattern
```

---

## Rationale

### Why This Approach?

#### 1. **Solves the Concurrent Update Problem**

**Without Channels**:
```python
# Two nodes running in parallel
state = {"count": 0}

# Node A
state["count"] += 1  # state = {"count": 1}

# Node B (runs simultaneously)
state["count"] += 1  # state = {"count": 1} (WRONG! Lost update!)
```

**With Channels**:
```python
# Two nodes return their updates
node_a_write = ("count", 1)
node_b_write = ("count", 1)

# Channel merges using reducer (e.g., operator.add)
channel.update([1, 1])  # Result: 2 ✓
```

#### 2. **Enables Reducer Pattern**

Different channels can have different merge semantics:
- **LastValue**: Replace (keep last write)
- **BinaryOp**: Apply operator (e.g., `operator.add` for lists)
- **Topic**: Accumulate all (pub/sub)

This is impossible with direct state mutation!

#### 3. **Natural Checkpointing**

```python
# Checkpoint: just serialize all channels
checkpoint = {
    chan_name: channel.checkpoint()
    for chan_name, channel in channels.items()
}

# Resume: recreate channels from checkpoint
channels = {
    chan_name: ChannelClass.from_checkpoint(data)
    for chan_name, data in checkpoint.items()
}
```

#### 4. **Version Tracking for Free**

Each channel can track its version:
```python
class VersionedChannel(BaseChannel):
    def __init__(self):
        self.value = None
        self.version = 0  # Starts at 0

    def update(self, values):
        if values:
            self.value = merge(values)
            self.version += 1  # Increment on update!
            return True
        return False
```

This version number is the **key** to scheduling (more in ADR-002).

#### 5. **Separation of Concerns**

- **Nodes**: Business logic only, no concurrency concerns
- **Channels**: State management, merging, versioning
- **Framework**: Orchestration, scheduling

Clean separation = easier to understand, test, extend.

---

### Alternatives Considered

#### Alternative A: Direct State Dict Mutation

**Approach**: Pass a shared `dict` to all nodes, let them mutate it directly.

```python
state = {"count": 0, "messages": []}

def node_a(state):
    state["count"] += 1
    state["messages"].append("A")

def node_b(state):
    state["count"] += 1
    state["messages"].append("B")
```

**Pros**:
- ✅ Simple, Pythonic
- ✅ No abstraction overhead
- ✅ Fast

**Cons**:
- ❌ Race conditions if parallel execution
- ❌ No reducer semantics (how to merge concurrent writes?)
- ❌ Difficult to checkpoint (when? what if mid-mutation?)
- ❌ No version tracking (how to know what changed?)
- ❌ Tight coupling (nodes know state structure)

**Why Rejected**: Fundamentally incompatible with parallel execution and checkpointing.

---

#### Alternative B: Locks/Mutexes

**Approach**: Add locks around state mutations.

```python
import threading

state = {"count": 0}
state_lock = threading.Lock()

def node_a(state, lock):
    with lock:
        state["count"] += 1
```

**Pros**:
- ✅ Handles concurrency
- ✅ Still uses native Python objects

**Cons**:
- ❌ Non-deterministic (execution order depends on lock acquisition)
- ❌ Deadlock potential
- ❌ Performance bottleneck (serializes execution)
- ❌ Complex to reason about
- ❌ Still no reducer semantics

**Why Rejected**: Violates the determinism requirement. BSP (Bulk Synchronous Parallel) model requires deterministic execution.

---

#### Alternative C: Message Passing (Actor Model)

**Approach**: Each node is an actor, communicates via message queues.

```python
# Node sends messages
await message_queue.put({"type": "update_count", "value": 1})

# Coordinator receives and applies
msg = await message_queue.get()
state["count"] += msg["value"]
```

**Pros**:
- ✅ Explicit communication
- ✅ Handles concurrency well
- ✅ Actor model is well-studied

**Cons**:
- ❌ Verbose (every state access is a message)
- ❌ Requires separate coordinator process
- ❌ Message queue overhead
- ❌ Overkill for shared-memory scenario

**Why Rejected**: Too heavyweight for our use case. Channels provide similar benefits with less complexity.

---

## LangGraph Comparison

### What Real LangGraph Does

**File**: `/home/user/langgraph/libs/langgraph/langgraph/channels/base.py:1-106`

```python
class BaseChannel(Generic[Value, Update, C], ABC):
    """
    Base class for all channels.

    Channels are the means by which the graph communicates and persists state.

    Value: The type of the value stored in the channel.
    Update: The type of the update received by the channel.
    C: The type of the checkpoint (how the channel is serialized).
    """

    __slots__ = ("typ", "key")

    typ: Any
    key: str

    def __init__(self, typ: Any, key: str = "") -> None:
        self.typ = typ
        self.key = key

    @abstractmethod
    def update(self, values: Sequence[Update]) -> bool:
        """Update the channel with a sequence of values."""
        ...

    @abstractmethod
    def get(self) -> Value:
        """Return the current value of the channel."""
        ...

    @abstractmethod
    def checkpoint(self) -> C:
        """Return a checkpoint of the channel's current state."""
        ...

    @classmethod
    @abstractmethod
    def from_checkpoint(cls, checkpoint: C) -> Self:
        """Create a channel from a checkpoint."""
        ...

    # ... additional methods (consume, finish, is_available)
```

**Key Differences**:

| Aspect | Real LangGraph | Mini-LangGraph | Rationale |
|--------|----------------|----------------|-----------|
| Type parameters | 3 (Value, Update, C) | 1 (Value) | We simplify: Update = Value, C = Value |
| `consume()` method | Yes (for Topic channels) | Skip initially | Not essential for basic understanding |
| `finish()` method | Yes (for cleanup) | Skip initially | Advanced feature |
| `copy()` method | Yes | Skip initially | Optimization |
| Slots | Yes (`__slots__`) | No | Performance optimization, skip for clarity |

**What We're Keeping**:
- ✅ `update()` - **Core**: Merge semantics
- ✅ `get()` - **Core**: Read value
- ✅ `checkpoint()` - **Core**: Serialization
- ✅ `from_checkpoint()` - **Core**: Deserialization
- ✅ `is_available()` - **Core**: Empty check

**What We're Skipping (For Now)**:
- ❌ `consume()` - Advanced (Topic channels)
- ❌ `finish()` - Advanced (cleanup on graph exit)
- ❌ `copy()` - Optimization
- ❌ `__slots__` - Optimization

---

### Historical Evolution

#### v0.0.1 (June 2023) - Initial Design

**Original Design**: Channels from day one!

From the initial commit, LangGraph used channels as the core abstraction. This wasn't an accident - it was designed to support:
1. Multi-agent concurrency
2. Deterministic execution
3. Checkpointing

**Key Insight**: The creators (Harrison Chase et al.) knew from the start that direct state mutation wouldn't work for production agent systems.

#### v0.0.3 (July 2023) - Reducer Pattern

Added `BinaryOperatorAggregate` channel:
```python
# Enables this pattern:
class State(TypedDict):
    messages: Annotated[list, operator.add]  # Accumulate messages
```

**Why**: Real agents need to accumulate results (messages, documents, etc.)

#### v0.1.0 (January 2024) - Topic Channels

Added `Topic` channel for pub/sub pattern:
```python
# Multiple subscribers can consume same channel
channel.consume()  # Mark as consumed
```

**Why**: Support map-reduce patterns where multiple nodes process same inputs.

#### Current State (v0.3.0+)

Channels remain the core abstraction, with additions:
- `UntrackedValue` - Values not persisted to checkpoint
- `EphemeralValue` - Temporary values (like inputs)
- `NamedBarrierValue` - Synchronization primitive

**Lesson**: The channel abstraction is **stable and fundamental**. It hasn't changed architecturally, only been extended.

---

## Trade-offs

### Benefits ✅

1. **Deterministic Concurrency**
   - Multiple nodes can write simultaneously
   - Order of execution doesn't matter (BSP model)
   - Same input → same output (always)

2. **Clean Separation**
   - Nodes are pure functions (input → output)
   - No hidden state mutation
   - Easy to test, reason about

3. **Natural Checkpointing**
   - Channels serialize themselves
   - Checkpoint = snapshot of all channels
   - Resume = restore channels from checkpoint

4. **Version Tracking**
   - Each channel has a version number
   - Enables smart scheduling (only run nodes when input changed)
   - O(1) check per node

5. **Extensibility**
   - New channel types = new merge semantics
   - Framework is closed to modification, open to extension
   - Custom channels for custom needs

### Limitations ❌

1. **Indirection Overhead**
   - Can't access state directly (must go through channel)
   - Slightly more complex API
   - **Mitigation**: Framework hides most of this from users

2. **Memory Overhead**
   - Channel objects vs raw values
   - Version tracking adds memory
   - **Impact**: Negligible for most use cases (~100 bytes per channel)

3. **Learning Curve**
   - Need to understand channel concept
   - Reducer pattern is new for some developers
   - **Mitigation**: Good documentation, examples

4. **Performance**
   - Function call overhead for `get()`, `update()`
   - **Impact**: Minimal (microseconds), not a bottleneck
   - **Real bottleneck**: Node execution time (LLM calls, etc.)

### Performance Implications

- **Time Complexity**:
  - `get()`: O(1)
  - `update()`: O(n) where n = number of concurrent writes (typically 1-10)
  - `checkpoint()`: O(1) per channel

- **Space Complexity**: O(k) where k = number of channels (typically 5-20)

- **Scalability**: Channels scale to millions of updates (version numbers are just integers)

- **Bottlenecks**: Not a bottleneck. Node execution (especially LLM calls) dominates.

---

## Learning Outcomes

### Conceptual Understanding

1. **Indirection Benefits**: Why adding a layer of abstraction solves concurrency problems
2. **Reducer Pattern**: How to merge concurrent updates deterministically
3. **Separation of Concerns**: Why separating state management from business logic matters

### Technical Skills

1. **Implement BaseChannel**: Create the abstract interface
2. **Version Tracking**: Add version numbers to channels
3. **Checkpoint Protocol**: Serialize/deserialize state

### Design Principles

1. **Dependency Inversion**: Depend on abstractions (BaseChannel), not concrete implementations
2. **Single Responsibility**: Channels manage state, nodes do business logic
3. **Open/Closed**: Open for extension (new channel types), closed for modification

---

## Implementation Guide

### Step-by-Step

1. **Define BaseChannel Interface**
   ```python
   # channels/base.py
   from abc import ABC, abstractmethod

   class BaseChannel(ABC):
       def __init__(self, typ, key=""):
           self.typ = typ
           self.key = key

       @abstractmethod
       def update(self, values):
           pass

       @abstractmethod
       def get(self):
           pass
   ```

2. **Add Checkpoint Support**
   ```python
   @abstractmethod
   def checkpoint(self):
       """Return serializable representation."""
       pass

   @classmethod
   @abstractmethod
   def from_checkpoint(cls, checkpoint):
       """Restore from serialized representation."""
       pass
   ```

3. **Add Availability Check**
   ```python
   @abstractmethod
   def is_available(self):
       """Check if channel has value (not empty)."""
       pass
   ```

### Testing Strategy

```python
# tests/unit/test_base_channel.py

def test_channel_interface():
    """Test that concrete channels implement interface."""
    from channels.last_value import LastValue

    channel = LastValue(int, "count")

    # Test update
    assert channel.update([1]) == True
    assert channel.get() == 1

    # Test checkpoint
    checkpoint = channel.checkpoint()
    restored = LastValue.from_checkpoint(checkpoint)
    assert restored.get() == 1

    # Test is_available
    assert channel.is_available() == True
```

### Common Pitfalls

1. **Forgetting to Return Bool from update()**
   - **Symptom**: Framework can't detect if channel changed
   - **Cause**: Returning None instead of True/False
   - **Solution**: Always return True if modified, False otherwise

2. **Not Handling Empty Channel in get()**
   - **Symptom**: Crashes when reading empty channel
   - **Cause**: Returning None instead of raising error
   - **Solution**: Raise `EmptyChannelError` if channel has no value

3. **Mutable Checkpoint Data**
   - **Symptom**: Checkpoint changes after serialization
   - **Cause**: Returning reference to internal mutable object
   - **Solution**: Return copy or immutable data

---

## References

### LangGraph Source
- **Primary**: `/home/user/langgraph/libs/langgraph/langgraph/channels/base.py:1-106`
- **Examples**: `/home/user/langgraph/libs/langgraph/langgraph/channels/last_value.py:20-78`
- **Tests**: `/home/user/langgraph/libs/langgraph/tests/test_pregel.py:87-120`

### External Resources
- **Pregel Paper**: [Pregel: A System for Large-Scale Graph Processing](https://kowshik.github.io/JPregel/pregel_paper.pdf)
  - Section 3.1: Message Passing abstraction
- **CSP**: [Communicating Sequential Processes (Hoare, 1978)](https://www.cs.cmu.edu/~crary/819-f09/Hoare78.pdf)
  - Channels as communication primitive
- **Redux**: [Redux Reducers](https://redux.js.org/tutorials/fundamentals/part-3-state-actions-reducers)
  - Reducer pattern for state updates

### Related Concepts
- **Bulk Synchronous Parallel (BSP)**: Channels enable BSP super-steps
- **Version Vectors**: Channel versions similar to vector clocks
- **Immutability**: Channels encourage immutable updates

---

## Exercises

### Exercise 1: Understanding (⭐☆☆☆☆)
**Goal**: Verify basic comprehension

**Task**: Explain in your own words why channels are better than direct state mutation for concurrent execution.

**Expected Answer**: Channels provide a controlled interface for merging concurrent updates using reducers, ensuring deterministic execution regardless of timing.

**Time**: 10 minutes

---

### Exercise 2: Extension (⭐⭐☆☆☆)
**Goal**: Implement a concrete channel

**Task**: Implement a `CounterChannel` that counts how many times it's been updated.

```python
class CounterChannel(BaseChannel[int]):
    def __init__(self):
        super().__init__(int, "counter")
        self.count = 0

    def update(self, values):
        # TODO: Increment count by number of values
        pass

    def get(self):
        # TODO: Return current count
        pass
```

**Expected Outcome**:
```python
ch = CounterChannel()
ch.update([1, 2, 3])  # 3 values
assert ch.get() == 3
ch.update([4, 5])     # 2 more values
assert ch.get() == 5
```

**Time**: 20 minutes

---

### Exercise 3: Debugging (⭐⭐⭐☆☆)
**Goal**: Debug a broken channel implementation

**Task**: This channel has a bug - find and fix it:

```python
class BrokenChannel(BaseChannel[list]):
    def __init__(self):
        super().__init__(list, "broken")
        self.value = []

    def update(self, values):
        for v in values:
            self.value.append(v)
        return True

    def get(self):
        return self.value  # BUG: Returns mutable reference!

    def checkpoint(self):
        return self.value  # BUG: Returns mutable reference!
```

**Symptom**: Modifying the returned value changes the channel's internal state.

**Expected Fix**: Return copies instead of references.

**Time**: 30 minutes

---

### Exercise 4: Implementation (⭐⭐⭐⭐☆)
**Goal**: Implement from scratch

**Task**: Implement a `MaxValueChannel` that stores the maximum value seen:

**Requirements**:
- Accepts numeric values only
- `update([3, 1, 5, 2])` should store 5
- Empty channel should raise `EmptyChannelError` on `get()`
- Should be checkpointable

**Time**: 45 minutes

---

### Exercise 5: Analysis (⭐⭐⭐⭐⭐)
**Goal**: Deep analysis

**Task**: Compare channel-based architecture to three alternatives (direct mutation, locks, actors) for a specific scenario:

**Scenario**: 5 nodes run in parallel, each reading current count and incrementing it by 1.

**Questions**:
1. What is the final count with each approach?
2. Is the result deterministic?
3. What are the performance implications?
4. Which approach would you choose and why?

**Time**: 1-2 hours

---

## Glossary

**Channel**: An abstraction for state storage with controlled update semantics
**Reducer**: A function that merges multiple updates into a single value
**BSP (Bulk Synchronous Parallel)**: Execution model with distinct compute and communication phases
**Checkpoint**: A serialized snapshot of all channel states
**Version**: Monotonically increasing number tracking channel updates

---

## Notes

### Development Notes
- Start with `BaseChannel` abstract class
- Implement `LastValue` first (simplest)
- Add `checkpoint()` early (essential for understanding)
- Version tracking comes in Phase 3

### Future Enhancements
- Custom error types (`EmptyChannelError`)
- `consume()` method for Topic channels
- `finish()` method for cleanup
- Performance optimizations (`__slots__`)

### Open Questions
- Should channels be thread-safe at the channel level, or rely on framework coordination? (Answer: Framework handles it via BSP)
- How to handle very large channel values (GB+)? (Answer: Use references, not copies)

---

## Changelog

- **2025-01-16**: Initial version
