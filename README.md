# Awesome Voice Animation Kits [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of voice, orb and agent-presence animation kits, plus layers that extend them.

Voice agents need a face: something that breathes while idle, opens up while listening, churns while thinking and pulses while speaking. This list collects the libraries that draw those states, from single orbs to full realtime voice kits, and the shader, motion and design-tool runtimes underneath them. Every entry was checked against its repository or site; `data/libraries.json` has stars, licence and last-commit dates.

## Contents

- [Voice orbs](#voice-orbs)
- [Waveforms & visualizers](#waveforms--visualizers)
- [Agent presence & thinking indicators](#agent-presence--thinking-indicators)
- [Full voice-agent UI kits](#full-voice-agent-ui-kits)
- [Shaders & blobs](#shaders--blobs)
- [Motion engines for voice states](#motion-engines-for-voice-states)
- [Design-tool runtimes](#design-tool-runtimes)
- [Layers](#layers)
  - [Layering ethos](#layering-ethos)
- [Machine-readable list](#machine-readable-list)
- [Contributing](#contributing)

## Voice orbs

Orbs and glows that show a voice agent idling, listening, thinking and speaking.

- [expo-thinking-orbs](https://github.com/mahdidavoodi7/expo-thinking-orbs) - Dotted thinking indicators plus a voice-agent orb. `React Native / Expo · MIT`
- [grok-bot-emoji](https://github.com/ngocdevv/grok-bot-emoji) - Recreation of the animated Grok bot orb. `React Native Skia + Reanimated · MIT`
- [orb-ui](https://github.com/exprmntl/orb-ui) - Voice orb components with adapters for Vapi, ElevenLabs, LiveKit, Pipecat, OpenAI. `React · MIT`
- [OrbKit](https://github.com/zzzzshawn/orbkit) - 30+ shader orbs that react to idle, thinking and speaking. `React + WebGL (shadcn registry) · MIT`
- [orbloom](https://github.com/rickybharti/orbloom) - Living, voice-reactive glass orb (Grok-voice style). `Vanilla JS / WebGL · MIT`
- [OrbMotion](https://github.com/valentineRutto/OrbMotionKMPLibrary) - Expressive orb animations for AI and agent activity. `Kotlin Multiplatform / Compose · MIT`
- [React Bits](https://github.com/DavidHDev/react-bits) - Animated components incl. Orb, Aurora, Iridescence, Threads backgrounds. `React · MIT + Commons Clause`
- [Voice Glow](https://libraries.dev/voice) - Audio-reactive voice glow, 3 types, idle/listening/speaking states, light & dark. `React · MIT`
- [voice-orb](https://github.com/imuvrays1/voice-orb) - Single audio-reactive orb for voice interfaces. `WebGL2 · MIT`
- [voiceorbs](https://github.com/amunozdev/voiceorbs) - 15+ copy-paste audio-reactive orbs for voice assistants. `React (shadcn registry) · MIT`

## Waveforms & visualizers

Bars, waves and spectra driven by microphone or playback audio.

- [audioMotion-analyzer](https://github.com/hvianna/audioMotion-analyzer) - Real-time high-resolution spectrum analyzer (bars, radial, LED). `Vanilla JS · AGPL-3.0`
- [butterchurn](https://github.com/jberg/butterchurn) - Milkdrop music visualizer in the browser. `WebGL · MIT`
- [Meyda](https://github.com/meyda/meyda) - Audio feature extraction (RMS, spectral centroid, MFCC) for reactive visuals. `Web Audio · MIT`
- [peaks.js](https://github.com/bbc/peaks.js) - Zoomable waveform view with segments and points. `Vanilla JS · LGPL-3.0`
- [react-audio-visualize](https://github.com/samhirtarif/react-audio-visualize) - Live mic bars and recorded-audio waveform. `React · MIT`
- [react-native-audio-waveform](https://github.com/SimformSolutionsPvtLtd/react-native-audio-waveform) - Live recording and playback waveforms. `React Native · MIT`
- [react-siriwave](https://github.com/JoeyKo/react-siriwave) - React wrapper for SiriWave. `React · MIT (npm)`
- [react-voice-visualizer](https://github.com/YZarytskyi/react-voice-visualizer) - Record + live voice waveform visualizer. `React · MIT`
- [SiriWave](https://github.com/kopiro/siriwave) - IOS 9+ and classic Siri waveforms. `Vanilla JS (canvas) · MIT`
- [Tone.js](https://github.com/Tonejs/Tone.js) - Audio framework whose analyser/meter nodes drive audio-reactive visuals. `Web Audio · MIT`
- [voice-change-o-matic](https://github.com/mdn/voice-change-o-matic) - MDN reference: mic waveform and frequency bars. `Web Audio (canvas) · CC0-1.0`
- [wave.js](https://github.com/foobar404/wave.js) - Many audio-reactive canvas animation presets. `Vanilla JS · MIT`
- [wavesurfer.js](https://github.com/katspaugh/wavesurfer.js) - Interactive waveform player, regions, spectrogram, record plugin. `Vanilla JS · BSD-3-Clause`

## Agent presence & thinking indicators

Loaders, spinners and status orbs for agents that are working.

- [cli-spinners](https://github.com/sindresorhus/cli-spinners) - 70+ text spinners incl. braille dots. `JSON / terminal · MIT`
- [dot/matrix](https://icons.icantcode.fyi/) - Library of quiet dot-matrix loaders. `Web · Unspecified`
- [img-fx](https://github.com/Jakubantalik/img-fx) - Image-generation loader and reveal effect. `React · MIT`
- [ldrs](https://github.com/GriffinJohnston/ldrs) - Lightweight animated loaders. `Web components / React · MIT`
- [muload](https://muload.dev) - AI loaders for LLM, agent and streaming UIs with a live customizer. `Web (copy-paste) · See site`
- [prompt-kit](https://github.com/ibelick/prompt-kit) - AI UI parts incl. loaders, thinking bar, reasoning, text shimmer. `React (shadcn) · MIT`
- [SpinKit](https://github.com/tobiasahlin/SpinKit) - Classic CSS loading spinners. `CSS · MIT`
- [Thinking Orbs](https://github.com/Jakubantalik/thinking-orbs) - Dotted thought-orb loading indicators, 9 types, light & dark. `React + portable engine · MIT`
- [thinking-orbs (status orbs)](https://github.com/yogesharc/thinking-orbs) - Agent status orbs: thinking, searching, compacting. `React · MIT`
- [ThinkingOrbs (SwiftUI)](https://github.com/haplollc/ThinkingOrbs) - Native dotted 3D thinking orbs. `SwiftUI · MIT`
- [unicode-braille-animations](https://github.com/ledihildawan/unicode-braille-animations) - Zero-dependency braille loading spinners. `JS / CSS · MIT`

## Full voice-agent UI kits

Component kits, starters and SDKs for complete realtime voice frontends.

- [Aceternity UI](https://ui.aceternity.com/) - Animated components incl. background beams, glowing effects. `React · Custom (free + pro)`
- [agents-kit](https://github.com/agents-ui/agents-kit) - Voice-agent, chat and generative-UI components (LiveKit, ElevenLabs, OrbKit). `React · Non-commercial`
- [assistant-ui](https://github.com/assistant-ui/assistant-ui) - AI chat UI primitives with voice and streaming states. `React · MIT`
- [Daily React](https://github.com/daily-co/daily-react) - Hooks for Daily realtime audio and video. `React · BSD-2-Clause`
- [ElevenLabs UI](https://ui.elevenlabs.io/) - Orb, Waveform, bar visualizer, conversation and voice components. `React (shadcn registry) · MIT`
- [ElevenLabs UI Vue](https://github.com/vuepont/elevenlabs-ui-vue) - Vue port of ElevenLabs UI incl. orb and waveform. `Vue (shadcn-vue) · MIT`
- [Gemini Live API Web Console](https://github.com/google-gemini/live-api-web-console) - Live API starter with audio pulse visualizer. `React · Apache-2.0`
- [Kokonut UI](https://github.com/kokonut-labs/kokonutui) - Components incl. AI voice and AI input animations. `React · MIT`
- [Layercode JS SDK](https://github.com/layercodedev/layercode-js-sdk) - Client for Layercode voice pipelines with amplitude callbacks. `TypeScript · MIT`
- [Liquid AI audio car cockpit](https://github.com/Liquid4All/cookbook/tree/main/examples/audio-car-cockpit) - Local voice-assistant cockpit UI example. `Web · Unspecified`
- [LiveKit agent-starter-react](https://github.com/livekit-examples/agent-starter-react) - Complete voice-agent frontend with agent visualizer. `Next.js · MIT`
- [LiveKit Agents Playground](https://github.com/livekit/agents-playground) - Test UI for LiveKit agents with audio visualizers. `Next.js · Apache-2.0`
- [LiveKit Components](https://github.com/livekit/components-js) - BarVisualizer, agent state, audio tracks for realtime voice agents. `React · Apache-2.0`
- [Magic UI](https://github.com/magicuidesign/magicui) - Animated components incl. orbiting circles, ripple, shimmer. `React · MIT`
- [OpenAI Agents SDK (JS)](https://github.com/openai/openai-agents-js) - Agents SDK with realtime voice agents. `TypeScript · MIT`
- [OpenAI Realtime Agents](https://github.com/openai/openai-realtime-agents) - Multi-agent voice demo on the Realtime API. `Next.js · MIT`
- [OpenAI Realtime Console](https://github.com/openai/openai-realtime-console) - Reference console for the Realtime API with event log and audio. `React · MIT`
- [Pipecat Voice UI Kit](https://github.com/pipecat-ai/voice-ui-kit) - Components, hooks and templates for voice AI apps. `React · BSD-2-Clause`
- [shadcn/ui](https://github.com/shadcn-ui/ui) - Base component system most voice kits ship through. `React · MIT`
- [Ultravox client SDK](https://github.com/fixie-ai/ultravox-client-sdk-js) - Web client for Ultravox realtime voice. `TypeScript · Apache-2.0`
- [Vapi Web SDK](https://github.com/VapiAI/client-sdk-web) - Web client for Vapi voice agents (volume level events for visuals). `TypeScript · MIT (npm)`
- [Vercel AI Elements](https://github.com/vercel/ai-elements) - AI UI components incl. reasoning, shimmer, loader. `React (shadcn) · Apache-2.0`
- [Voicebox](https://github.com/jamiepine/voicebox) - Open-source voice app with live waveform UI (reference app). `Tauri + React · MIT`

## Shaders & blobs

GPU shaders, gradient blobs and 3D engines that most orbs are built on.

- [Canvas UI](https://canvasui.dev/) - WebGL shader effects over real HTML (html-in-canvas). `React / Vue / Svelte / TS · MIT + Commons Clause`
- [drei](https://github.com/pmndrs/drei) - R3F helpers incl. MeshDistortMaterial/MeshWobbleMaterial for blob orbs. `React · MIT`
- [LYGIA](https://github.com/patriciogonzalezvivo/lygia) - Shader function library (noise, SDF, lighting). `GLSL / WGSL · Prosperity 3.0 / Patron`
- [metal-fx](https://github.com/Jakubantalik/metal-fx) - Animated liquid-metal effect for buttons and UI. `React + WebGL · MIT`
- [OGL](https://github.com/oframe/ogl) - Minimal WebGL library used by many orb shaders. `WebGL · Unlicense (npm)`
- [Paper Shaders](https://shaders.paper.design/) - Zero-dependency shaders: mesh gradient, grain, dithering, metaballs, liquid metal. `React / vanilla · Apache-2.0`
- [React Native Skia](https://github.com/wcandillon/react-native-skia) - Skia canvas and runtime shaders for native orbs. `React Native · MIT`
- [React Three Fiber](https://github.com/pmndrs/react-three-fiber) - React renderer for three.js. `React · MIT`
- [ShaderGradient](https://github.com/ruucm/shadergradient) - Moving 3D gradient blobs. `React / Framer / Figma · MIT (npm)`
- [Spektral (formerly Motion GPU)](https://www.motion-gpu.dev/) - Fullscreen WGSL shaders with framework adapters. `WebGPU; React / Svelte / Vue · MIT`
- [three.js](https://github.com/mrdoob/three.js) - 3D engine behind most blob and sphere orbs (TSL shaders). `WebGL / WebGPU · MIT`
- [TypeGPU](https://github.com/software-mansion/TypeGPU) - Type-safe WebGPU; jelly knobs and switches. `WebGPU / TypeScript · MIT`
- [Unicorn Studio SDK](https://www.unicorn.studio/) - Embed no-code WebGL scenes from unicorn.studio. `Vanilla JS · Unspecified`
- [unicornstudio-react](https://github.com/diegopeixoto/unicornstudio-react) - React component for Unicorn Studio scenes. `React · MIT`
- [Vanta.js](https://github.com/tengbao/vanta) - Animated 3D backgrounds (fog, waves, globe). `three.js / p5 · MIT`

## Motion engines for voice states

Animation engines for moving between voice states.

- [Anime.js](https://animejs.com/) - Lightweight animation engine with auto layout. `Vanilla JS · MIT`
- [AutoAnimate](https://github.com/formkit/auto-animate) - Zero-config enter/leave/move transitions. `JS / React / Vue · MIT`
- [cube-motion](https://www.cube-motion.dev/) - Four decided motions with no dials. `JS · MIT`
- [GSAP](https://github.com/greensock/GSAP) - Timeline animation platform. `Vanilla JS · GSAP Standard (no charge)`
- [Motion](https://github.com/motiondivision/motion) - Springs, layout and gesture animation (formerly Framer Motion). `React / JS / Vue · MIT`
- [react-spring](https://github.com/pmndrs/react-spring) - Spring-physics animation. `React · MIT`
- [Reanimated](https://github.com/software-mansion/react-native-reanimated) - UI-thread animations for native voice states. `React Native · MIT`
- [Remotion](https://github.com/remotion-dev/remotion) - Programmatic video for rendering voice-state films. `React · Remotion License`
- [Theatre.js](https://github.com/theatre-js/theatre) - Keyframe editor and sequencer for web animation. `JS / R3F · Apache-2.0`
- [transitions.dev](https://transitions.dev/) - 43+ crafted UI transitions packaged as an agent skill. `CSS / agent skill · Transitions.dev License`

## Design-tool runtimes

Runtimes that play animations built in Rive or Lottie tools.

- [dotLottie web](https://github.com/LottieFiles/dotlottie-web) - DotLottie player with state machines. `JS / WASM · MIT`
- [lottie-react-native](https://github.com/lottie-react-native/lottie-react-native) - Native Lottie player. `React Native · Apache-2.0`
- [lottie-web](https://github.com/airbnb/lottie-web) - After Effects animations rendered from JSON. `Vanilla JS · MIT`
- [Lottielab](https://www.lottielab.com/) - Browser Lottie editor and exporter. `Web editor · Proprietary (SaaS)`
- [Rive (web runtime)](https://rive.app/) - State-machine animations (listening/thinking/speaking orbs). `WASM / JS · MIT`
- [rive-react](https://github.com/rive-app/rive-react) - React runtime for Rive state machines. `React · MIT`
- [text-to-lottie](https://github.com/diffusionstudio/lottie) - Skill + harness that generates Lottie animations with coding agents. `Agent skill · MIT`

## Layers

Kits that do not replace a base library but add capabilities on top of one.

### Layering ethos

A layer adds capabilities (lanes, a blackboard, a council of helper models) without restyling the base kit. Each adapter keeps the base library's own look, motion and API idioms: an orb from Thinking Orbs still moves like Thinking Orbs, an ElevenLabs orb still takes ElevenLabs props, and the layer only draws around it. If a feature needs the base to change, it goes upstream to that library, not into the layer.

- [thinking-orbs (kvnloo fork)](https://github.com/kvnloo/thinking-orbs) - Fork of Thinking Orbs used as the base engine for the layered kits. `React + portable engine · MIT`
- [ice-orb](https://github.com/kvnloo/ice-orb) - Radial ice-blue voice orb: two glows, drifting specks, breathing, listening rings, optional comet-tail lane orbits. [Demo](https://kvnloo.github.io/ice-orb/demo/). `Framework-free · MIT`
- **lanes-kit** (coming soon) - Layer: lanes, blackboard and council UI on top of any orb library via adapters. `Framework-free (ES module)`

## Machine-readable list

[`data/libraries.json`](data/libraries.json) lists every entry with `name`, `url`, `repo`, `category`, `framework`, `licence`, `stars`, `last_commit`, `renders`, `source` (`bookmark`, `web` or `kevin`), `bookmark_url` (the public post that surfaced it, if any) and `verified_at`. Star counts and dates are a snapshot from the verification date.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.

---

Curated with an AI agent, reviewed by the owner. Licensed [CC0 1.0](LICENSE).
