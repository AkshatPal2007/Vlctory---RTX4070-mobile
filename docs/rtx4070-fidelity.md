# RTX 4070 Laptop rendering investigation

The target on the 8 GiB RTX 4070 Laptop is native 1920×1080 at 30 real frames per second, with material shading, lighting and texture coverage matching the Xbox original. That gives the entire frame 33.3 ms. The comparison checkpoint is `99c2c7c`. It includes the thread-private color and depth descriptors. The lower-resolution comparisons use the Quality profile with 1080p output.

The Series X profile below reached gameplay with six 1920×1080 geometry buffers and a matching depth buffer. Its final composition is 3840×2160. Launch it from the repository in PowerShell.

```powershell
.\scripts\play-X-1080p.ps1 -Exe 'C:\path\to\game_scarlett_master.exe'
```

## Texture publication

The background D3D12 copy queue used to report success when it had staged any mip. The SRV could then expose uninitialized mips or array slices. The draw-side heap pass could also schedule a descriptor flip based on CPU staging validity before the copy queue had finished. The worker now submits only complete snapshots and publishes their views after the copy fence. Incomplete snapshots return to the regular sparse upload path. Direct upload waits now observe the pending state even during the interval before a worker job has been registered.

The RTX 4070 test covers a BC7 resource with a mapped mip tail and a missing top level. It checks that the worker retains the valid staged data and leaves the view unpublished. The companion test reads back a completed upload and compares its BC7 blocks against the console layout. The diagnostics build passed 387 GPU tests, with 34 ignored.

## Deferred lighting and shader audit

In the reference 720p prison capture, the geometry passes populated color and depth. The command trace identifies pixel shader `43e24028d4a1faef` among the writers of the six 1280×720 color targets. A later 160×90×1 dispatch of `11bbed94ee7a3243` read the 1280×720 depth surface (format 19) and a two-channel float surface (format 34), then wrote a format 42 UAV. Format 42 is `R32_UINT`, so its PNG alone cannot establish a lighting error. The diagnostic log also records the packed words. The capture has separate half-float scene color and final composition. These end-of-frame snapshots cannot identify the first bad reflection or shadow pass.

The local shader archive contained all three requested hashes. With host waves forced to 32, the translator rejected each:

| Hash | Group threads | Translation blocker |
| --- | ---: | --- |
| `02384a60fda6f2d0` | 128 | Shared-memory reads and writes in one divergent region, lane-mask arithmetic, lane counting, and lane reads |
| `5dc3b25986622949` | 64 | Shared-memory reads and writes in one divergent region and cross-lane reads |
| `6f225b641c5b0708` | 64 | Shared-memory reads and writes in one divergent region and cross-lane reads |

