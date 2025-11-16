# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Commit**: [commit hash when implemented]
**LangGraph Reference**: [file:line]
**Related ADRs**: [ADR-XXX, ADR-YYY]

---

## Context

### Problem Statement
What problem are we solving?
- What is the current situation?
- What makes this challenging?
- What constraints exist?

### Background
Why does this matter for understanding LangGraph?
- Historical context
- Related concepts
- Prerequisites to understand

---

## Decision

### What We're Implementing
Clear, concise statement of the approach.

### Code Example
```python
# Our mini-langgraph implementation
# Show the key code that implements this decision
```

---

## Rationale

### Why This Approach?

1. **Reason 1**: Detailed explanation
   - Supporting evidence
   - Benefits

2. **Reason 2**: Detailed explanation
   - Supporting evidence
   - Benefits

3. **Reason 3**: Detailed explanation
   - Supporting evidence
   - Benefits

### Alternatives Considered

#### Alternative A: [Name]
- **Description**: What is it?
- **Pros**: What are the benefits?
- **Cons**: What are the drawbacks?
- **Why Rejected**: Final decision rationale

#### Alternative B: [Name]
- **Description**: What is it?
- **Pros**: What are the benefits?
- **Cons**: What are the drawbacks?
- **Why Rejected**: Final decision rationale

---

## LangGraph Comparison

### What Real LangGraph Does

**File**: `/home/user/langgraph/libs/langgraph/langgraph/[file]:[start-line]`

```python
# Actual LangGraph code
# Show the real implementation
```

**Key Points**:
- Implementation detail 1
- Implementation detail 2
- Implementation detail 3

### Our Simplifications

| Aspect | Real LangGraph | Mini-LangGraph | Rationale |
|--------|----------------|----------------|-----------|
| Feature X | Complex | Simple | Learning focus |
| Feature Y | Optimized | Straightforward | Clarity |
| Feature Z | Full | Subset | Scope |

### What We're Keeping

Why we're keeping certain aspects even though they're complex:
- **Aspect A**: Because it's essential to understanding [concept]
- **Aspect B**: Because it demonstrates [principle]

### What We're Skipping (For Now)

Features we're omitting and why:
- **Feature X**: Not essential for core understanding
- **Feature Y**: Can be added in Phase N+1
- **Feature Z**: Optimization, not fundamental design

---

## Historical Evolution

### Original Design (v0.X.X - YYYY-MM)
- Initial approach
- Why it was designed this way
- What problem it solved

### Major Changes (v0.Y.Y - YYYY-MM)
- What changed?
- Why?
- Impact

### Current State (v0.Z.Z - YYYY-MM)
- Modern implementation
- Recent improvements
- Future direction

### Lessons from Evolution
What can we learn from how this evolved?

---

## Trade-offs

### Benefits ✅

1. **Benefit 1**
   - Explanation
   - Impact

2. **Benefit 2**
   - Explanation
   - Impact

### Limitations ❌

1. **Limitation 1**
   - What we're giving up
   - When this matters
   - Potential workarounds

2. **Limitation 2**
   - What we're giving up
   - When this matters
   - Potential workarounds

### Performance Implications

- **Time Complexity**: O(?)
- **Space Complexity**: O(?)
- **Scalability**: How does this scale?
- **Bottlenecks**: Where are the bottlenecks?

---

## Learning Outcomes

After implementing this decision, you should understand:

### Conceptual Understanding
1. **Concept 1**: [High-level understanding]
2. **Concept 2**: [Why this pattern is used]
3. **Concept 3**: [How it relates to other parts]

### Technical Skills
1. **Skill 1**: [What you can implement]
2. **Skill 2**: [What you can debug]
3. **Skill 3**: [What you can extend]

### Design Principles
1. **Principle 1**: [Design pattern learned]
2. **Principle 2**: [Architecture insight]
3. **Principle 3**: [Trade-off appreciation]

---

## Implementation Guide

### Step-by-Step

1. **Step 1**: [What to do]
   - Details
   - Code snippet
   - Expected outcome

2. **Step 2**: [What to do]
   - Details
   - Code snippet
   - Expected outcome

### Testing Strategy

```python
# Test 1: Basic functionality
def test_basic():
    # Setup
    # Execute
    # Assert

# Test 2: Edge cases
def test_edge_cases():
    # Test edge case 1
    # Test edge case 2
```

### Common Pitfalls

1. **Pitfall 1**: [What might go wrong]
   - **Symptom**: How to recognize it
   - **Cause**: Why it happens
   - **Solution**: How to fix it

2. **Pitfall 2**: [What might go wrong]
   - **Symptom**: How to recognize it
   - **Cause**: Why it happens
   - **Solution**: How to fix it

---

## References

### LangGraph Source
- **Primary**: `/home/user/langgraph/libs/langgraph/langgraph/[file]:[lines]`
- **Related**: `/home/user/langgraph/libs/langgraph/langgraph/[file]:[lines]`
- **Tests**: `/home/user/langgraph/libs/langgraph/tests/[file]:[lines]`

### External Resources
- **Papers**: [Title, Author, Year, Link]
- **Blog Posts**: [Title, Link]
- **Talks**: [Title, Speaker, Link]
- **Documentation**: [Link]

### Related Concepts
- **Concept A**: [Brief description, reference]
- **Concept B**: [Brief description, reference]

---

## Exercises

### Exercise 1: Understanding (⭐☆☆☆☆)
**Goal**: Verify basic comprehension

**Task**: [Simple task to verify understanding]

**Expected Outcome**: [What should happen]

**Time**: 10-15 minutes

---

### Exercise 2: Extension (⭐⭐☆☆☆)
**Goal**: Apply knowledge to new scenario

**Task**: [Extend the implementation]

**Hints**:
- Hint 1
- Hint 2

**Expected Outcome**: [What should work]

**Time**: 30-45 minutes

---

### Exercise 3: Debugging (⭐⭐⭐☆☆)
**Goal**: Debug a broken implementation

**Task**: We've introduced a bug: [description]

**Bug Location**: [Hint about where to look]

**Expected Fix**: [What needs to change]

**Time**: 45-60 minutes

---

### Exercise 4: Implementation (⭐⭐⭐⭐☆)
**Goal**: Implement from scratch

**Task**: [Implement related feature from specification]

**Requirements**:
- Requirement 1
- Requirement 2
- Requirement 3

**Time**: 1-2 hours

---

### Exercise 5: Analysis (⭐⭐⭐⭐⭐)
**Goal**: Deep analysis and optimization

**Task**: [Complex analytical task]

**Questions to Answer**:
- Question 1
- Question 2
- Question 3

**Time**: 2-3 hours

---

## Glossary

**Term 1**: Definition
**Term 2**: Definition
**Term 3**: Definition

---

## Notes

### Development Notes
- Note 1: [Implementation detail]
- Note 2: [Debugging tip]
- Note 3: [Performance observation]

### Future Enhancements
- Enhancement 1: [What could be added]
- Enhancement 2: [How to extend]

### Open Questions
- Question 1: [Unresolved question]
- Question 2: [Area for further exploration]

---

## Changelog

- **YYYY-MM-DD**: Initial version
- **YYYY-MM-DD**: Updated [section] based on [reason]
- **YYYY-MM-DD**: Added [content] for clarity
