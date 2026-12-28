---
description: Color, animate and outline individual ImGui labels in Lua
---

# ImGui text shaders

Pass a fragment shader to one [text widget](widgets.md#text) or [draw list label](draw-list.md#text). Each label has a glyph mask, so a moving highlight follows the letters and leaves the space between them transparent.

## Try a moving highlight

Load this as a client script. A sky-blue label near the top of the screen and a smaller label in the window share a moving highlight. The second line in the window stays plain.

```lua
local imgui = require("imgui")

local highlight = [[
#version 330
uniform sampler2D InSampler;
layout(std140) uniform Shader2D {
    vec4 rect;
    vec4 params;
    vec4 color;
    vec4 shape;
};
in vec2 texCoord;
out vec4 fragColor;

void main() {
    vec2 p = texCoord * vec2(textureSize(InSampler, 0)) - rect.xy;
    float x = (p.x - 0.3 * p.y) / max(rect.z, 1.0);
    float center = 1.6 * fract(params.x / 3.0) - 0.3;
    float light = 1.0 - smoothstep(0.0, 0.17, abs(x - center));
    vec3 rgb = mix(color.rgb, vec3(1.0), light);
    fragColor = vec4(rgb, color.a * texture(InSampler, texCoord).a);
}
]]

registerImGuiRenderEvent(function()
    local fx = {source = highlight, params = {imgui.getTime()}, margin = 0}
    local width = imgui.getDisplaySize()
    local w = imgui.calcTextSize("Orbit", false, -1, 28)
    local ok, err = imgui.dl.renderText((width - w) / 2, 32, "Orbit",
        60, 200, 255, 255, fx, 28)

    if imgui.begin("Observatory") then
        imgui.textColored(0.2, 0.8, 1, 1, "Orbit", fx)
        imgui.text("Plain label")
        if not ok and err then imgui.textWrapped(err) end
    end
    imgui.endBegin()
end)
```

Keep the GLSL source constant and change `params` each frame so the renderer can reuse the compiled program.

## Calls and options

| Call | Text color | Success |
|---|---|---|
| `imgui.text(text, shader?)` | Current style | `nil` |
| `imgui.textColored(r, g, b, a, text, shader?)` | Components from 0 to 1 | `nil` |
| `imgui.dl.renderText(x, y, text, r, g, b, a, shader?, size?)` | Components from 0 to 255 | `true` |

Omit `shader` for ordinary text. The draw list also accepts `nil` in the shader position followed by an integer size of 1 to 128 pixels. Use `imgui.calcTextSize(text, false, -1, size)` to measure the same font size without shader padding.

Supply GLSL directly as a string, a shader file path, a graphics stage table such as `{frag = highlight}`, or a request with these fields.

| Field | Meaning |
|---|---|
| `source` | Fragment GLSL, a file path or a graphics stage table. Required in a request table. Compute shaders are unsupported. |
| `params` | Four numbers as an array or fields `x,y,z,w`. Missing values default to zero. |
| `margin` | Space on each side for outlines and glows. Defaults to 4 pixels. Use 0 to 128 pixels, rounded up. |
| `condition` | A function taking the text. Return false to draw it normally and skip the effect. |
| `textures` | Up to eight named image paths, for example `{Noise = "shaders/noise.png"}` for a `uniform sampler2D Noise`. |

The renderer packs the masks and their margins into a 2048 × 512 texture. If a label cannot fit, or a shader fails to load, that call draws ordinary text and returns `false, message`. Check `ok == false` on widgets, which also return `nil` on success. A smaller margin saves space when many labels share the frame.

## Fragment inputs

* `InSampler` stores glyph coverage in alpha. Use `texture(InSampler, texCoord).a` for the current pixel. Leave the text color and opacity to the shader.
* `rect.xy` is the lower-left corner of the label in the packed texture. `rect.zw` is its width and height in pixels before padding. Use the local position `p` from the example to keep animation independent of the packing order.
* `params` carries the four values from Lua. `color` holds normalized text RGBA for all three calls. `shape.x` holds the margin.
* Return the complete text and effect in `fragColor`, with straight alpha. Multiply output opacity by `color.a` to respect fades. The text pass has no scene or depth input.

For an outline, sample neighboring pixels and return zero coverage outside this label. This keeps nearby masks in the packed texture from leaking into the outline.

```glsl
float coverage(vec2 p) {
    if (any(lessThan(p, vec2(0))) || any(greaterThanEqual(p, rect.zw)))
        return 0.0;
    return texelFetch(InSampler, ivec2(rect.xy + p), 0).a;
}
```
