# Dear ImGui control examples

This example uses the public C++ API and expects an initialized Dear ImGui context and working platform and renderer backends. Call `DrawSettings` during an active frame and keep `Settings` alive between frames. Adapt control values and actions to your application. A nested tab bar provides subtabs, while a combo with selectable items provides a multi-select dropdown.

```cpp
#include <imgui.h>
#include <string>

struct Settings {
    bool windowOpen = true;
    bool enabled = false;
    float intensity = 0.5f;
    int theme = 0;
    bool channels[3] = { true, false, false };
};

void DrawSettings(Settings& state) {
    if (!state.windowOpen) {
        return;
    }

    if (ImGui::Begin("Settings", &state.windowOpen)) {
        if (ImGui::BeginTabBar("MainTabs")) {
            if (ImGui::BeginTabItem("Controls")) {
                ImGui::Checkbox("Enabled", &state.enabled);
                ImGui::SliderFloat("Intensity", &state.intensity, 0.0f, 1.0f, "%.2f");

                const char* themes[] = { "Dark", "Light", "System" };
                ImGui::Combo("Theme", &state.theme, themes, IM_ARRAYSIZE(themes));

                const char* channelNames[] = { "General", "Updates", "Alerts" };
                std::string preview;
                for (int i = 0; i < IM_ARRAYSIZE(channelNames); ++i) {
                    if (state.channels[i]) {
                        if (!preview.empty()) {
                            preview += ", ";
                        }
                        preview += channelNames[i];
                    }
                }
                if (preview.empty()) {
                    preview = "None";
                }

                if (ImGui::BeginCombo("Channels", preview.c_str())) {
                    for (int i = 0; i < IM_ARRAYSIZE(channelNames); ++i) {
                        ImGui::PushID(i);
                        if (ImGui::Selectable(channelNames[i], state.channels[i],
                                              ImGuiSelectableFlags_DontClosePopups)) {
                            state.channels[i] = !state.channels[i];
                        }
                        ImGui::PopID();
                    }
                    ImGui::EndCombo();
                }
                ImGui::EndTabItem();
            }

            if (ImGui::BeginTabItem("Appearance")) {
                if (ImGui::BeginTabBar("AppearanceSubtabs")) {
                    if (ImGui::BeginTabItem("Colors")) {
                        ImGui::TextUnformatted("Configure colors here.");
                        ImGui::EndTabItem();
                    }
                    if (ImGui::BeginTabItem("Layout")) {
                        ImGui::TextUnformatted("Configure layout here.");
                        ImGui::EndTabItem();
                    }
                    ImGui::EndTabBar();
                }
                ImGui::EndTabItem();
            }
            ImGui::EndTabBar();
        }
    }
    ImGui::End();
}
```

The host must apply the chosen theme and other settings. The text in the subtabs marks where application-specific controls belong. The popup flag shown is supported by common versions; confirm the installed header if targeting a different version.

