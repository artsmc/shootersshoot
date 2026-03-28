# OBS Plugins & Tools Research

## Key Findings

### Use Off-The-Shelf

| Component | Tool | Why |
|---|---|---|
| OBS remote control | **OBS WebSocket v5** (built-in) | Standard, reliable, port 4455 |
| Phone camera | **DroidCam OBS** (not Larix) | Native OBS plugin, WiFi+USB, independent from audio mixer |
| Lower thirds | **VinciFlow (Smart Lower Thirds)** | JSON data API + WebSocket vendor API, built-in animations |
| Scene automation | **Advanced Scene Switcher** | File-watch triggers, macro chains, no code needed |
| Source management | **Source Dock** (Exeldro) | Quick access to key sources during live |
| File-based data bridge | **OBS Lua scripting** | Timer + file polling for anything plugins can't handle |

### Build Custom

| Component | Why Custom | Approach |
|---|---|---|
| Stripe webhook receiver | No OBS tool handles Stripe | Express.js API |
| Donation data processor | Custom business logic | Express.js service |
| Donation overlay | No overlay service accepts Stripe | Browser source reading JSON/API |
| Admin UI / Control panel | Specific to fundraising workflow | PWA with obs-websocket-js |

### Recommended Data Flow

```
[Stripe] --webhook--> [Express API] --writes--> [JSON files on disk]
                                                       |
                    [OBS Lua script polls files] <------+
                    [VinciFlow polls JSON] <------------+
                    [Browser sources fetch from Express] <--+
                    [Advanced Scene Switcher watches files] <+
                                                       |
                    [obs-websocket-js control panel] ---+--> [OBS WebSocket v5]
```

---

## Detailed Research

### 1. OBS WebSocket v5
- Built into OBS since v28, port **4455**, SHA-256 auth
- Controls: scenes, sources, transitions, streaming, recording, audio, filters, media
- **Windows gotcha:** Firewall may block LAN connections — need to allow OBS through
- **No TLS** — plain `ws://`, not `wss://`
- obs-websocket-js works in both Node.js and browser

### 2. OBS Browser Sources
- Chromium (CEF) embedded browser as a source
- Supports local URLs (`http://localhost:3000`), remote URLs, and `file:///` paths
- Transparent backgrounds supported
- Full WebSocket API support inside browser sources
- **Windows gotcha:** OBS sets browser processes to "Efficiency Mode" — stuttering when OBS loses focus
- Each browser source = separate Chromium process, keep count low

### 3. Advanced Scene Switcher
- Macro system with conditions + actions
- **File/folder watching:** YES — can monitor file content and directories
- Can trigger scene switches, source visibility, media control, external commands
- Supports AND/OR/NOT logic, duration modifiers, parallel execution
- Dock panels for quick macro access
- **Could replace significant Express API orchestration logic**

### 4. Move Transition Plugin
- Animates source position/size changes between scenes
- Requires matching source names between scenes
- Nice for polished transitions but not critical

### 5. VinciFlow (Smart Lower Thirds)
- **JSON data API:** Each lower third has a `parameters_lt_<ID>.json` file
- External apps write JSON → overlay polls and updates DOM
- **WebSocket vendor API** for programmatic control via obs-websocket
- Built-in animations: Slide, Bounce, Fade, Scroll
- Hotkey triggering, auto-show-on-scene-entry, carousel mode
- **This is the key discovery** — handles animated lower thirds with external data input

### 6. Phone Camera Comparison

| Feature | DroidCam OBS | Camo | DistroAV (NDI) | Larix |
|---|---|---|---|---|
| Connection | WiFi + USB | USB only | WiFi (NDI) | WiFi (RTMP/SRT) |
| Latency | Low | Negligible | Low-medium | Medium |
| Setup | Low | Low | Medium | High (needs media server) |
| OBS Integration | Native plugin | Virtual camera | Native plugin | Requires RTMP server |

**Winner: DroidCam OBS** — native plugin, WiFi for flexible placement, USB mixer stays independent

### 7. Streamlabs/StreamElements
- Neither supports Stripe webhooks natively
- Built around their own payment processing + Twitch/YouTube events
- **Tiltify** is closest for charity fundraising but uses its own payment system
- **Verdict:** Build custom overlays

### 8. OBS Lua/Python Scripting
- `obs.timer_add(callback, interval_ms)` for polling files
- Can enumerate, create, modify, show/hide sources
- Can switch scenes, update text sources
- **Cannot** serve HTTP endpoints or handle webhooks
- Pattern: Express writes JSON → Lua polls JSON → updates OBS sources
- **Txt Trigger script** already exists as a reference implementation

### 9. Image Slideshow Source
- Built-in OBS source, cycles images in a folder
- **Directory listing does NOT auto-refresh** — only on startup/property edit
- Workaround: pre-create fixed slots (0.jpg–9.jpg), overwrite them
- For dynamic content, use browser source instead

### 10. obs-websocket-js v5 in PWA
- Works in modern browsers, TypeScript included
- **Mixed content issue:** HTTPS PWA cannot connect to `ws://` — serve PWA from `http://localhost` to avoid this
- No built-in reconnection logic — must handle manually
- No CORS issues (WebSocket bypasses CORS)

### 11. OBS Virtual Camera
- Built-in, outputs scene as webcam for Zoom/Teams
- Only relevant if event involves video conferencing
