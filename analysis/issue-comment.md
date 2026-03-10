# Issue #12919 へのコメント案（両バグ統合版）

以下を https://github.com/obsproject/obs-studio/issues/12919 にコメントする。

---

I've been hitting this exact issue in my project that automates OBS via WebSocket. After some investigation, I found two related problems and have minimal fixes for both. I'd appreciate feedback before submitting a PR.

## Problem 1: Source name not released on remove (libobs)

When `obs_source_remove()` is called (triggered by WebSocket `RemoveInput`), the source's name is **not** removed from the `public_sources` hash table. Only the `removed` flag is set:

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

The name is only removed from the hash table later in `obs_source_destroy()`, which runs when the reference count drops to zero. If any references still exist (e.g. scene items being cleaned up), the name remains registered and creating a new source with the same name fails.

Note that **canvas sources don't have this problem** because `obs_canvas_remove_source()` is already called in `obs_source_remove()`, which removes their name immediately.

### Proposed fix

1. Call `obs_context_data_remove_name()` in `obs_source_remove()` for non-canvas, non-private sources, immediately after setting `removed = true`.
2. Add `!source->removed` guard in `obs_source_destroy()` to prevent double `HASH_DELETE` (undefined behavior in uthash).

## Problem 2: Audio mixer ghost entries (frontend)

Even after `obs_source_remove()` fires the `source_remove` signal and the mixer's `removeSource()` slot removes the widget, the audio thread can still fire `source_audio_activate` on the removed source. `AudioMixer::obsSourceAudioActivated()` uses `Qt::QueuedConnection`, so the `addSource()` slot may execute **after** `removeSource()`, re-adding a ghost widget:

```
Audio thread                    Qt main thread
────────────                    ──────────────
obs_source_remove()
  → source_remove signal
  → removeSource() queued
                                removeSource() runs → widget deleted
obs_source_set_audio_active()
  → source_audio_activate
  → addSource() queued
                                addSource() runs → ghost re-added!
```

`obs_source_set_audio_active()` does not check `source->removed` before firing the signal. And `AudioMixer::addSource()` / `addControlForUuid()` does not check `obs_source_removed()` before creating the widget.

### Proposed fix

Add `obs_source_removed()` checks at three points in `AudioMixer.cpp`:

1. **`addSource()`** — main guard, return early if source is removed
2. **`obsSourceAudioActivated()`** — early filter before queuing to the main thread
3. **`reloadVolumeControls()`** — defensive filter during source enumeration (as `obs_enum_sources()` does not skip removed sources)

This follows the existing pattern used in `SourceTreeModel.cpp`, `OBSBasic_Scenes.cpp`, `obs-audio.c`, etc.

---

Both fixes are independent — Problem 1 is about name hash cleanup, Problem 2 is about Qt event ordering. I have verified both on Windows (32.0.4 with patched obs.dll + obs64.exe from 32.1.0 build).

Happy to submit a PR if this approach looks reasonable.
