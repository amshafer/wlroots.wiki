# Dynamic Display Muxing Compositor Support

This document is a collection of some basic information and questions that we have started to see from compositor development teams. It provides an overview on what compositor support might look like and the different stages of its progression.

This also goes by the name Advanced Nvidia Optimus.

## What is the API compositors should use for muxing?

The current inclination is we will stick with a bad sysfs 
interface while we make prototypes and add vga switcheroo support in our 
kernel modules

## What kind of multi-GPU support does the compositor need?

The short answer is:
  - Have graphics contexts created on all GPUs in the system
  - support direct scan out on secondary GPUs (from different vendors)
  - Have a way to blit a buffer that was imported on one GPU to another
  - Support linux_dmabuf protocol version 4, particularly per-surface feedback
  - Support flipping the mux (i.e. sysfs until we make a better kernel API)

There is a very large overlap between dynamic display muxing and dynamic direct scanout in multi-GPU. The compositor has to be able to handle negotiation between a client to promote them to using scanout modifiers and back down to linear modifiers. This is also needed for presentation on external displays on optimus laptops.

Once that is working you should be able to prototype the mux switching using the sysfs interface for vgs_switcheroo. Plan is to create a better API once things are prototyped enough to work.

## What is the overall flow and interactions during muxing?
The control flow (in wlroots terms) is:
```
- app goes fullscreen
- sway set_fullscreen sets surface feedback to have dGPU scanout tranche
- app reallocs to use scanout mods
- sway calls wlr_output_attach_buffer with the buffers surface
- sway calls wlr_output_commit, which calls impl->commit(), ending up in
  drm_connector_commit
- this winds down to drm_connector_set_pending_fb getting called to do scanout
  of some buffer
- try to import the buffer
  - if it imports then scanout can happen
  - if not, then do the existing cross-gpu copy strategy
- <control continues as scanout happens>
- something happens to make us no longer want to scanout on dGPU (unfullscreen
  or alt-tab)
- compositor sets surface feedback to not have dGPU scanout tranches
- compositor calls wlr_surface_get_texture to get primary surface, triggering
  texture set to do fallback copy
- compositor composites on iGPU with this copy
- (At this point if the app continues to submit dGPU buffers with unsupported
  tranches they know that it is incorrect)
```

## What does the fallback path look like for rendered composition when an app is using dGPU scanout modifiers?

The fallback path has its own commit in this repo. In the dGPU graphics context, we will blit the scanout compatible buffer into a new linear-layout texture. This linear texture can then be imported in the primary GPU to be used for rendered composition


