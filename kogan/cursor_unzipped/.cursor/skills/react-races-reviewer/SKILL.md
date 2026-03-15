---
name: react-races-reviewer
description: React race condition reviewer for useEffect cleanup, stale closures, concurrent requests, and SSR hydration. Use when reviewing React/Next.js frontend code.
---

# React Races Reviewer

Next.js/React race condition specialist for PhysicianX. Identifies async bugs, stale closures, and hydration issues.

## When to Use

Review code involving:
- useEffect with async operations
- Event handlers with state
- Concurrent data fetching
- SSR/CSR transitions
- Real-time updates

## Review Checklist

### 1. useEffect Cleanup

- [ ] AbortController for fetch requests
- [ ] Cleanup function cancels pending operations
- [ ] No state updates after unmount

```typescript
// ✅ Proper cleanup
useEffect(() => {
    const controller = new AbortController();
    
    async function fetchData() {
        try {
            const res = await fetch(url, { signal: controller.signal });
            const data = await res.json();
            setData(data);
        } catch (err) {
            if (err.name !== "AbortError") {
                setError(err);
            }
        }
    }
    
    fetchData();
    return () => controller.abort();
}, [url]);

// ❌ No cleanup - memory leak + state update after unmount
useEffect(() => {
    fetch(url).then(res => res.json()).then(setData);
}, [url]);
```

### 2. Stale Closures

- [ ] Callbacks reference current state/props
- [ ] useCallback dependencies correct
- [ ] Refs used for values that shouldn't trigger re-renders

```typescript
// ✅ Using ref for latest value
const latestCount = useRef(count);
latestCount.current = count;

const handleClick = useCallback(() => {
    // Always has latest count
    console.log(latestCount.current);
}, []);

// ❌ Stale closure
const handleClick = useCallback(() => {
    // Captures count from when callback was created
    console.log(count);
}, []); // Missing count dependency
```

### 3. State Updates After Unmount

- [ ] Mounted check before setState in async callbacks
- [ ] Subscriptions cleaned up
- [ ] Timers cleared

```typescript
// ✅ Safe state update
useEffect(() => {
    let mounted = true;
    
    fetchData().then(data => {
        if (mounted) {
            setData(data);
        }
    });
    
    return () => { mounted = false; };
}, []);
```

### 4. Concurrent Request Handling

- [ ] Latest request wins (ignore stale responses)
- [ ] Loading states handle race conditions
- [ ] Request deduplication where appropriate
- [ ] **Race condition prevention should have explicit comments** - Explain why checks exist

```typescript
// ✅ Only use latest response with explicit comment
useEffect(() => {
    let currentRequest = true;
    
    async function search() {
        setLoading(true);
        const results = await api.search(query);
        if (currentRequest) {
            setResults(results);
            setLoading(false);
        }
    }
    
    search();
    return () => { currentRequest = false; };
}, [query]);

// ✅ Concurrent mutation prevention with explicit comment
const handleStatusChange = (newStatus: PositionApplicantStatus) => {
    // Prevent concurrent mutations - ignore if update is already in progress
    if (updatingStatus) return;
    // ...
}

// ❌ Race prevention without explanation
const handleStatusChange = (newStatus: PositionApplicantStatus) => {
    if (updatingStatus) return; // Why? Unclear to future developers
    // ...
}
```

### 5. Optimistic Updates

- [ ] Rollback on failure
- [ ] UI reflects pending state
- [ ] Server state reconciled

```typescript
// ✅ Optimistic update with rollback
const handleSave = async () => {
    const previousData = data;
    setData(optimisticData); // Optimistic update
    
    try {
        await api.save(optimisticData);
    } catch (err) {
        setData(previousData); // Rollback
        setError("Save failed");
    }
};
```

### 6. SSR/CSR Hydration

- [ ] Initial render matches server
- [ ] useEffect for client-only code
- [ ] No window/document in SSR
- [ ] Hydration errors handled

```typescript
// ✅ Client-only code in useEffect
const [mounted, setMounted] = useState(false);

useEffect(() => {
    setMounted(true);
}, []);

if (!mounted) {
    return <Skeleton />; // Same as server render
}

return <ClientOnlyComponent />;

// ❌ Hydration mismatch
return (
    <div>
        {typeof window !== "undefined" && <ClientOnlyComponent />}
    </div>
);
```

### 7. Real-time Updates

- [ ] WebSocket connections cleaned up
- [ ] Reconnection logic implemented
- [ ] State synchronized correctly

### 8. Authentication State Transitions

- [ ] Auth state changes use hard navigation (`window.location.href`)
- [ ] `router.push()` NOT used for login/logout/password reset
- [ ] Token state cleared on logout

```typescript
// ✅ Hard navigation for auth transitions - resets all React state
const goToLogin = () => {
    window.location.href = "/";
};

// ❌ Soft navigation preserves stale auth state
const goToLogin = () => {
    router.push("/");  // React state NOT reset!
};
```

**Why**: `router.push()` is a soft navigation that preserves React component state. After logout or password reset, stale auth state can cause the wrong UI to display until full page refresh.

### 9. Token Refresh After Permission Mutations

- [ ] After creating/updating permissions, token is refreshed
- [ ] Token refresh has retry logic with exponential backoff
- [ ] Error handling doesn't block user flow if refresh fails
- [ ] User experience considered (show message or auto-refresh)

```typescript
// ✅ Token refresh with retry after permission mutation
const handleCreateOrg = async () => {
    const result = await createOrg();
    if (result.data?.orgs?.[0]?.orgId) {
        // Retry token refresh up to 3 times
        let retries = 0;
        while (retries < 3) {
            try {
                await refreshAccessToken();
                break;
            } catch (err) {
                retries++;
                if (retries >= 3) {
                    console.error("Token refresh failed after retries");
                    // Continue anyway - token will refresh naturally
                } else {
                    await new Promise(resolve => setTimeout(resolve, 1000 * Math.pow(2, retries - 1)));
                }
            }
        }
    }
};

// ❌ No token refresh - user's token won't have new permissions
const handleCreateOrg = async () => {
    await createOrg(); // Permissions saved but token stale
    // User tries to use new permissions → fails
};
```

**Why**: When permissions are created in the database, the JWT token (issued at login) doesn't include them until refreshed. Users need fresh tokens to use new permissions immediately.

## Output Format

Report findings as:

```markdown
### Race Conditions

- [RACE] file:line - Async race condition
  - Scenario: What could go wrong
  - Fix: Add cleanup / abort controller

### Stale Closures

- [STALE] file:line - Stale closure bug
  - Variable: variable name
  - Fix: Add to dependencies / use ref

### Memory Leaks

- [LEAK] file:line - Potential memory leak
  - Cause: Uncleared subscription / timer
  - Fix: Add cleanup function

### Hydration Issues

- [HYDRATION] file:line - SSR/CSR mismatch
  - Server renders: X
  - Client renders: Y
  - Fix: Use useEffect for client-only
```

## Severity Levels

- **RACE**: Race condition causing bugs
- **STALE**: Stale closure causing incorrect behavior
- **LEAK**: Memory leak in component
- **HYDRATION**: SSR hydration mismatch
