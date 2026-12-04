# Pinwheel changes

Vendored from iced_wgpu 0.14.0. The WASM compositor requests compute-capable limits when the selected adapter is browser WebGPU. It retains the downlevel request for WebGL 2 and for WebGPU devices that reject the compute-capable request. The node canvas selects its render path using the limits of the device Iced actually created.
