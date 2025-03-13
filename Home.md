## References

- https://pbr-book.org/
- `&mut`



## Comparison with other raytracers

|                  |Active project|Non-trivial|Real-time|Fully ray-traced|Hybrid|  GPU|HW RT|Compute| SIMD|  BVH| Mesh|Materials|Denoise| Rust|Crate|     Engine|Notes                        |
|------------------|--------------|-----------|---------|----------------|------|-----|-----|-------|-----|-----|-----|---------|-------|-----|-----|-----------|-----------------------------|
|Kajiya            |      ❌      |        ✅ |      ✅ |             ✅ |   ✅ |  ✅ |  ✅ |    ✅ |  ❌ |   ? |  ✅ |      ✅ |    ✅ |  ✅ |  ❌ |        ❌ |no animations                |
|Cycles            |      ✅      |        ✅ |      ❌ |             ✅ |   ❌ |  ✅ |  ✅ |    ✅ |  ✅ |  ✅ |  ✅ |      ✅ |    ✅ |  ❌ |  N/A| ✅ Blender|                             |
|manta-ray         |      ❌      |        ✅ |      ❌ |             ✅ |   ❌ |  ✅ |  ❌ |    ✅ |  ✅ |  ✅ |  ✅ |      ✅ |    ✅ |  ❌ |  N/A| ✅ Blender|                             |
|luxcore           |      ✅      |        ✅ |      ❌ |              ? |    ? |  ✅ |  ❌ |    ✅ |   ? |   ? |  ✅ |      ✅ |     ? |  ❌ |  N/A| ✅ Blender|                             |
|akari_render      |      ❌      |        ✅ |       ? |              ? |    ? |  ✅ |  ❌ |    ✅ |   ? |   ? |  ✅ |      ✅ |     ? |  ✅ |  ❌ | ✅ Blender|Rebuild blender to install   |
|rustracer         |      ❌      |        ✅ |      ❌ |             ✅ |   ❌ |  ✅ |  ✅ |    ❌ |  ❌ |  ❌ |  ✅ |      ✅ |    ❌ |  ✅ |  ❌ |        ❌ |uses Nix                     |
|RayTracingInVulkan|      ✅      |        ✅ |      ✅ |             ✅ |   ❌ |  ✅ |  ✅ |    ❌ |   ? |  ✅ |  ✅ |  partial|    ❌ |  ❌ |  N/A|        ❌ |                             |
|referencePT       |      ❌      |        ✅ |       ? |              ? |    ? |  ✅ |  ✅ |    ❌ |  ❌ |   ? |  ✅ |      ✅ |     ? |  ❌ |  N/A|        ❌ |                             |
|gbrt              |      ❌      |        ❌ |      ❌ |             ❌ |   ❌ |  ❌ |  ❌ |    ❌ |  ✅ |  ✅ |  ✅ |      ❌ |    ❌ |  ✅ |  ❌ |        ❌ |                             |
|Godot4-RayTracing |      ❌      |        ❌ |      ✅ |             ✅ |   ❌ |  ✅ |  ❌ |    ✅ |  ❌ |  ❌ |  ❌ |  partial|    ❌ |  ❌ |  N/A|   ✅ Godot|                             |
|Raytracing_Godot4 |      ❌      |        ❌ |      ✅ |             ✅ |   ❌ |  ✅ |  ❌ |    ✅ |  ❌ |  ❌ |  ❌ |      ❌ |    ❌ |  ❌ |  N/A|   ✅ Godot|                             |
|bevyray           |      ✅      |        ❌ |      ✅ |             ❌ |   ✅ |  ✅ |  ❌ |    ❌ |  ❌ |  ✅ |  ❌ |  partial|    ❌ |  ✅ |  ❌ |    ✅ Bevy|raytracing in fragment shader|
|hanamaru-renderer |      ❌      |        ❌ |      ❌ |              ? |    ? |  ❌ |  ❌ |    ❌ |   ? |  ✅ |  ✅ |      ✅ |    ✅ |  ✅ |  ❌ |        ❌ |japanese devs                |
|rtwlib            |      ✅      |        ❌ |      ❌ |             ✅ |   ❌ |  ❌ |  ❌ |    ❌ |  ❌ |  ❌ |  ❌ |      ❌ |    ❌ |  ✅ |  ✅ |        ❌ |                             |
|rustic-zen        |      ❌      |        ❌ |      ✅ |              ? |    ? |  ❌ |  ❌ |    ❌ |   ? |   ? |   ? |       ? |     ? |  ✅ |  ✅ |        ❌ |2D                           |
|rustracer         |      ❌      |        ❌ |      ❌ |             ✅ |   ❌ |  ❌ |  ❌ |    ❌ |  ❌ |  ❌ |  ❌ |      ❌ |    ❌ |  ✅ |  ✅ |        ❌ |                             |
|sunray            |      ✅      |        ✅ |      ❌ |             ✅ |   ❌ |  ✅ |  ✅ |    ❌ |  ❌ |  ❌ |  ✅ |      ✅ |    ❌ |  ✅ |  ✅ |    ✅ Bevy|WIP :)                       |
