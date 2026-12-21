# Log

## 2026-11-11

* **0.11.1**: `CoverageTest` reads the committed stubs instead of `tools/api.json`, so the suite passes on a tree without `tools/` (the published 0.11.0 tree failed CI on it). Suite 62 passed (369 assertions).
* **Pi 5**: `install-debian-trixie.sh` built and installed in 40 s on PHP 8.4.27 ZTS (aarch64); suite 62 passed (362 assertions), 3.0 s. Real hardware: a PHP data callback fed a 440 Hz tone to PulseAudio's HDMI device for 1 s (49,500 frames).

* Bundle created with ext-miniaudio 0.11.0: miniaudio 0.11.26 vendored with stb_vorbis; 924 functions (891 generated, 33 hand-written), 193 classes, 4 interfaces, 391 constants. Callback queue and every custom backend family bound. Suite 62 tests / 362 assertions green on macOS php84 NTS and ZTS. [bindings](api/bindings.md), [generator](architecture/generator.md), [handles](architecture/handles.md), [callbacks](architecture/callbacks.md), [build](runbooks/build.md).
* Upstream defect reproduced 1:1: `ma_audio_buffer_alloc_and_init` copies the data, then `ma_audio_buffer_init_ex` zeroes the struct including the padding over the first bytes of that data.

* **0.12.0** uses Pest 5 and dispatches version tags to APT and Homebrew. Unsigned 32-bit limits stay wide during validation, live size_t fields use native width, and MA_UINT64_MAX maps to -1. PHP 8.6 uses standard offsetof. Cleanup pins handles while releasing callbacks and skips dead queues after fork. Device tests wait for callback delivery without measuring throughput.
