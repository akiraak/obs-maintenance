# Issue #12919 へのコメント案

以下を https://github.com/obsproject/obs-studio/issues/12919 にコメントする。

---

I've been hitting this exact issue in my project that automates OBS via WebSocket. After some investigation, I believe I've found the root cause in libobs and have a minimal fix. I'd appreciate feedback before submitting a PR.

## Root Cause

When `obs_source_remove()` is called (which is what the WebSocket `RemoveInput` request triggers), the source's name is **not** removed from the `public_sources` hash table. Only the `removed` flag is set:

```c
// libobs/obs-source.c — obs_source_remove()
if (!source->removed) {
    obs_source_t *s = obs_source_get_ref(source);
    if (s) {
        s->removed = true;
        obs_source_dosignal(s, "source_remove", "remove");
        if (source->canvas)
            obs_canvas_remove_source(s);
        obs_source_release(s);
    }
}
```

The name is only removed from the hash table later in `obs_source_destroy()`, which is called when the reference count drops to zero:

```c
// libobs/obs-source.c — obs_source_destroy()
obs_context_data_remove_uuid(&source->context, ...);
if (!source->context.private) {
    if (requires_canvas(source)) {
        obs_canvas_remove_source(source);
    } else {
        obs_context_data_remove_name(&source->context,
            &obs->data.sources_mutex, &obs->data.public_sources);
    }
}
```

The problem is that between `obs_source_remove()` and `obs_source_destroy()`, if any references to the source still exist (e.g. scene items being cleaned up, audio threads finishing processing), the name remains registered. During this window:

- Attempting to create a new source with the same name fails with a duplicate name error
- The source continues to appear in the audio mixer and "Add Existing" list

This is also why this issue became more visible after #12712 — that PR made source cleanup more careful about checking the `removed` flag, which can extend the lifetime of sources that have been "removed" but not yet "destroyed."

Note that **canvas sources don't have this problem** because `obs_canvas_remove_source()` is already called in `obs_source_remove()`, which removes their name from the canvas's hash table immediately.

## Proposed Fix

Two changes to `libobs/obs-source.c`:

**1. Remove the name from `public_sources` immediately in `obs_source_remove()`:**

```c
void obs_source_remove(obs_source_t *source)
{
    if (!obs_source_valid(source, "obs_source_remove"))
        return;

    if (!source->removed) {
        obs_source_t *s = obs_source_get_ref(source);
        if (s) {
            s->removed = true;
            obs_source_dosignal(s, "source_remove", "remove");
            /* Remove from canvas if there is one. */
            if (source->canvas)
                obs_canvas_remove_source(s);

            /* Remove name from public sources immediately so
             * the name can be reused even while references to
             * this source still exist. */
            if (!s->context.private && !requires_canvas(s))
                obs_context_data_remove_name(
                    &s->context,
                    &obs->data.sources_mutex,
                    &obs->data.public_sources);

            obs_source_release(s);
        }
    }
}
```

**2. Add a guard in `obs_source_destroy()` to prevent double removal:**

```diff
- if (!source->context.private) {
+ if (!source->context.private && !source->removed) {
```

This guard is necessary because `HASH_DELETE` on an entry that has already been removed from the hash table is undefined behavior in uthash. It also correctly handles the case where `obs_source_destroy()` is called without `obs_source_remove()` (e.g. during OBS shutdown) — in that case `removed` is `false`, so the name is still removed as before.

## Why This Is Safe

- **Canvas sources**: Unaffected. Their names live in the canvas's own hash table and are already handled by `obs_canvas_remove_source()`.
- **Name lookup**: Code that calls `obs_get_source_by_name()` on a removed source will no longer find it. This is correct — `removed = true` means the source is logically deleted. `obs_scene_add_internal()` already checks the `removed` flag and rejects such sources anyway.
- **Same-thread destroy**: If `obs_source_release()` at the end of `obs_source_remove()` drops the refcount to zero, `obs_source_destroy()` is called immediately. The `!source->removed` guard prevents the double removal.

I'm happy to submit a PR if this approach looks reasonable. Would also appreciate any pointers on things I might be missing.
