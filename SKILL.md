---
name: imgui-creation-anti-slop
description: Design, implement, and debug clean Dear ImGui interfaces and custom widgets in C++ or supported bindings.
---

# ImGui creation anti slop

Create clear, maintainable immediate-mode interfaces. Identify the user's language, Dear ImGui version, platform and renderer backends, existing application architecture, and intended behavior before selecting APIs. Inspect the project's installed headers and examples for version-specific signatures. Reuse its integration and styling. Do not invent APIs, add an unrequested overlay or injection mechanism, or silently change dependencies.

## Structure and behavior

- Keep application state outside per-frame drawing code. Bind controls to real state and invoke actions on user input. Do not recreate persistent state each frame.
- Organize windows, tabs, and groups by purpose. Extract a function when it represents a useful UI component or meaningful boundary. Avoid needless frameworks, duplicated widget code, placeholder callbacks, and decorative comments.
- Give widgets stable, unique IDs. Use PushID/PopID for repeated elements and invisible ID suffixes when labels collide. Do not use transient positions as identities for reorderable objects.
- Balance every Begin/End and push/pop pair according to the installed API's contract. In particular, call End even when Begin returns false. Call EndTabBar and EndTabItem only after their corresponding Begin succeeds.
- Favor public widgets and layout APIs. Build a custom widget only when it serves a real design need, and preserve keyboard interaction, focus, clipping, disabled states, and clear hover and active feedback. Isolate any necessary internal API use and verify it against the installed version.
- For a custom control, derive a stable ID, reserve layout space, register its hit region, handle interaction, then draw from the resulting state. Public primitives such as InvisibleButton and the window draw list can support this approach. Some existing menu implementations instead use internal ItemSize, ItemAdd, and ButtonBehavior; those are version-sensitive and may rely on a modified library. Inspect the actual source and input behavior before adopting them.
- Keep animation values per widget ID rather than in a single shared value. Interpolate using frame time, clamp or converge to the target, and manage animation state lifetime. Interaction and the underlying setting must remain correct with animation disabled or under variable frame rates.
- Separate selected tab or subtab state from drawing. Give each tab a distinct ID and render its content conditionally. For a multi-select dropdown, preserve independent selection state, accurately summarize it, and keep the popup open when the installed API supports that behavior. Test repeated labels, empty selection, and long previews.
- Use tables, child regions, available width, and style metrics for layout. Keep colors, spacing, rounding, and typography consistent. Respect DPI scaling, text size, long labels, and resizable windows. Inspect actual rendering at representative sizes when possible and fix uneven spacing, clipped elements, and misaligned edges. Do not claim pixel-perfect rendering without visual verification.
- Keep platform and renderer initialization, frame lifecycle, input capture, and cleanup correct for the chosen backend. Honor the project's license and retain notices when reusing third-party code.

## Comment style

Use brief section comments when they help organize meaningful blocks. Avoid narrating obvious statements or adding comments to every line. Explain non-obvious decisions when necessary. Use C++ comment syntax and choose labels that match the actual code, for example:

```cpp
// Conditions
// Window
// Library
// Variables
// Color picker
// Component
// Other
// Holder
// Image holders
// Library element functions
```

These are examples, not mandatory sections. Follow existing project conventions and omit labels that do not apply.

## Debugging and verification

Reproduce the problem or identify concrete evidence in code, logs, or a screenshot. Trace state, widget IDs, layout constraints, input routing, and the frame lifecycle to distinguish the cause from a symptom. Check for ID collisions and unbalanced stacks. Correct the cause rather than masking it with arbitrary offsets or delays. Verify affected controls, resizing, interaction, and any relevant build checks. Use the built-in metrics and ID diagnostics when available. Clearly state what could not be run or visually checked.

## Example

For complete examples covering windows, toggles, sliders, dropdowns, multi-select dropdowns, and nested tabs, read [examples.md](examples.md). These examples use Dear ImGui's public C++ API and should be adapted to the installed version and application.

This example assumes the caller owns `state`, starts an ImGui frame, and renders it using an existing backend. Adapt labels and behavior to the task.

```cpp
struct Settings {
    bool notifications = true;
    float volume = 0.5f;
    int theme = 0;
};

void DrawSettings(Settings& state) {
    if (ImGui::Begin("Settings")) {
        if (ImGui::BeginTabBar("SettingsTabs")) {
            if (ImGui::BeginTabItem("General")) {
                ImGui::Checkbox("Notifications", &state.notifications);
                ImGui::SliderFloat("Volume", &state.volume, 0.0f, 1.0f, "%.2f");
                const char* themes[] = { "Dark", "Light" };
                ImGui::Combo("Theme", &state.theme, themes, IM_ARRAYSIZE(themes));
                ImGui::EndTabItem();
            }
            ImGui::EndTabBar();
        }
    }
    ImGui::End();
}
```

The caller must apply the selected theme or other settings as needed. This example does not implement a renderer, persistence, or a keybinding system.

