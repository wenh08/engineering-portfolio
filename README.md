# Wenwu Howard · Engineering Portfolio

## Native iPhone music studio

**Status · Product and technical design.** The first runnable milestone is planned. The framework choices and validation checks below describe the intended build.

The app is designed for musicians who want to capture a vocal or instrument take quickly, audition effects, and export a recording from an iPhone. The first release focuses on a local workflow. A musician can start without an account, keep the original recording, and return to a saved project later.

### Planned frameworks and APIs

| Area | Framework or API | Purpose |
| --- | --- | --- |
| Interface | SwiftUI | Native navigation, accessible transport controls, adaptive layouts, and project browsing |
| Audio capture | AVFoundation, including `AVAudioSession`, `AVAudioApplication`, and `AVAudioEngine` | Microphone permission, input routing, session interruptions, live metering, and audio capture |
| Processing and export | `AVAudioUnitEQ`, `AVAudioFile`, and `AVAudioConverter` | EQ audition, offline rendering, and WAV and AAC export |
| Time-based effects | `AVAudioUnitDelay` and `AVAudioUnitReverb` | Audition echo and room presets during take review |
| Local storage | Foundation, `FileManager`, and `Codable` | Versioned project metadata, media references, and recovery after an interrupted session |
| Verification | XCTest and XCUITest | Audio fixture checks, persistence and recovery tests, and end-to-end navigation checks |

The first release is designed around Apple platform APIs and on-device processing. Third-party audio services are candidates for later evaluation. No external provider has been selected or integrated.

### Engineering and design practices

- **Keep the original take.** Store the dry recording separately from effect settings so a musician can audition presets and export new versions from the same source.
- **Separate the audio path from the interface.** Keep UI updates and blocking disk work out of real-time audio callbacks. Use bounded updates to drive meters and recording state.
- **Design for interrupted sessions.** Journal in-progress work and test recovery around microphone permission changes, audio interruptions, and app relaunch.
- **Make recording controls accessible.** Use system text scaling, VoiceOver labels, generous touch targets, and status cues that work without color. Respect reduced-motion and reduced-transparency settings.

### First milestone acceptance

Record a vocal or guitar take without signing in, audition a preset, save the take and its settings, relaunch the app, and export both WAV and AAC. Verify that each export can be decoded and that its duration and channel count match the render settings. Exercise interruption and recovery separately, and track simulator and physical-device results independently.
