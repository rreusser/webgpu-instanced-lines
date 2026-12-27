# API Reference

## `createGPULines(device, options)`

Creates a new line renderer instance.

```typescript
function createGPULines(device: GPUDevice, options: GPULinesOptions): GPULines
```

### `GPULinesOptions`

```typescript
interface GPULinesOptions {
  // Shader code
  vertexShaderBody: string;   // WGSL code with struct definition and vertex function
  fragmentShaderBody: string; // WGSL code for fragment output (getColor function)
  fragmentEntryPoint?: string; // Name of your own @fragment function (default: call getColor)

  // Pipeline state (WebGPU native types)
  colorTargets: GPUColorTargetState | GPUColorTargetState[];  // Format, blending, write mask
  depthStencil?: GPUDepthStencilState;   // Depth/stencil config (omit to disable)
  multisample?: GPUMultisampleState;     // MSAA config (omit for no multisampling)
  primitive?: Partial<GPUPrimitiveState>; // cullMode, frontFace, etc. (topology is fixed)

  // Line rendering options
  join?: 'bevel' | 'miter' | 'round';    // Join style (default: 'miter')
  cap?: 'round' | 'square' | 'butt';     // Cap style (default: 'square')
  miterLimit?: number;         // Miter limit before bevel fallback (default: 4)
  joinResolution?: number;     // Default triangles for round joins (default: 8)
  capResolution?: number;      // Default triangles for round caps (default: 8)
  maxJoinResolution?: number;  // Max join resolution at runtime (default: 8)
  maxCapResolution?: number;   // Max cap resolution at runtime (default: 8)

  // Shader customization
  vertexFunction?: string;     // Name of vertex function (default: 'getVertex')
  positionField?: string;      // Name of position field (default: 'position')
  widthField?: string;         // Name of width field (default: 'width')
  clampIndices?: boolean;      // Clamp indices to [0, N-1] (default: true)

  drawField?: string;          // Name of a field that turns segments off (default: none)

  // Lines in perspective
  clip?: { near: 0 | 1 };      // Cut segments at the near plane (default: drop them, see below)
  perspectiveWidth?: boolean;  // Divide width by w, as the position is (default: false)

  // Varyings
  screenCoord?: boolean;       // Add a varying that is linear on the screen (default: false)
  interpolation?: Record<string, string>; // How to interpolate varyings, by name
}
```

### `GPULines`

```typescript
interface GPULines {
  getBindGroupLayout(index: number): GPUBindGroupLayout;
  updateUniforms(props: UpdateUniformsProps): void;
  draw(pass: GPURenderPassEncoder, props: DrawProps, bindGroups?: GPUBindGroup[]): void;
  destroy(): void;
}
```

### `DrawProps`

```typescript
interface DrawProps {
  vertexCount: number;              // Number of points in the line
  resolution: [number, number];     // [width, height] of render target in pixels
  miterLimit?: number;              // Override miter limit at runtime
  joinResolution?: number;          // Override join resolution (up to maxJoinResolution)
  capResolution?: number;           // Override cap resolution (up to maxCapResolution)
  skipUniformUpdate?: boolean;      // Skip uniform update (call updateUniforms first)
}
```

## Options

### `join`

Controls how line segments are connected at vertices. Options are `'bevel'`, `'miter'`, and `'round'`.

| `join: 'bevel'` | `join: 'miter'` | `join: 'round'` |
|:---:|:---:|:---:|
| <img src="images/join-bevel.png" width="200"> | <img src="images/join-miter.png" width="200"> | <img src="images/join-round.png" width="200"> |

### `cap`

Controls how line endpoints are rendered. Options are `'round'`, `'square'`, and `'butt'`.

| `cap: 'round'` | `cap: 'square'` | `cap: 'butt'` |
|:---:|:---:|:---:|
| <img src="images/cap-round.png" width="200"> | <img src="images/cap-square.png" width="200"> | <img src="images/cap-butt.png" width="200"> |

### `miterLimit`

When using `join: 'miter'`, this controls when sharp angles fall back to bevel joins. Lower values create more bevels. Higher values allow longer miter points. Default is `4`.

| `miterLimit: 1` | `miterLimit: 4` | `miterLimit: 10` |
|:---:|:---:|:---:|
| <img src="images/miter-1.png" width="200"> | <img src="images/miter-4.png" width="200"> | <img src="images/miter-10.png" width="200"> |

### `joinResolution` and `capResolution`

Control the number of triangles used for round joins and caps. Higher values create smoother curves. Default is `8`. Use `maxJoinResolution` and `maxCapResolution` to set upper bounds for runtime adjustment.

