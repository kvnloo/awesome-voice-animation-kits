# Awesome Voice Animation Kits [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Ready-made animations that show a voice or AI agent's conversation state: voice orbs, speaking/listening/thinking indicators, and live voice waveforms.

## Inclusion criterion

An entry must ship, **out of the box**, a ready-made animated visual whose job is to show a voice/agent conversation state: a voice orb, a speaking/listening/thinking indicator, or a waveform/bar visualizer driven by live mic or agent speech.

- For big kits, only the specific voice components are listed and linked.
- General engines, shaders, motion libraries, SDKs without visuals and chat kits are out, even if you could build an orb with them.
- Thinking/loading indicators count only if they were made for AI agent presence.
- Every entry was checked by looking at a real frame of its demo or README media on 2026-11-28. The preview next to it is that frame (README media from permissively licensed repos, or our own screenshot of the public demo).

## Contents

- [Voice orbs](#voice-orbs)
- [Waveform & bar visualizers](#waveform--bar-visualizers)
- [Speaking/listening indicators](#speakinglistening-indicators)
- [Agent thinking/presence indicators](#agent-thinkingpresence-indicators)
- [Voice components inside larger kits](#voice-components-inside-larger-kits)
- [Native (iOS/Android/Flutter)](#native-iosandroidflutter)
- [Layers](#layers)
- [Machine-readable list](#machine-readable-list)
- [Contributing](#contributing)

## Voice orbs

Orbs and blobs that idle, listen, think and speak.

| Preview | Entry |
|---|---|
| <img src="media/ai-orb-weeeha.webp" width="180" alt="AI-Orb preview"> | [AI-Orb](https://github.com/weeeha/AI-Orb) — Audio-reactive orb with idle, listening, thinking and speaking states · `AIOrb` · React + WebGL · MIT |
| <img src="media/glasatarjs.webp" width="180" alt="glasatar.js preview"> | [glasatar.js](https://github.com/jimhill/glasatarjs) — Voice visualizer seen through textured privacy glass: a blob that swells with speech · `Glasatar` · React + WebGL · MIT |
| <img src="media/glass-voice-orb-study.webp" width="180" alt="Glass Voice Orb Study preview"> | [Glass Voice Orb Study](https://zq52xy.github.io/glass-voice-orb-study/) — Liquid-glass voice orb with hold-to-speak, thinking and answer states · `WebGL page` · WebGL (vanilla) · Non-commercial study (custom) ([source](https://github.com/zq52xy/glass-voice-orb-study)) |
| <img src="media/lalia.webp" width="180" alt="lalia preview"> | [lalia](https://lalia.offbrand.design) — Audio-reactive orbs for voice AI agents (ElevenLabs/LiveKit adapters) · `Orb (9 looks)` · React / vanilla JS + WebGL · MIT ([source](https://github.com/mbenhard/lalia)) |
| <img src="media/orb-ui.webp" width="180" alt="orb-ui preview"> | [orb-ui](https://orb-ui.com) — Voice orb with adapters for Vapi, ElevenLabs, LiveKit, Pipecat, OpenAI Realtime, Gemini Live · `Orb + voice adapters` · React · MIT ([source](https://github.com/exprmntl/orb-ui)) |
| <img src="media/orbkit.webp" width="180" alt="OrbKit preview"> | [OrbKit](https://orbkit.zzzzshawn.cloud) — 30+ shader orbs with idle, thinking and speaking states · `Shader orbs (shdr-*) with state prop` · React + WebGL (shadcn registry) · MIT runtime; 19 orbs non-commercial (XorDev terms) ([source](https://github.com/zzzzshawn/orbkit)) |
| <img src="media/orbloom.webp" width="180" alt="orbloom preview"> | [orbloom](https://github.com/rickybharti/orbloom) — Voice-reactive glass orb (Grok-voice style) with mic input and product states · `createOrb()` · Vanilla JS + WebGL · MIT |
| <img src="media/orbo.webp" width="180" alt="Orbo (orbo-voice) preview"> | [Orbo (orbo-voice)](https://github.com/jonatassales/orbo) — SSR-safe AI voice orb web component · `<orbo-voice> web component` · Web component (framework-agnostic) · MIT |
| <img src="media/react-ai-voice-visualizer.webp" width="180" alt="react-ai-voice-visualizer preview"> | [react-ai-voice-visualizer](https://github.com/chevgan/react-ai-voice-visualizer) — Orb that switches idle, thinking and speaking, plus live waveforms · `VoiceOrb, waveform components` · React · MIT |
| <img src="media/voice-orb.webp" width="180" alt="Voice orb (UV) preview"> | [Voice orb (UV)](https://imuvrays1.github.io/voice-orb/) — Audio-reactive fluid orb with six voice-agent states (dormant to talking) · `VoiceOrb` · React + WebGL2 · MIT ([source](https://github.com/imuvrays1/voice-orb)) |
| <img src="media/voiceorbs.webp" width="180" alt="VoiceOrbs preview"> | [VoiceOrbs](https://voiceorbs.vercel.app) — 20 audio-reactive orbs sharing one 7-state voice contract · `20 orb components` · React (copy-paste) · MIT ([source](https://github.com/amunozdev/voiceorbs)) |

## Waveform & bar visualizers

Waves and bars driven by live mic input or agent speech.

| Preview | Entry |
|---|---|
| <img src="media/react-audio-visualize.webp" width="180" alt="react-audio-visualize preview"> | [react-audio-visualize](https://github.com/samhirtarif/react-audio-visualize) — Live bar visualizer for a MediaRecorder mic stream · `LiveAudioVisualizer` · React · MIT |
| <img src="media/react-voice-visualizer.webp" width="180" alt="react-voice-visualizer preview"> | [react-voice-visualizer](https://github.com/YZarytskyi/react-voice-visualizer) — Recording visualizer: bars draw live from the mic, then a waveform · `VoiceVisualizer` · React · MIT |
| <img src="media/siriwave.webp" width="180" alt="SiriWave preview"> | [SiriWave](http://kopiro.github.io/siriwave/) — The Siri waveform, classic and iOS 9 styles · `SiriWave (classic, iOS9)` · Vanilla JS · MIT ([source](https://github.com/kopiro/siriwave)) |
| <img src="media/voice-visualizer-css.webp" width="180" alt="voice-visualizer preview"> | [voice-visualizer](https://github.com/jessekorzan/voice-visualizer) — Simple CSS bar visualizer for voice UI · `CSS bars` · HTML/CSS · MIT |

## Speaking/listening indicators

Glows, rings and ripples that say "I'm listening" or "I'm talking".

| Preview | Entry |
|---|---|
| <img src="media/ios-siri-animation.webp" width="180" alt="ios-siri-animation preview"> | [ios-siri-animation](https://ios-siri-animation.vercel.app) — iOS Siri / Dynamic Island glow that blooms while listening · `Siri glow` · React + WebGL · MIT ([source](https://github.com/neeldedkawala/ios-siri-animation)) |
| <img src="media/siri-re-shaders.webp" width="180" alt="Siri RE Shaders (glsl-playground) preview"> | [Siri RE Shaders (glsl-playground)](https://aaaa-zhen.github.io/glsl-playground/siri-wave.html) — Recreation of the iOS 27 Siri voice animation in GLSL · `siri-wave.html` · WebGL / GLSL (single file) · MIT (README badge, no LICENSE file) ([source](https://github.com/aaaa-zhen/glsl-playground)) |
| <img src="media/voice-glow.webp" width="180" alt="Voice Glow (Libraries.dev) preview"> | [Voice Glow (Libraries.dev)](https://libraries.dev/voice) — Glow that rises with your voice from the bottom of a chat input or phone screen · `VoiceGlow (+ VoiceGlowKit for SwiftUI)` · React, SwiftUI · MIT ([source](https://github.com/Jakubantalik/Libraries.dev)) |
| <img src="media/voice-ring.webp" width="180" alt="Voice Ring (Libraries.dev) preview"> | [Voice Ring (Libraries.dev)](https://libraries.dev/voice-ring) — Voice-reactive ring of light: listening/speaking and processing states · `VoiceRing (+ VoiceRingKit)` · React, SwiftUI · MIT ([source](https://github.com/Jakubantalik/Libraries.dev)) |

## Agent thinking/presence indicators

Made for AI agent presence: thinking, working, waiting. Generic spinners are not listed.

| Preview | Entry |
|---|---|
| <img src="media/ai-orb-webkubor.webp" width="180" alt="ai-orb preview"> | [ai-orb](https://webkubor.github.io/ai-orb/) — Small orb showing what an assistant is doing: thinking, working, waiting · `<ai-orb> (6 states)` · Framework-agnostic SVG/JS · MIT ([source](https://github.com/webkubor/ai-orb)) |
| <img src="media/bot-avatars.webp" width="180" alt="Bot Avatars (Libraries.dev) preview"> | [Bot Avatars (Libraries.dev)](https://libraries.dev/bots) — Animated bot faces with idle, working and sleeping states for agents · `BotAvatar (idle/working/sleeping)` · React (canvas) · MIT ([source](https://github.com/Jakubantalik/Libraries.dev)) |
| <img src="media/jarvis-orb.webp" width="180" alt="Jarvis Orb preview"> | [Jarvis Orb](https://github.com/TheStack-ai/jarvis-orb) — Desktop orb that morphs while Claude Code is reasoning · `Desktop orb` · Electron / three.js · MIT |
| <img src="media/jarvis-ai-web-animation.webp" width="180" alt="jarvis-ai-web-animation preview"> | [jarvis-ai-web-animation](https://cyber1443.github.io/jarvis-ai-orb-web-animation/) — Jarvis-style particle orb with idle, thinking, success and alert states · `JarvisOrb` · React + three.js · MIT ([source](https://github.com/cyber1443/jarvis-ai-orb-web-animation)) |
| <img src="media/thinking-orbs.webp" width="180" alt="Thinking Orbs preview"> | [Thinking Orbs](https://libraries.dev/orbs) — Dotted 3D orbs for thinking, searching, solving, listening · `ThinkingOrb (9 states)` · React (+ SwiftUI, React Native) · MIT ([source](https://github.com/Jakubantalik/thinking-orbs)) |
| <img src="media/thinking-orbs-yogesharc.webp" width="180" alt="thinking-orbs (status orbs) preview"> | [thinking-orbs (status orbs)](https://thinkingorbs.com) — Animated agent status orbs: thinking, reasoning, searching, compacting · `Status orbs` · React · MIT ([source](https://github.com/yogesharc/thinking-orbs)) |

## Voice components inside larger kits

Only the specific voice components are listed, linked to their own pages.

| Preview | Entry |
|---|---|
| <img src="media/ai-elements-persona.webp" width="180" alt="AI Elements — Persona preview"> | [AI Elements — Persona](https://elements.ai-sdk.dev/components/persona) — Animated AI persona for idle, listening, thinking, speaking, asleep · `Persona` · React (Rive WebGL2) · Apache-2.0 ([source](https://github.com/vercel/ai-elements)) — [Docs](https://elements.ai-sdk.dev/components/persona), [Source](https://github.com/vercel/ai-elements/blob/main/packages/elements/src/persona.tsx), [Vue port](https://ai-elements-vue.com/components/voice/persona) |
| <img src="media/elevenlabs-ui.webp" width="180" alt="ElevenLabs UI preview"> | [ElevenLabs UI](https://ui.elevenlabs.io/docs/components/orb) — 3D agent orbs (idle/listening/talking), state-driven bar visualizer, live mic waveform · `Orb, Bar Visualizer, Live Waveform` · React (shadcn registry) · MIT ([source](https://github.com/elevenlabs/ui)) — [Orb](https://ui.elevenlabs.io/docs/components/orb), [Bar Visualizer](https://ui.elevenlabs.io/docs/components/bar-visualizer), [Live Waveform](https://ui.elevenlabs.io/docs/components/live-waveform) |
| <img src="media/elevenlabs-ui-vue.webp" width="180" alt="ElevenLabs UI Vue preview"> | [ElevenLabs UI Vue](https://elevenlabs-ui-vue.com/docs/components/orb) — Vue ports of the ElevenLabs orb and bar visualizer · `Orb, Bar Visualizer` · Vue (shadcn-vue registry) · MIT ([source](https://github.com/vuepont/elevenlabs-ui-vue)) — [Orb](https://elevenlabs-ui-vue.com/docs/components/orb), [Bar Visualizer](https://elevenlabs-ui-vue.com/docs/components/bar-visualizer) |
| <img src="media/kokonut-ai-voice.webp" width="180" alt="Kokonut UI — AI Voice preview"> | [Kokonut UI — AI Voice](https://kokonutui.com/docs/components/ai-voice) — Voice input with a scrolling waveform and timer · `AI Voice` · React (shadcn registry) · MIT ([source](https://github.com/kokonut-labs/kokonutui)) |
| <img src="media/livekit-agents-ui.webp" width="180" alt="LiveKit Agents UI preview"> | [LiveKit Agents UI](https://docs.livekit.io/reference/components/agents-ui/component/agent-audio-visualizer-aura) — Agent audio visualizers that react to the agent's audio track and state · `AgentAudioVisualizerAura / Bar / Radial / Grid / Wave` · React (shadcn registry) · Apache-2.0 ([source](https://github.com/livekit/components-js)) — [Aura](https://docs.livekit.io/reference/components/agents-ui/component/agent-audio-visualizer-aura), [Bar](https://docs.livekit.io/reference/components/agents-ui/component/agent-audio-visualizer-bar), [Radial](https://docs.livekit.io/reference/components/agents-ui/component/agent-audio-visualizer-radial), [Source](https://github.com/livekit/components-js/tree/main/packages/shadcn) |
| <img src="media/pipecat-voice-ui-kit.webp" width="180" alt="Pipecat Voice UI Kit preview"> | [Pipecat Voice UI Kit](https://github.com/pipecat-ai/voice-ui-kit) — Bot-audio bar visualizer and orb inside the Pipecat console template · `VoiceVisualizer` · React · BSD-2-Clause |

## Native (iOS/Android/Flutter)

SwiftUI, UIKit, Android, Compose, Flutter and React Native.

| Preview | Entry |
|---|---|
| <img src="media/ai-voice-orb-flutter.webp" width="180" alt="ai_voice_orb preview"> | [ai_voice_orb](https://govindtank.github.io/ai_voice_orb/) — Gemini-Live-style fluid orb with idle, listening, thinking, speaking, error · `AiVoiceOrb` · Flutter · Apache-2.0 ([source](https://github.com/govindtank/ai_voice_orb)) |
| <img src="media/apple-intelligence-glow.webp" width="180" alt="AppleIntelligenceGlowEffect preview"> | [AppleIntelligenceGlowEffect](https://github.com/jacobamobin/AppleIntelligenceGlowEffect) — Siri / Apple Intelligence edge glow for iPhone and Watch · `Glow modifiers` · SwiftUI · MIT |
| <img src="media/audio-waveforms-flutter.webp" width="180" alt="audio_waveforms preview"> | [audio_waveforms](https://pub.dev/packages/audio_waveforms) — Live waveform while recording a voice message · `AudioWaveforms (recorder)` · Flutter · MIT ([source](https://github.com/SimformSolutionsPvtLtd/audio_waveforms)) |
| <img src="media/expo-thinking-orbs.webp" width="180" alt="expo-thinking-orbs preview"> | [expo-thinking-orbs](https://github.com/mahdidavoodi7/expo-thinking-orbs) — Voice-agent orb plus six dotted thinking states · `VoiceOrb, ThinkingOrb` · React Native / Expo · MIT |
| <img src="media/orb-flutter.webp" width="180" alt="orb (Flutter) preview"> | [orb (Flutter)](https://github.com/anirudhsharma392/orb) — Multicoloured assistant orb that reacts while listening · `Orb` · Flutter · MIT |
| <img src="media/orbmotion.webp" width="180" alt="OrbMotion preview"> | [OrbMotion](https://github.com/valentineRutto/OrbMotionKMPLibrary) — Dotted orb animations for AI assistant and agent states · `Orb composables` · Kotlin Multiplatform / Compose · MIT |
| <img src="media/pxsiriwave9.webp" width="180" alt="PXSiriWave9 preview"> | [PXSiriWave9](https://github.com/prscX/PXSiriWave9) — iOS 9 coloured Siri waveform · `PXSiriWave` · iOS (Objective-C) · Apache-2.0 |
| <img src="media/rn-audio-waveform.webp" width="180" alt="react-native-audio-waveform preview"> | [react-native-audio-waveform](https://github.com/SimformSolutionsPvtLtd/react-native-audio-waveform) — Live recording waveform in a chat composer · `Waveform (live mode)` · React Native · MIT |
| <img src="media/rn-magic-orb.webp" width="180" alt="react-native-magic-orb preview"> | [react-native-magic-orb](https://github.com/Ungkarl/react-native-magic-orb) — Apple-Intelligence-style living orb for AI assistants · `MagicOrb` · React Native (Skia + Reanimated) · MIT |
| <img src="media/siri27.webp" width="180" alt="Siri27SiriAnimation preview"> | [Siri27SiriAnimation](https://github.com/WillSuo-Github/Siri27SiriAnimation) — iOS 27 Siri animation: dots gather into a colour glow · `Siri view` · SwiftUI + Metal · MIT |
| <img src="media/siri-wave-flutter.webp" width="180" alt="siri_wave preview"> | [siri_wave](https://halildurmus.github.io/siri_wave/) — iOS 7 and iOS 9 Siri waveforms · `SiriWaveform` · Flutter · BSD-3-Clause ([source](https://github.com/halildurmus/siri_wave)) |
| <img src="media/siriwave-swift.webp" width="180" alt="SiriWave (Swift) preview"> | [SiriWave (Swift)](https://github.com/mapo80/SiriWave) — Swift port of the iOS 9 Siri waveform · `SiriWaveView` · iOS (Swift) · MIT |
| <img src="media/swiftsiriwaveformview.webp" width="180" alt="SwiftSiriWaveformView preview"> | [SwiftSiriWaveformView](https://github.com/alankarmisra/SwiftSiriWaveformView) — Siri (iOS 7) waveform driven by mic level · `SwiftSiriWaveformView` · UIKit (Swift) · MIT |
| <img src="media/thinkingorbs-swiftui.webp" width="180" alt="ThinkingOrbs (SwiftUI) preview"> | [ThinkingOrbs (SwiftUI)](https://github.com/haplollc/ThinkingOrbs) — Dotted 3D thinking orbs: working, searching, listening, composing · `ThinkingOrb` · SwiftUI · MIT |
| <img src="media/voiceripple.webp" width="180" alt="VoiceRipple preview"> | [VoiceRipple](https://github.com/wotomas/VoiceRipple) — Record button whose ripple grows with the user's voice · `VoiceRippleView` · Android (Java) · Apache-2.0 |
| <img src="media/waveformview-ios.webp" width="180" alt="WaveformView-iOS preview"> | [WaveformView-iOS](https://github.com/jyunderwood/WaveformView-iOS) — Siri-style waveform that follows the microphone while recording · `WaveformView` · UIKit (Swift) · MIT |
| <img src="media/zlsinuswaveview.webp" width="180" alt="ZLSinusWaveView preview"> | [ZLSinusWaveView](https://github.com/zhxnlai/ZLSinusWaveView) — Siri-like voice wave driven by mic input · `ZLSinusWaveView` · iOS (Objective-C, EZAudio) · BSD-3-Clause |

## Layers

Projects that build on the kits above.

| Preview | Entry |
|---|---|
| <img src="media/ice-orb.webp" width="180" alt="ice-orb preview"> | [ice-orb](https://kvnloo.github.io/ice-orb/demo/) — Calm ice sphere with idle, listening, thinking, talking and lane orbits · `IceOrb` · Web (canvas) · MIT ([source](https://github.com/kvnloo/ice-orb)) |
| <img src="media/thinking-orbs-kvnloo.webp" width="180" alt="thinking-orbs (kvnloo fork) preview"> | [thinking-orbs (kvnloo fork)](https://github.com/kvnloo/thinking-orbs) — Fork of Thinking Orbs used as the orb engine for lanes-kit · `ThinkingOrb + engine` · React · MIT |
| <img src="media/lanes-kit.webp" width="180" alt="lanes-kit preview"> | [lanes-kit](https://kvnloo.github.io/lanes-kit/demo/) — Helper-model lanes orbiting a voice orb, a results blackboard and a council, on top of thinking-orbs or ice-orb; 7 themes and a phone layout · `LanesPanel, LaneOrbit, BlackboardFeed` · Framework-free JS · MIT ([source](https://github.com/kvnloo/lanes-kit)) |

## Machine-readable list

[`data/libraries.json`](data/libraries.json) (v2) has every entry with component, licence, stars, last commit, `evidence_image`, `evidence_note` and `verified_at`.

## Contributing

See [contributing.md](contributing.md). New entries need a link to a frame that shows the voice animation.
