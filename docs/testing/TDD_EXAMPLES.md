# TDD Examples for AI Agent

> **Customization Guide:** Snippets use pseudo-code with placeholders `[LANGUAGE]` / `[TEST_FRAMEWORK]` (`test`, `expect`, `mock`, `stub`, `spy`). Translate directly to your stack (Jest, Pytest, JUnit, RSpec, Go `testing`, xUnit, etc.). Keep the **structure** and **intent**; swap only syntax.

---

### 1. Red → Green → Refactor (with Triangulation)

**Red** — one failing test, stub just enough to run:
```
// sum.[test_ext]
test "returns 0 for empty list" {
  expect(sum([])).toBe(0)    // FAILS: sum not implemented
}

// sum.[src_ext]
func sum(xs) { throw NotImplemented }
```

**Green — Fake It** (minimum code, even a constant):
```
func sum(xs) { return 0 }
```

**Red #2 — Triangulate** (force generalization):
```
test "sums a single element"      { expect(sum([5])).toBe(5) }
test "sums multiple elements"     { expect(sum([1,2,3])).toBe(6) }
```

**Green — Obvious Implementation** now justified:
```
func sum(xs) { return reduce(xs, 0, +) }
```

**Refactor** — improve both sides without changing behavior:
```
// Production: extract intent, no behavior change
func sum(xs) { return xs.fold(initial=0, op=add) }

// Tests: remove duplication via data-driven table
test.each([
  [[],        0],
  [[5],       5],
  [[1,2,3],   6],
  [[-1,1],    0],    // edge: cancellation
])("sum(%p) == %p", (input, expected) => {
  expect(sum(input)).toBe(expected)
})
```

---

### 2. AAA + Behavior over Implementation

**Scenario**: `UserList` returns only active users.

**BAD — Change-Detector** (asserts internal fields, private state):
```
expect(list._rawUsers.length).toBe(2)
expect(list.__activeFilter.isApplied).toBe(true)
```

**GOOD — AAA, black-box**:
```
test "should_return_only_active_users_when_mixed_list" {
  // Arrange
  const users = [
    { id: 1, active: true  },
    { id: 2, active: false },
  ]
  const list = UserList(users)

  // Act
  const result = list.getActiveUsers()

  // Assert (observable outcome)
  expect(result).toHaveLength(1)
  expect(result[0].id).toBe(1)
}
```

---

### 3. Test Doubles — pick the weakest one

**Scenario**: `Notifier` emails user on creation.

#### 3a. Stub + state assertion (preferred)
```
test "given_user_created_then_email_recorded_in_outbox" {
  // Arrange: Fake = lightweight in-memory impl
  const outbox   = InMemoryOutbox()
  const notifier = Notifier(outbox)

  // Act
  notifier.onUserCreated({ email: "test@example.com" })

  // Assert: state, not interaction
  expect(outbox.messages).toEqual([{ to: "test@example.com" }])
}
```

#### 3b. Mock + interaction assertion (only when state is unavailable)
```
test "should_invoke_external_email_gateway_exactly_once" {
  // Arrange
  const gateway = mock<EmailGateway>()    // we own this port
  const notifier = Notifier(gateway)

  // Act
  notifier.onUserCreated({ email: "test@example.com" })

  // Assert: interaction with an owned port (not a 3rd-party SDK)
  expect(gateway.send).toHaveBeenCalledTimes(1)
  expect(gateway.send).toHaveBeenCalledWith("test@example.com")
}
```

> Rule: **don't mock what you don't own** — wrap the vendor SDK behind `EmailGateway` port, mock the port.

---

### 4. Async, Time, Randomness — control the seams

```
test "should_retry_twice_then_succeed" {
  // Arrange: inject clock + fake timers; stub API
  const clock = FakeClock()
  const api   = stub<Api>().getUser
                  .onCall(0).rejectsWith(Timeout)
                  .onCall(1).rejectsWith(Timeout)
                  .onCall(2).resolvesWith({ name: "Alice" })
  const svc   = UserService(api, clock)

  // Act
  const promise = svc.getUserData(1)
  clock.advanceBy("2s")      // no real sleep
  const user = await promise

  // Assert
  expect(user.name).toBe("Alice")
  expect(api.getUser).toHaveBeenCalledTimes(3)
}
```

> Never use real `sleep`, wall clock, or `Math.random()` in unit tests — inject them.

---

### 5. Antipatterns to delete on sight

#### Anchor Test (asserts absence of removed code)
```
test "no longer exposes LegacyAuth" {
  expect(global.LegacyAuth).toBeUndefined()
}
```

#### Legacy Ballast (feature removed, test kept)
```
test "supports MD5 passwords" { /* MD5 was removed 2 releases ago */ }
```

#### Change-Detector (mirrors implementation)
```
test "calls _normalize then _persist then _emit" {
  expect(spy).toHaveBeenCalledInOrder(_normalize, _persist, _emit)
}
```

#### Replacement — assert current behavior
```
test "authenticates_with_valid_credentials" {
  const auth = NewAuth(userRepo=stubRepoWith({ u: hash("p") }))
  expect(auth.login("u", "p")).toBe(true)
}
```

---

### 6. Edge-case discipline (boundary-driven)

For every new behavior, write tests for at least:

-   **Happy path** — typical input.
-   **Empty / zero / null** — degenerate input.
-   **Boundary** — min, max, off-by-one.
-   **Invalid** — rejected input / expected error type.
-   **Idempotence / repeatability** — if applicable.

```
test.each([
  ["empty",    "",        Error("input required")],
  ["too_long", "a"*(MAX+1), Error("input too long")],
  ["min",      "a",       ok("a")],
  ["max",      "a"*MAX,   ok("a"*MAX)],
])("validate(%s)", (_name, input, expected) => {
  expect(() => validate(input)).toMatch(expected)
})
```

---

### 7. TDD-Bypass — rare, reviewer-gated

Only for non-logic bootstrap. Kept minimal; behavior covered by integration test.

```
// TDD-Bypass: platform entrypoint, no business logic; covered by e2e/smoke.spec
// Approved-by: <reviewer>
func main() {
  wireContainer().start()
}
```

---

> "Keep it dense. Code over prose. Test behavior, not syntax."
