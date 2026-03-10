# Issue #12919 へのコメント案（両バグ統合版）

以下を https://github.com/obsproject/obs-studio/issues/12919 にコメントする。

---

I've been hitting this exact issue in my project that automates OBS via WebSocket. I used Claude Code to investigate the source code and found two related problems with minimal fixes for both. I'd appreciate feedback before submitting a PR.

## Summary

| | Layer | File | Changes | Description |
|---|-------|------|---------|-------------|
| Problem 1 | libobs | `obs-source.c` | 2 changes (+5 lines, 1 condition) | Release source name immediately on remove |
| Problem 2 | frontend | `AudioMixer.cpp` | 3 changes (+6 lines) | Add `obs_source_removed()` guards |

5 changes total across 2 files. All changes use existing APIs (`obs_context_data_remove_name`, `obs_source_removed`).

I built OBS 32.1.0 from source on Windows with these changes applied, replaced `obs.dll` and `obs64.exe` in an installed OBS 32.0.4, and verified both fixes work correctly (source names can be reused immediately after remove, and no ghost entries appear in the audio mixer).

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

### Proposed fix (2 changes in `obs-source.c`)

**Change 1: `obs_source_remove()` — release name immediately**

```diff
             if (source->canvas)
                 obs_canvas_remove_source(s);
+
+            /* Remove name from public sources immediately so
+             * the name can be reused even while references to
+             * this source still exist. */
+            if (!s->context.private && !requires_canvas(s))
+                obs_context_data_remove_name(
+                    &s->context,
+                    &obs->data.sources_mutex,
+                    &obs->data.public_sources);
+
             obs_source_release(s);
```

**Change 2: `obs_source_destroy()` — prevent double hash removal**

```diff
-    if (!source->context.private) {
+    if (!source->context.private && !source->removed) {
+        /* Name was not yet removed by obs_source_remove(),
+         * so remove it now during destruction. */
```

The guard is needed because `HASH_DELETE` on an already-removed entry is undefined behavior in uthash. It also correctly handles the case where `obs_source_destroy()` is called without a prior `obs_source_remove()` (e.g. during OBS shutdown).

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

### Proposed fix (3 changes in `AudioMixer.cpp`)

**Change 3: `addSource()` — main guard**

```diff
 void AudioMixer::addSource(QString uuid)
 {
+    OBSSourceAutoRelease source = obs_get_source_by_uuid(uuid.toUtf8().constData());
+    if (!source || obs_source_removed(source))
+        return;
+
     addControlForUuid(uuid);
     updatePreviewSources();
     updateGlobalSources();
 }
```

**Change 4: `obsSourceAudioActivated()` — early filter at signal handler**

```diff
-    if (flags & OBS_SOURCE_AUDIO && audioActive) {
+    if (flags & OBS_SOURCE_AUDIO && audioActive && !obs_source_removed(source)) {
```

**Change 5: `reloadVolumeControls()` — defensive filter during enumeration**

```diff
     if ((flags & OBS_SOURCE_AUDIO) == 0) {
         return true;
     }
+
+    if (obs_source_removed(source)) {
+        return true;
+    }
```

This follows the existing `obs_source_removed()` check pattern used in `SourceTreeModel.cpp`, `OBSBasic_Scenes.cpp`, `obs-audio.c`, etc.

---

Both fixes are independent — Problem 1 is about name hash cleanup, Problem 2 is about Qt event ordering. I built OBS 32.1.0 from source with both fixes, replaced `obs.dll` + `obs64.exe` in an installed OBS 32.0.4, and confirmed both issues are resolved.

Happy to submit a PR if this approach looks reasonable.
