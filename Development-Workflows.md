# Workflows

What happens, step by step, when a workspace is opened or created, a project is opened, a render runs or is cancelled, templates are generated, and canvas profiles are managed. Moved word for word from the repository's former `docs/SPECIFICATION.md`.

<!-- moved from docs/SPECIFICATION.md, lines 1271-1402 -->
## 4. Key Workflows

### 4.1 Open Workspace

```
File → Open Workspace
  → QFileDialog (*.platemaker.json)
  → more than one *.platemaker.json in that folder?  → resolve wizard (keep one, the rest to the
                                                       Recycle Bin), or cancel and keep what is open
  → WorkspaceSerializer::load(path)
  → populate workspace panel (project list)
  → restore open projects from last session (if desired)
```

### 4.2 Create Workspace

```
File → New Workspace                (Save As goes through the same folder check)
  → QFileDialog (choose save location)
  → folder already holds another workspace?  → refused: create a subfolder named after the file,
                                               choose another location, or cancel
  → construct default Workspace (one default OutputProfile "Webtoon Standard")
  → WorkspaceSerializer::save(path)
  → open workspace panel
```

### 4.3 Open / Create Project

```
Workspace panel → double-click project  OR  right-click the list → New
  → Project dock opens (tabbed with the workspace panel), or is raised if already open
  → mergeFileScan() populates tile grid from input directory
  → thumbnails load asynchronously in background
```

### 4.4 Run Pipeline

The pipeline runs on a `RenderWorker` moved to its own `QThread`; it holds **copies** of the inputs,
profiles and output dir, so it never touches the live workspace.  The lib reports progress through a
`Core::ProcessingCallbacks` struct (plain `std::function`s called synchronously on the worker thread);
each callback lambda does one cheap thing — `emit` a Qt signal — which is delivered to the main thread
via a queued connection, so the *reaction* (repainting tiles) happens on the main thread while the
render is never blocked on the UI.

```
Render → Render current project (F5)  (or the project's Render button)
  → startRender(projectIndex):
      project.sanitize(workspace.canvasProfiles())   // refresh statuses (disk + config)
      if up-to-date and no config change → inform user, skip
      confirm if outputs are stale (format/size/canvas changed since last render)
      worker = new RenderWorker(copies…);  worker.moveToThread(thread)
      connect worker → MainWindow:  progress, log,
                                    sliceSaved(index,…)  → setOutputTile(index,…)   // live, positional
                                    inputStatus(path,…)  → setInputTileStatus(path,…) // live, phase 1
      ProcessingPipeline::run(inputs, outProfile, canvasProfiles, canvasProfileIds,
                              outDir, cancel, callbacks, onlySlices?, cacheDir,
                              colourCorrection, stripOverlays)  // static; worker thread
      show progress bar + Stop button
  → onRenderFinished():
      project.applyProcessingResults(records, appliedProfiles, outcome.skippedPages,
                                     workspace.canvasProfiles(), outDir, timestamp)
        // skipped pages are recorded as FileStatus::Skipped, not Processed
      delete orphaned outputs the new config no longer produces
      populate()  + WorkspaceSerializer::save()
```

During phase 1 (strip building) each input's tile turns green as it is appended, cyan **Processed
(no canvas profile)** when it is rendered without a matching profile, or violet **Skipped** when it is
left out (missing / load error); then output tiles stream in per slice.  See *Image Tile* in [[Main window|Development-Main-Window]].

**The two optional steps ride along.** `startRender` copies the project's `colourCorrection` and
`getStripOverlays()` into the worker; both default to empty, so a project using neither renders
byte-identically to one built before they existed. They also need a staleness axis of their own: a grade
tweak or a moved bubble changes no input and no output file, so `Models::processingConfigSignature()` is
compared against the stored `ProjectItem::processingSignature` and a mismatch folds into the
"needs a full re-render" decision, exactly as `outputProfileSignature()` does for format/size changes.
The signature is stamped back after a completed render. Requires **libplatemaker 0.6.0**.

**Render output contract (consumer side — the library's [Render](https://github.com/ShadobaDev/PlateMaker/wiki/Render) page).** `startRender` passes the workspace's
`.platemaker-cache` dir to `run()`, so the pipeline warms each slice's thumbnail from its **in-RAM** pixels
*before* `sliceSaved` fires. The output tile's `getOrGenerate()` is then a **cache hit** that never
re-reads a slice the render is still writing — this closes a Windows read/write race that used to abort
re-renders with *unable to open for write*. Rules the GUI must keep: treat `sliceSaved(path)` as the only
"ready" signal (never read an output before it or during a run that rewrites it); a locked output surfaces
as `ProcessingErrorCode::OutputLocked` and is shown as a short *Render failed — see the action log* status
(the lib does not retry — that policy is ours). Requires **libplatemaker 0.5.0**.

### 4.5 Cancel Pipeline

```
Cancel button
  → cancellationToken.cancel()
  → worker checks token between slices and exits early
  → progress bar resets, partial output kept
```

### 4.6 Generate Templates

```
ManageCanvasProfilesDialog → "Generate Templates" button
  → emits generateTemplatesRequested(selectedProfiles)
  → MainWindow receives signal
  → QFileDialog (choose output directory)
  → for each profile:
        TemplateGenerator::generate(profile, activeOutputProfile, outPath)
  → open output directory in file manager
```

### 4.7 Manage Canvas Profiles (CRUD)

```
Canvas → Manage profiles…
  → ManageCanvasProfilesDialog opens on a COPY of workspace.canvasProfiles()
  → Add / Edit / Delete happen on that copy inside the dialog
  → OK  → WorkspaceEditor(m_workspace).replaceCanvasProfiles(copy)
            // mints ids for new profiles, dedups, carries templateInfo by id
          setDirty(true);  emit workspaceProfilesChanged()   // open projects refresh live
```

The output-profile equivalent is the same through `replaceOutputProfiles()` (which additionally strips
any preset — presets are code-defined and never persisted).  Single-profile edits (edit-active,
double-click) use a copy → mutate → replace of the whole palette, since the palette is private and
cannot be mutated in place.

**Conflict guard** (the library's [Project](https://github.com/ShadobaDev/PlateMaker/wiki/Project) page):  
Linking a canvas profile to a project goes through
`WorkspaceEditor::addCanvasProfileToProject()`, which returns `false` when the profile's canvas W×H
collides with one already linked; the GUI shows an error and does not link it.  The project's
`canvasProfileIds` are private in the model, so a raw bypass of this guard is not possible.

---

**See also:** [[Main window|Development-Main-Window]] · [[Rendering|Manual-Rendering]] · [[Canvas profiles|Manual-Canvas-Profiles]]