| `joinResolution: 2` | `joinResolution: 4` | `joinResolution: 16` |
|:---:|:---:|:---:|
| <img src="images/res-2.png" width="200"> | <img src="images/res-4.png" width="200"> | <img src="images/res-16.png" width="200"> |

### Performance: Vertices Per Instance

The number of vertices processed per instance depends on the join and cap types. Importantly, `maxJoinResolution` only affects vertex count when using `join: 'round'`, and `maxCapResolution` only affects vertex count when using `cap: 'round'`. Non-round join/cap types use fixed, minimal vertex counts regardless of resolution settings.

The formula is: `verticesPerInstance = 2 × (max(capRes2, joinRes2) + 3)`

Where:
- `joinRes2 = maxJoinResolution × 2` for round joins, or `2` for bevel/miter
- `capRes2 = maxCapResolution × 2` for round caps, `6` for square caps, or `2` for butt caps

| Join Type | Cap Type | Vertices Per Instance |
|-----------|----------|----------------------:|
| bevel | butt | 10 |
| miter | butt | 10 |
| bevel | square | 18 |
| miter | square | 18 |
| bevel | round | 2 × (maxCapResolution × 2 + 3) |
| miter | round | 2 × (maxCapResolution × 2 + 3) |
| round | butt | 2 × (maxJoinResolution × 2 + 3) |
| round | square | 2 × (maxJoinResolution × 2 + 3) |
| round | round | 2 × (max(maxJoinResolution, maxCapResolution) × 2 + 3) |

With the default `maxJoinResolution = 8` and `maxCapResolution = 8`, round geometry uses 38 vertices per instance.

If you don't need round joins or caps, you can set `maxJoinResolution` and `maxCapResolution` to any value without affecting performance. Only round geometry uses the resolution settings to determine vertex count.

### Line Breaks

