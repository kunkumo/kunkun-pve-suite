# Windows Internals Engineering Deep-Dive

Building a pure-Go, zero-CGO Windows desktop runtime (`kk-vm` + `kcontrol`) exposes subtle Win32, COM/OLE, and Go runtime interactions rarely documented in textbooks. Below are real production issues solved in this suite.

---

## 1. Pure-Go Win32 COM `IDataObject` & `IStream` Engineering

<div align="center">
  <img src="../assets/demo-virtual-clipboard.gif" alt="Win32 COM Virtual File Clipboard Demo" width="840" />
</div>

Instead of writing C++ shell extensions, `kk-vm` constructs native COM vtables in Go using `CoTaskMemAlloc` native headers mapped to Go objects via an atomic registry so the Windows clipboard never holds a raw Go heap pointer.

### Pitfall A · MS x64 COM ABI: 32-Bit `ULONG` in 64-Bit `uintptr`
In Windows x64, `ISequentialStream::Read(void *pv, ULONG cb, ULONG *pcbRead)` passes `cb` as a **32-bit `ULONG` in `R8D`**. The calling convention does not guarantee zero-extension of the upper 32 bits of `R8`.
- **Failure mode**: Go `syscall.NewCallback` receives `count uintptr` (full 64-bit `R8`). Garbage bits in the upper 32 bits either trip bounds checks (`STG_E_INVALIDPOINTER`) or construct an oversized `unsafe.Slice`.
- **Fix**: Immediately truncate `cb := uint32(count)` and validate `this == 0 || dest == 0` before checking `cb == 0`.

### Pitfall B · High-IL Process Exposing OLE Clipboard to Medium-IL `explorer.exe`
`kk-vm` runs elevated (High Integrity Level) to manage Wintun/TUN adapters, whereas Windows Explorer runs at Medium Integrity Level.
- **Failure mode**: Without explicit COM security initialization, cross-process ORPC calls from Medium-IL `explorer.exe` into a High-IL process's `IDataObject` can be rejected with `0x80070005 (E_ACCESSDENIED)`, and UIPI blocks clipboard rendering messages.
- **Fix**:
  1. Call `CoInitializeSecurity` once prior to `OleInitialize` with an SDDL granting Interactive Users / Authenticated Users access at Medium mandatory level (`S:(ML;;NW;;;ME)`).
  2. Call `ChangeWindowMessageFilterEx` on the hidden clipboard owner window to allow `WM_RENDERFORMAT`, `WM_RENDERALLFORMATS`, and `WM_DESTROYCLIPBOARD`.

### Pitfall C · STA Message Pump Starvation
- **Failure mode**: Calling `PeekMessageW` only once per `MsgWaitForMultipleObjectsEx` wakeup leaves bursts of OLE RPC messages stranded in the STA thread queue.
- **Fix**: Always drain the message queue in a loop (`for PeekMessageW(..., PM_REMOVE) != 0 { TranslateMessage; DispatchMessageW }`) on a `runtime.LockOSThread()`-pinned STA goroutine.

### Pitfall D · Explorer Prompt Pauses & Large-File `Seek` Stalls
- When Explorer pops a "Replace or Skip Files" dialog for >15 seconds, the underlying HTTP stream times out. Permanently latching `readErr` breaks the paste. Supporting transparent `Range` reconnect on clean zero-byte read failures allows Explorer to resume seamlessly.
- When Windows Shell or AV inspects a `.zip` or signed `.exe`, it reads the first 4 KB and then seeks to the end of the file. Discarding gigabytes via `io.CopyN(io.Discard, ...)` freezes Explorer; closing and re-opening with an HTTP `Range` header whenever `skip > 64 KiB` makes tail seeks instantaneous.

---

## 2. Go `http.ServeContent` vs Custom `ResponseWriter` Wrapping

When tracking active ticket downloads (`t.reading++`) with a wrapper around `http.ResponseWriter`:
- **Trap 1**: In Go's `net/http/fs.go`, `http.ServeContent` skips calling `w.WriteHeader(200)` on normal `200 OK` full-file transfers.
- **Trap 2**: Implementing `ReadFrom(io.Reader)` by forwarding directly to `io.Copy(w.ResponseWriter, r)` unwraps the custom writer before headers are written — causing `WriteHeader` hooks to never fire and active reader leases to expire mid-transfer.
- **Trap 3**: Calling `markStart()` unconditionally in `Write()` will falsely extend ticket TTL on `416 Range Not Satisfiable` error bodies.
- **Fix**: Use a pointer wrapper (`*clipDownloadWriter`) storing `status int` + `sync.Once`, triggering `markStart()` in `WriteHeader`, `Write`, and `ReadFrom` **only** when `status == 0 || status == 200 || status == 206`.

---

## 3. TUN / Fake-IP Self-Lock Prevention

When a guest agent both hosts a TUN proxy (`auto-route: true`, `dns-hijack: any:53`, `fake-ip: 198.18.0.1/16`) and fetches remote subscription URLs:
- Setting `http.Transport{Proxy: nil}` only ignores `HTTP_PROXY` env vars; it does **not** bypass kernel-level TUN routing or DNS hijacking.
- If the active outbound is broken or empty, DNS returns a `198.18.x.x` Fake-IP and the agent's own subscription fetch deadlocks inside its own TUN interface.
- **Fix**:
  1. Add `exclude-process-name: ["kk-vm.exe"]` and private/LAN `route-exclude-address` CIDRs in TUN configuration.
  2. Resolve subscription hostnames with a direct public-DNS `DialContext` that rejects `198.18.0.0/15` Fake-IPs.

---

## 4. Reparse Points & OneDrive Desktop Compatibility

Checking only `FILE_ATTRIBUTE_REPARSE_POINT` blocks all files on OneDrive-synced Windows desktops (`IO_REPARSE_TAG_CLOUD*`). Querying `WIN32_FIND_DATA.Reserved0` and filtering strictly for `IO_REPARSE_TAG_SYMLINK (0xA000000C)` and `IO_REPARSE_TAG_MOUNT_POINT (0xA0000003)` preserves symlink traversal security while allowing seamless paste of cloud-synced files.