The local renderer already creates the reflection-tiling pipeline `2cc4c197ee29e291`. Pipeline creation alone gives no evidence that its output matches Xbox. The [upstream flag-region rule](https://github.com/avatarmanz/VIctory-7900XTX/pull/4) covers restricted shared-memory patterns. The [counted-dispatch change](https://github.com/avatarmanz/VIctory-7900XTX/pull/66) addresses a separate problem with inactive threads in a partially filled group.

The launcher still uses the inherited indirect-light stand-in and SDR presentation. Native BVH construction, traced shadows and indirect light remain unverified. The title's temporal inputs also need a comparison against Xbox output before changing reconstruction or integrating DLSS. [Upstream ray-tracing implementation notes](https://github.com/fxceless/victory-fork/blob/main/docs/fork-ray-tracing.md)

## Reference measurements

The `99c2c7c` warm 720p capture contains a 214-frame window with 2,456 draws per title frame. The median was 130.7 ms, p95 was 208.6 ms, and p99 was 245.6 ms. DXGI reported an occluded window during automated capture, so these are renderer timings. The diner and prison captures at that checkpoint show dark interiors and harsh highlights. The intermittent rainbow face was absent from that run.

The new cold run captured missing facial surfaces in the diner at frame 1648, during a window with pipeline compilation timeouts. An earlier cold run of `8a9f1c4` shows missing facial surfaces in the same cutscene. The capture establishes the symptom and its timing. It does not identify the first producer that supplied an incorrect value, and the upload fix does not resolve it end to end.

The new run captured the transition into the prison and the yard through the cell window. At frame 1724, the 1280×720 material buffer (format 27), 1280×720 depth buffer (format 19), and half-float scene color (format 10) were populated. The excessive contrast remains visible in the lit buffer. This comparison leaves reflection resolve, shadow accuracy, and the outdoor gameplay path open.

In that frame, recorded operation 3299 dispatches compute shader `df11dcd012cd7382` in 160×90×1 groups. It binds depth at `s0+88` and `s1+32`, RG16 float at `s1+80`, and HDR scene color at `s1+56`. Its `s1+136` UAV is the 1280×720 RGBA16 float texture shown in capture 167. The end-of-frame previews of the input and the output both show a dark cell interior. The outdoor highlight is brighter in the final image. The input resource has multiple writers during the frame, so its final capture cannot reconstruct its contents at operation 3299.

### Warm-cache gameplay after the upload fix

The following 30-second intervals came from the same diner sequence on `d1d5b17`, with the Quality launcher and 1080p output. The 480p retry uses the warmed cache after an interrupted startup. Frame counts and draws differ across intervals. FPS is the reciprocal of the mean title frame time. RAM is peak process working set, and VRAM is sampled adapter-wide usage for the run.

| Internal | Frames | Draws/frame | Mean ms | Median ms | p95 ms | p99 ms | Title FPS | RAM MiB | Adapter MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 720p | 192 | 2,915 | 151.2 | 141.8 | 235.9 | 357.8 | 6.6 | 22,155 | 6,272 |
| 540p | 218 | 2,701 | 133.3 | 131.3 | 191.2 | 254.6 | 7.5 | 21,560 | 6,383 |
| 480p | 151 | 2,848 | 192.9 | 170.7 | 302.8 | 394.1 | 5.2 | 23,062 | 6,407 |

All three warm runs captured a populated 3D diner and character faces. The 720p cold capture shows missing facial surfaces. Frame 1664 alone contains 552 operations recorded as dropped while their pipelines were being built. The diagnostic at that checkpoint omitted the pipeline identity for these drops. The 720p cold run peaked at 22,312 MiB of process working set and 6,484 MiB of adapter memory.

Matching the camera on the waitress reproduced a second failure with a warm cache. The 540p capture at frame 2326 shows bright green spots across her face. The 480p retry at frame 2062 shows multicolored speckles. The reference warm 720p frame 1794 shows recognizable facial shading at the same angle. Consequently the missing geometry and the intermittent colored skin require separate validation. Higher FPS and the presence of a face are insufficient to score that shot as correct.

### Indirect graphics and pipeline diagnostics

An indirect graphics command previously checked the pipeline for the title's declared formats before checking the host variant for the bound render targets. That could drop an indirect draw when the base pipeline was unavailable even if the appropriate variant was ready. The command now selects the bound-format pipeline from the start, including for its diagnostic PSO identity. Compute dispatches retain their compute pipeline. The earlier cold 720p run did not log a target-format variant, so this change cannot explain that capture's missing faces.

The diagnostic build now records each pipeline-related drop with its command-list address and available guest shader stages and hashes. The frame totals still group by reason. The configured shader skip set is matched once at pipeline creation instead of scanning every excluded shader at each draw and dispatch. The excluded shader list is identical in both builds.

On `0403592`, cold 720p frame 1731 recorded 1,527 operations dropped while 279 distinct shader combinations were being compiled. The captured frame was dark. The prison yard became visible in a later frame. The cold run overlapped compilation of the test executable, which makes its timings unsuitable as a benchmark. Comparing its dropped pipeline hashes with warm traces identifies two affected paths:

| Mesh and pixel shaders | Cold drops in frame 1731 | Target observed on a successful warm draw |
| --- | ---: | --- |
| `374cff5e94fee812`, `81f23cdc52f59a69` | 58 | Six 1280×720 color targets and scene depth |
| `9f1f95875944d82a`, `f710ed8f1038035e` | 117 | Depth-only draws into format 53 views |

The standard test profile passed all 387 active GPU-crate tests, with 34 ignored. The optimized diagnostic test profile passed 386. Its timeline test recorded the waits but failed its stack-symbol name assertion, including in an isolated retry. That same test passed with the standard test profile.

## 1080p and the supplied Xbox reference

Two Series S runs at scale 1 stopped during title initialization at the same breakpoint, `0x80000003` at title RVA `0x2219650`. One run captured frames and one had capture disabled. The crash context reported game frame zero. Its tile heap reported 177 MiB used out of 3,977 MiB. The breakpoint does not establish which allocation or invariant failed. Neither run produced a gameplay frame-time sample.

On Series X at scale 0.5, the command trace at frame 1684 confirmed six 1920×1080 color targets and matching depth. The presentation plane was 3840×2160. Two consecutive 30-second windows on the RTX 4070 Laptop measured:

| Title frames | Draws/frame | Mean ms | Median ms | p95 ms | p99 ms | Title FPS |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 165 | 3,247 | 176.0 | 159.5 | 308.4 | 399.3 | 5.7 |
| 131 | 3,484 | 224.5 | 193.5 | 422.1 | 930.7 | 4.5 |

These intervals include diagnostic capture. The run peaked at 25,438 MiB of process working set and 7,829 MiB of adapter-wide GPU memory. In one diner sample the runtime attributed 73.5 ms to preparation, 66.3 ms to GPU execution and 32.6 ms to readback (59.5 MB per frame). The GPU time alone exceeded the 33.3 ms total budget. Lowering one of these costs alone cannot establish stable 30 FPS.

A separate run advertised a 1920×1080 display mode to the title. The title still submitted 3840×2160 presentation planes. Its six scene targets and depth at frame 2144 remained 1920×1080. This display setting does not reduce the Series X composition resolution.

The local comparison sheet pairs supplied video screenshots with the same subjects in this run. The window shot (frame 1964) puts orange light across a larger area of the hair than the reference's narrow rim. The diner shot (frame 1700) has bright reflections on the apron and floor that are absent or much weaker in the reference. The storefront (frame 1756) has softer signage with stronger color fringes. Camera pose, animation time, depth of field and video compression differ. These comparisons establish visible discrepancies, without isolating an erroneous shader or quantifying absolute color error. The supplied side-on bunk shot has no matching camera position in this run.