Insert a point with `w = 0` (or `NaN` for any coordinate) to create a line break. This splits the line into separate segments, each with its own end caps. When using [`clip`](#clip), `w = 0` is a line break only if `z = 0` too.

| Continuous line | With line break (`w: 0`) |
|:---:|:---:|
| <img src="images/continuous.png" width="200"> | <img src="images/with-break.png" width="200"> |

### Closed Loops

To draw a closed loop where the last point connects back to the first, set `clampIndices: false` and use modular arithmetic in your `getVertex` function. This passes raw indices (including -1 and values ≥ N) to your function as `i32`, allowing custom wrapping logic.

```javascript
const gpuLines = createGPULines(device, {
  // ...
  clampIndices: false,  // Pass raw indices for custom wrapping
  cap: 'butt',          // No caps needed for closed loop
  vertexShaderBody: /* wgsl */`
    @group(1) @binding(0) var<storage, read> positions: array<vec4f>;
    const n = 7;  // Number of unique points

    struct Vertex { position: vec4f, width: f32 }

    fn getVertex(index: i32) -> Vertex {  // Note: i32, not u32
      let p = positions[(index % n + n) % n];  // Wrap indices
      return Vertex(vec4f(p.xyz, p.w), 20.0);
    }
  `,
  // ...
});
```

```javascript
// Draw call: pass n + 1 for vertexCount (n segments for n points)
gpuLines.draw(pass, {
  vertexCount: n + 1,
  resolution: [canvas.width, canvas.height]
}, [dataBindGroup]);
```

### Many Closed Loops in One Draw: `drawField`

The method above draws one loop per draw call. To draw many loops with a single one, name an `f32` field of your `Vertex` struct in `drawField`. The segment from a point to the next one is drawn only if the field is greater than zero at that point. Its points are still neighbors of the segments beside it, which are joined to it as though it were drawn.

A loop then takes three extra points and a line break. The first segment and the last are only there to shape the joins:

| Point | `drawField` |
|---|---|
| last point | 0 |
| first point, second point, … last point | 1 |
| first point | 0 |
| second point | 0 |
| line break | 0 |

```wgsl
// drawField: 'visible'
struct Vertex {
  position: vec4f,
  width: f32,
  visible: f32,  // Not passed to getColor
}
```

Open lines may be part of the same draw, with the field set to 1 at each point.

### `clampIndices`

Controls how indices are passed to your `getVertex` function:

| `clampIndices` | Index type | Behavior |
|----------------|------------|----------|
| `true` (default) | `u32` | Indices clamped to [0, N-1]. Out-of-bounds triggers automatic end caps. |
| `false` | `i32` | Raw indices passed (-1, N, etc.). User handles wrapping. No automatic caps from bounds. |

When `clampIndices: false`, you can still trigger caps by returning an invalid position (`w = 0` or `NaN`) from `getVertex`.

## Lines in Perspective

### `clip`

By default, a segment is dropped when either end is outside of the depth range (`-1 <= z/w <= 1`). That works for lines entirely in front of the camera, but a segment that passes the camera disappears entirely, along with the part of it that is in view.

With `clip`, segments are instead cut at the near plane in clip space, before dividing by `w`. `near` is the depth at the near plane:

| `clip` | Near plane | Use with |
|---|---|---|
| `{ near: 0 }` | `z = 0` | the usual depth range, 0 at the near plane and 1 at the far plane |
| `{ near: 1 }` | `z = w` | reversed depth, 1 at the near plane and 0 at the far plane |

Width and varyings are cut along with the segment. The cut end is flat, with no cap or join. The GPU clips triangles against the other planes, the far plane included.

With `clip`, `w = 0` alone is not a line break, since it is also the value of any point beside the eye. Use `NaN` for `x`, or zero for both `z` and `w`, such as `vec4f(0)`.

### `perspectiveWidth`

`width` is in pixels by default. With `perspectiveWidth: true`, it is divided by `w` in the vertex shader, so that lines get thinner with distance. For a perspective projection, a width in scene units is then a constant,

```wgsl
// projection[1][1] is 1 / tan(fovy / 2)
let width = widthInSceneUnits * projection[1][1] * 0.5 * uniforms.resolution.y;
```

and a width of `n` pixels is `n * position.w`, so the two may be mixed in one line. When combined with `clip`, prefer this to dividing by `w` in `getVertex`: the width is cut before it is divided, so it is finite even if one end of the segment is behind the eye.

## Drawing

### `gpuLines.draw(pass, props, bindGroups?)`

Draws lines in a render pass.

- `pass`: `GPURenderPassEncoder` - The active render pass
- `props`: `DrawProps` - Draw properties (see type definition above)
- `bindGroups`: `GPUBindGroup[]` (optional) - User bind groups for groups 1, 2, etc.

### `gpuLines.getBindGroupLayout(index)`

Returns the `GPUBindGroupLayout` for the specified group index. Use this to create bind groups matching the bindings declared in your `vertexShaderBody`.

### `gpuLines.updateUniforms(props)`

Updates internal uniforms without drawing. Useful when recording multiple draw calls in a single render pass. Call with `skipUniformUpdate: true` in subsequent `draw()` calls.

### `gpuLines.destroy()`

Releases GPU resources (pipeline, uniform buffer, bind group).

### Example

```javascript
// Create bind group matching your shader's @group(1) bindings
const dataBindGroup = device.createBindGroup({
  layout: gpuLines.getBindGroupLayout(1),
  entries: [
    { binding: 0, resource: { buffer: myPositionBuffer } },
    { binding: 1, resource: { buffer: myUniformBuffer } }
    // ... match your vertexShaderBody declarations
  ]
});

const pass = encoder.beginRenderPass({ /* ... */ });
gpuLines.draw(pass, {
  vertexCount: points.length,
  resolution: [canvas.width, canvas.height]
}, [dataBindGroup]);
pass.end();
```


## `createLineShader(options)`

Writes the vertex shader alone, without a pipeline, buffers, or a device. Use this to draw lines with pipelines of your own, for example to draw one set of lines in several passes, to share a bind group layout, or to keep the lines and your fragment shader in one module.

```typescript
function createLineShader(options: LineShaderOptions): LineShader

interface LineShader {
  code: string;                 // WGSL: your vertexShaderBody and the vertex stage
  entryPoint: string;           // Name of the entry point
  topology: 'triangle-strip';   // Topology the pipeline must have
  vertexCount: number;          // Vertices to draw per instance
  uniformSize: number;          // Size of the library's uniform buffer, in bytes
  packUniforms(props: UpdateUniformsProps): ArrayBuffer; // Its contents for a draw
}
```

It takes the options of `createGPULines`, other than the fragment shader and the pipeline state, and:

- `uniformGroup`: Bind group of the library's uniforms, a uniform buffer at binding 0 (default: `0`). Your `vertexShaderBody` may use any other group.

The entry point returns a struct named `VertexOutput`, with `@builtin(position) position`, `lineCoord`, your varyings, `instanceID`, `triStripCoord`, and `screenCoord` when enabled. A fragment stage added to the same module can take it as its input. The other names the module declares are `Uniforms`, `uniforms`, `invalid`, and `vertexMain`.

One instance is one segment, so a line of N points is N - 1 instances.

```javascript
const shader = createLineShader({ vertexShaderBody, join: 'round', uniformGroup: 2 });

const module = device.createShaderModule({
  code: shader.code + /* wgsl */`
    @fragment
    fn fragmentMain(input: VertexOutput) -> @location(0) vec4f {
      return vec4f(0.2, 0.5, 0.9, 1.0);
    }
  `
});

const pipeline = device.createRenderPipeline({
  layout: 'auto',
  vertex: { module, entryPoint: shader.entryPoint },
  fragment: { module, entryPoint: 'fragmentMain', targets: [{ format }] },
  primitive: { topology: shader.topology }
});

const uniformBuffer = device.createBuffer({
  size: shader.uniformSize,
  usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST
});

// Before drawing
device.queue.writeBuffer(uniformBuffer, 0, shader.packUniforms({
  vertexCount: points.length,
  resolution: [canvas.width, canvas.height]
}));

// In a render pass
pass.setPipeline(pipeline);
pass.setBindGroup(1, dataBindGroup);
pass.setBindGroup(2, uniformBindGroup);
pass.draw(shader.vertexCount, points.length - 1);
```

## Custom Shaders

The library supports custom WGSL shaders for advanced rendering effects. Provide shader code via the `fragmentShaderBody` and `vertexShaderBody` options.

The library parses your `Vertex` struct to identify the position, width, and varying fields automatically. The library reserves `@group(0)` for its internal uniforms; your shader code should use `@group(1)` and higher for your own data.

### `vertexShaderBody`

The vertex shader body defines how line positions and per-vertex data are computed. You provide bind group declarations (group 1+) for your data, a struct defining the vertex output, and a vertex function that returns the struct given a point index.

The `position` field is a `vec4f` in clip space: `x` and `y` range from -1 to 1, `z` is depth, and `w` must be non-zero for valid points (0 or NaN signals a line break).

```wgsl
@group(1) @binding(0) var<storage, read> positions: array<vec4f>;
@group(1) @binding(1) var<uniform> viewMatrix: mat4x4f;

struct Vertex {
  position: vec4f,  // Clip-space position (w must be non-zero; w=0 or NaN for line breaks)
  width: f32,       // Line width in pixels
  // Additional fields become varyings passed to fragment shader
}

fn getVertex(index: u32) -> Vertex {
  let p = positions[index];
  let projected = viewMatrix * vec4f(p.xyz, 1.0);
  return Vertex(vec4f(projected.xyz, p.w * projected.w), 20.0);
}
```

Your `getVertex` function can read from any source (buffers, textures, procedural) and transform to clip space however you like.

Options for customization include `vertexFunction` (name of your vertex function, default `'getVertex'`), `positionField` (name of position field in struct, default `'position'`), and `widthField` (name of width field in struct, default `'width'`).

Available library uniforms are `uniforms.resolution` (canvas resolution in pixels) and `uniforms.pointCount` (number of points).

### `fragmentShaderBody`

The fragment shader controls how lines are colored. Your code must define a `getColor` function (or its own [entry point](#fragmententrypoint)).

```wgsl
fn getColor(lineCoord: vec2f) -> vec4f {
  // Return RGBA color (0-1 range)
  return vec4f(0.2, 0.5, 0.9, 1.0);
}
```

The `lineCoord` parameter provides spatial information about the current fragment (see below).

Any fields in your `Vertex` struct beyond `position` and `width` become varyings, interpolated across the line and passed as additional parameters to `getColor`. For example, if your struct includes `dist: f32`, your function signature becomes `fn getColor(lineCoord: vec2f, dist: f32) -> vec4f`.

If your shader code references `instanceID`, the library will automatically pass two additional parameters, `instanceID: f32` (segment index, negative for end caps) and `triStripCoord: vec2f` (triangle strip vertex coordinates for wireframe visualization). These are useful for debug views showing the internal triangle strip structure.

### `fragmentEntryPoint`

`getColor` returns the color of a single target. To write several color targets, output a depth, or use built-in values such as `position`, write the whole fragment stage and give its name as `fragmentEntryPoint`. It replaces the call to `getColor`, which is then not needed.

The library declares a `FragmentInput` struct for it to take, with `lineCoord`, your varyings, `instanceID`, `triStripCoord`, and `screenCoord` when enabled.

```javascript
createGPULines(device, {
  // ...
  colorTargets: [{ format }, { format: 'r32uint' }],
  fragmentEntryPoint: 'colorAndId',
  fragmentShaderBody: /* wgsl */`
    struct Output {
      @location(0) color: vec4f,
      @location(1) id: u32,
    }

    @fragment
    fn colorAndId(input: FragmentInput) -> Output {
      return Output(vec4f(0.2, 0.5, 0.9, 1.0), u32(round(input.id)));
    }
  `,
});
```

### `interpolation`

Varyings are interpolated in perspective by default, which is right for quantities that vary along the line in space. `interpolation` overrides this by name, with anything WGSL's [`@interpolate`](https://www.w3.org/TR/WGSL/#interpolation) accepts. For example, dashes measured in pixels need `'linear'`:

```javascript
interpolation: { pixelDistance: 'linear', lineCoord: 'linear, sample' }
```

It applies to your own varyings, `lineCoord`, and `screenCoord`. If `w` is the same at both ends of each segment, `'linear'` and the default are the same.

### `screenCoord`

`lineCoord` is relative to the width of the line. Where the width or the distance from the eye varies along a segment, multiplying it by the width does not give a distance in pixels, since the two are interpolated separately. With `screenCoord: true`, `getColor` receives one more argument, after your varyings and before `instanceID`:

```wgsl
fn getColor(lineCoord: vec2f, screenCoord: vec3f) -> vec4f { /* ... */ }
```

| Component | Description |
|---|---|
| `screenCoord.xy` | `lineCoord` times half the width in pixels, so that `length(screenCoord.xy)` is the distance to the center line in pixels |
| `screenCoord.z` | Depth of the center line, `z / w` |

Unlike the others, it is interpolated linearly on the screen by default.

### `lineCoord` Values

| Component | Segments/Joins | Caps | Description |
|-----------|----------------|------|-------------|
| `lineCoord.x` | 0 | -1 to +1 | Always 0 for segments. Signed distance into cap: start caps go -1 (tip) to 0 (body), end caps go 0 (body) to +1 (tip). |
| `lineCoord.y` | -1 to 1 | cos(θ) × sign | Position across the line. 0 at center, ±1 at edges. |

The `lineCoord` values are designed for SDF (signed distance field) rendering. `length(lineCoord)` gives radial distance from line center (0 at center, 1 at edge). For segments, `length(lineCoord) = abs(lineCoord.y)` since x=0. For caps, `length(lineCoord) = 1` on the outer edge (unit circle).

Note that `lineCoord.x` does NOT provide distance along the line. To implement dashes, add a cumulative distance field to your `Vertex` struct. It will be interpolated and passed to `getColor` as an extra parameter. See the interactive demo's "Stripes" option for an example.

| `lineCoord.x` (0 on segments, varies in caps) | `lineCoord.y` (across line) |
|:---:|:---:|
| <img src="images/lc-x.png" width="200"> | <img src="images/lc-y.png" width="200"> |

### Example Shaders

Solid color with edge darkening.
```wgsl
fn getColor(lineCoord: vec2f) -> vec4f {
  let edge = 1.0 - 0.3 * abs(lineCoord.y);
  return vec4f(0.2 * edge, 0.5 * edge, 0.9 * edge, 1.0);
}
```

Cross-line stripes using `lineCoord.y`.
```wgsl
fn getColor(lineCoord: vec2f) -> vec4f {
  let stripe = step(0.0, lineCoord.y);
  return vec4f(stripe * 0.2, 0.5, 0.9 - stripe * 0.4, 1.0);
}
```

SDF stroke with anti-aliasing.
```wgsl
fn linearstep(a: f32, b: f32, x: f32) -> f32 {
  return clamp((x - a) / (b - a), 0.0, 1.0);
}
fn getColor(lineCoord: vec2f) -> vec4f {
  let width = 20.0;
  let strokeWidth = 4.0;
  let sdf = 0.5 * width * length(lineCoord);
  let aa = linearstep(width * 0.5, width * 0.5 - 1.0, sdf);
  let strokeMask = linearstep(
    width * 0.5 - strokeWidth - 0.5,
    width * 0.5 - strokeWidth + 0.5, sdf);
  let fillColor = vec3f(0.4, 0.7, 1.0);
  let strokeColor = vec3f(0.1, 0.3, 0.6);
  let color = mix(fillColor, strokeColor, strokeMask);
  return vec4f(color, aa);
}
```

| Cross-line stripes | Cross-line gradient | SDF stroke |
|:---:|:---:|:---:|
| <img src="images/stripes.png" width="200"> | <img src="images/gradient.png" width="200"> | <img src="images/sdf-stroke.png" width="200"> |
