# Hyprhomura Design Handoff

## Project Goal

Develop a compositor-layer remote desktop system for Hyprland in [file:///home/master/dev/hyprhomura](file:///home/master/dev/hyprhomura) that captures per-application Wayland/XWayland surface buffers, window/popup/subsurface topology, and desktop metadata inside Hyprland and forwards them over the internet without full-screen capture.

## Terminology

Use these exact mode names:

- Wayland Native Mode: Linux Wayland client (targeting Arch Linux + Hyprland) that presents each remote application as native local Wayland surfaces (`xdg_toplevel`, `xdg_popup`, `wl_subsurface`). Do not call this "Mode A".
- Pseudo-Desktop Mode: Cross-platform GUI client (targeting Windows and Android) that composites received per-surface buffers and layout metadata into a single client-rendered desktop canvas. Do not call this "Mode B".

## Verified Host Environment

- OS: Linux (Arch)
- Hyprland: `0.57.2` (tag `v0.57.2`, commit `11cbc6c577b84ffb1edf4df3fc5b6128c3ae6947`)
- Libraries: Aquamarine `0.16.0`, Hyprutils `0.14.5`, Hyprgraphics `0.8.0`, Hyprcursor `0.1.14`, Hyprlang `0.6.8`
- Headers: [file:///usr/include/hyprland/src](file:///usr/include/hyprland/src), [file:///usr/include/hyprland/protocols](file:///usr/include/hyprland/protocols), [file:///usr/include/aquamarine](file:///usr/include/aquamarine)
- Installed launchers: `/usr/bin/fuzzel`, `/usr/bin/rofi`
- Runtime tmpfs: `XDG_RUNTIME_DIR=/run/user/1000` (`tmpfs`)

## Settled Decisions

### 1. Initial Scope Boundary

Focus first on compositor-layer capture, network forwarding, and client presentation. Defer the host session daemon features that live outside the Wayland compositor (session D-Bus services such as notifications/tray/MPRIS, and PipeWire audio) to a later phase.

### 2. Host Architecture (Sender)

Split the host side into two processes connected over a local Unix socket:

- `libhyprhomura.so` (in-compositor C++23 Hyprland plugin): hooks window, popup, subsurface, and layer lifecycle; intercepts surface commits and `bufferDamage`; passes `wl_shm` / `dmabuf` file descriptors and sync fences zero-copy via `AF_UNIX` `SOCK_SEQPACKET` + `SCM_RIGHTS`; drives off-screen `wl_surface.frame` callbacks; injects surface-local seat input, `configure` sizes, and IME events on `g_pCompositor->m_wlEventLoop`.
- Host transport/encoder process: waits on GPU sync fences off the compositor thread, encodes surface updates, serves the remote app catalog, and manages internet connections. This keeps network/codec crashes and Hyprland's strict per-commit plugin ABI (`__hyprland_api_get_client_hash()` in [file:///usr/include/hyprland/src/plugins/PluginAPI.hpp](file:///usr/include/hyprland/src/plugins/PluginAPI.hpp)) isolated from heavy dependencies.

### 3. Wayland Native Mode Client Architecture

Implement the Wayland Native Mode receiver as a toolkit-less user-space Wayland client process connecting to `$WAYLAND_DISPLAY`, rather than a GUI toolkit viewer window or a custom in-compositor `IWindowBackend`:

- Creates one local `xdg_toplevel` per exported remote window (preserving remote `app_id` and `title` so local Hyprland tiling and `windowrule`s apply natively), `xdg_popup` with `xdg_positioner` for menus/popups, and `wl_subsurface` for subsurfaces.
- Uses `keyboard-shortcuts-inhibit-unstable-v1` ([file:///usr/include/hyprland/src/protocols/ShortcutsInhibit.hpp](file:///usr/include/hyprland/src/protocols/ShortcutsInhibit.hpp)) for compositor hotkey passthrough, `hyprland-surface-v1` ([file:///usr/include/hyprland/src/protocols/HyprlandSurface.hpp](file:///usr/include/hyprland/src/protocols/HyprlandSurface.hpp)) for opacity/regions, and `xdg-toplevel-tag-v1` ([file:///usr/include/hyprland/src/protocols/XDGTag.hpp](file:///usr/include/hyprland/src/protocols/XDGTag.hpp)) (`CXDGToplevelResource::m_toplevelTag`) so a local sender plugin skips received remote windows during bidirectional sharing.
- Shares its network, surface-tree state, decoder, and input/IME core with the future Pseudo-Desktop Mode client.

### 4. Seamless Remote Application Launching

Support both launching mechanisms in Wayland Native Mode:

1. Ephemeral RAM `.desktop` entries: on connect, write generated `.desktop` files (`Terminal=false`, `Exec=hyprhomura launch ...`) and cached remote icons into `$XDG_RUNTIME_DIR/hyprhomura/` (`tmpfs`), exposed to standard launchers (`fuzzel`, `rofi -show drun`, `wofi`) via `~/.local/share/applications/hyprhomura` symlink or `XDG_DATA_DIRS`. Remove entries automatically on disconnect.
2. Dynamic `--dmenu` picker (`hyprhomura menu`): pipe live items directly to `fuzzel --dmenu` / `rofi -dmenu` over `stdin/stdout` to attach already-running remote Hyprland windows, detach local windows without closing the remote process, launch remote apps, or run arbitrary remote commands.

On the host, track newly launched remote apps back to the requesting client using `CWindow::getEnv()` ([file:///usr/include/hyprland/src/desktop/view/window/Window.hpp](file:///usr/include/hyprland/src/desktop/view/window/Window.hpp)) and `PROTO::activation` (`XDG_ACTIVATION_TOKEN` in [file:///usr/include/hyprland/src/protocols/XDGActivation.hpp](file:///usr/include/hyprland/src/protocols/XDGActivation.hpp)) for single-instance applications, routing them to a client-dedicated workspace when needed.

## Verified Hyprland 0.57.2 Internal Reference

- Compositor & event loop: `g_pCompositor->m_wlDisplay`, `g_pCompositor->m_wlEventLoop` in [file:///usr/include/hyprland/src/Compositor.hpp](file:///usr/include/hyprland/src/Compositor.hpp).
- Window, layer, and input events: `Event::bus()->m_events` in [file:///usr/include/hyprland/src/event/EventBus.hpp](file:///usr/include/hyprland/src/event/EventBus.hpp).
- Unified Wayland + XWayland window interface: `CWindow::backend()` in [file:///usr/include/hyprland/src/desktop/view/window/WindowBackend.hpp](file:///usr/include/hyprland/src/desktop/view/window/WindowBackend.hpp) (XWayland windows also commit to a `CWLSurfaceResource`).
- Views: `CLayerSurface` ([file:///usr/include/hyprland/src/desktop/view/LayerSurface.hpp](file:///usr/include/hyprland/src/desktop/view/LayerSurface.hpp)), `CPopup` ([file:///usr/include/hyprland/src/desktop/view/Popup.hpp](file:///usr/include/hyprland/src/desktop/view/Popup.hpp)), `CSubsurface` ([file:///usr/include/hyprland/src/desktop/view/Subsurface.hpp](file:///usr/include/hyprland/src/desktop/view/Subsurface.hpp)), `CXDGToplevelResource` / `CXDGPopupResource` ([file:///usr/include/hyprland/src/protocols/XDGShell.hpp](file:///usr/include/hyprland/src/protocols/XDGShell.hpp)).
- Surface commits, damage, buffers, and frame pacing: `CWLSurfaceResource` ([file:///usr/include/hyprland/src/protocols/core/Compositor.hpp](file:///usr/include/hyprland/src/protocols/core/Compositor.hpp)), `SSurfaceState` (`buffer`, `bufferDamage`, `acquire` syncobj, `viewport`, `opaque`, `input`) ([file:///usr/include/hyprland/src/protocols/types/SurfaceState.hpp](file:///usr/include/hyprland/src/protocols/types/SurfaceState.hpp)), and `Aquamarine::IBuffer` (`shm()`, `dmabuf()`) ([file:///usr/include/aquamarine/buffer/Buffer.hpp](file:///usr/include/aquamarine/buffer/Buffer.hpp)).
- Seat input, serials, cursor, clipboard, and IME: `g_pSeatManager` ([file:///usr/include/hyprland/src/managers/SeatManager.hpp](file:///usr/include/hyprland/src/managers/SeatManager.hpp)), `PROTO::seat` ([file:///usr/include/hyprland/src/protocols/core/Seat.hpp](file:///usr/include/hyprland/src/protocols/core/Seat.hpp)), `PROTO::textInputV3` ([file:///usr/include/hyprland/src/protocols/TextInputV3.hpp](file:///usr/include/hyprland/src/protocols/TextInputV3.hpp)).
- Custom layout algorithms for client-authoritative window sizing: `HyprlandAPI::addTiledAlgo` and `HyprlandAPI::addFloatingAlgo` in [file:///usr/include/hyprland/src/plugins/PluginAPI.hpp](file:///usr/include/hyprland/src/plugins/PluginAPI.hpp).
- Headless virtual output support (for Pseudo-Desktop Mode): [file:///usr/include/aquamarine/backend/Headless.hpp](file:///usr/include/aquamarine/backend/Headless.hpp).
- Verified pitfall: do not instantiate `CWindow::create(UP<IWindowBackend>)` on a receiver without a real `wl_client`-backed `CWLSurfaceResource`; `IHyprRenderer::renderWindow` and `CSurfacePassElement::getTexBox()` ([file:///usr/include/hyprland/src/render/pass/SurfacePassElement.hpp](file:///usr/include/hyprland/src/render/pass/SurfacePassElement.hpp)) dereference `m_data.surface->m_current.size` unconditionally, and `CSeatManager` / `CSubsurface` / `CTextInputV3` require a `CWLSurfaceResource`. If an in-plugin receiver hook is ever used, connect via `socketpair` + `wl_client_create`.

## Proposed Network & Compression Design (Pending Final Confirmation)

### Transport & Multiplexing

- QUIC over UDP with mTLS 1.3 (`quinn`, 1200-byte max UDP payload for WireGuard/Tailscale compatibility):
  - Control & scene-graph topology: 1 persistent bidirectional reliable stream (highest priority).
  - Discrete input (keys, buttons, modifiers, touch down/up, scroll steps): 1 persistent client-to-host reliable stream (highest priority).
  - Pointer/touch motion: QUIC unreliable datagrams with monotonic sequence numbers.
  - Surface frames: 1 short-lived host-to-client unidirectional stream per committed frame, using a 2-frame per-surface in-flight credit window and `bufferDamage` union coalescing on backpressure.
  - Bulk transfers (clipboard blobs, `.desktop` icons): low-priority unidirectional streams.

### Per-Surface Pixel Compression

Reference open-source designs analyzed:

- `wprs` ([https://github.com/wayland-transpositor/wprs](https://github.com/wayland-transpositor/wprs), Apache-2.0, Rust): SIMD `AoS->SoA` channel transpose + VP8L `subtract_green` + spatial `running_difference` + parallel sharded Zstd (`rkyv` framing).
- `waypipe` ([https://gitlab.freedesktop.org/mstoeckl/waypipe](https://gitlab.freedesktop.org/mstoeckl/waypipe), MIT, C): shadow mirror-buffer temporal diff + LZ4/Zstd, with optional `--video` VAAPI/Vulkan mode.
- `Xpra` ([https://github.com/Xpra-org/xpra](https://github.com/Xpra-org/xpra)): hybrid lossless UI encoding + dynamic video encoding for high-FPS regions + 150 ms lossless auto-refresh when motion stops.
- `FreeRDP` ([https://github.com/FreeRDP/FreeRDP](https://github.com/FreeRDP/FreeRDP)): `RDPEGFX` `64x64` tile classification + `RAIL`.

Recommended staged codec pipeline:

1. Phase 1 (Default lossless RGBA tile pipeline): `64x64` 32-bit RGBA temporal tile diff against previous surface state + SIMD color/spatial filter (`wprs`-style) + Zstd. Preserves 8-bit alpha transparency and 4:4:4 text sharpness without video codec dependencies.
2. Phase 2 (Adaptive high-motion upgrade): per-surface hardware video (`VAAPI` / `Vulkan Video` H.264/HEVC/AV1) triggered on opaque high-FPS or `wp_content_type = VIDEO/GAME` surfaces, paired with a 150 ms lossless tile auto-refresh when motion stops.

## Next Session Agenda

1. Confirm or adjust the proposed QUIC transport and Phase 1 lossless tile-diff + SIMD Zstd compression pipeline.
2. Define Pseudo-Desktop Mode design details (headless output viewport sync, `CLayerSurface` and workspace geometry export, cross-platform GPU renderer such as `wgpu` for Windows/Android, and `CTextInputV3` native IME/soft-keyboard integration).
3. Finalize language/workspace layout (e.g., C++23 `plugin-hyprland` + Rust `proto`/`daemon`/`client-core`/`client-wayland`/`client-compositor`) and write the Phase 1 implementation plan.
