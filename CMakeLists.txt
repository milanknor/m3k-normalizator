cmake_minimum_required(VERSION 3.22)
project(M3KNormalizator VERSION 0.10.15)

set(CMAKE_CXX_STANDARD 17)

# Statically link MSVC runtime so the plugin has no external DLL dependencies
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")

add_subdirectory(JUCE)

juce_add_plugin(M3KNormalizator
    COMPANY_NAME "Milan Knor"
    PLUGIN_MANUFACTURER_CODE Mlan
    PLUGIN_CODE M3kn
    FORMATS AU VST3 Standalone
    PRODUCT_NAME "M3K Normalizator"
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Source/icon.png"
    ICON_SMALL "${CMAKE_CURRENT_SOURCE_DIR}/Source/icon.png"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
)

juce_generate_juce_header(M3KNormalizator)

target_sources(M3KNormalizator PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp
)

# Standalone-only: custom app with systray (replaces JUCE's default main())
target_sources(M3KNormalizator_Standalone PRIVATE Source/Standalone.cpp)
target_compile_definitions(M3KNormalizator_Standalone PRIVATE
    JUCE_USE_CUSTOM_PLUGIN_STANDALONE_APP=1)

target_compile_definitions(M3KNormalizator PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
    JUCE_DISPLAY_SPLASH_SCREEN=1   # required by JUCE's free (AGPLv3) licence
)

target_link_libraries(M3KNormalizator PRIVATE
    juce::juce_audio_utils
    juce::juce_dsp
    PUBLIC
    juce::juce_recommended_config_flags
    juce::juce_recommended_warning_flags
    juce::juce_recommended_lto_flags
)
