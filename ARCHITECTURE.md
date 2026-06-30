# JarvisAI Architecture

## High-Level Overview

Clean Architecture + MVVM
- Presentation → Domain → Data
- Hilt DI throughout
- Repository pattern for memory & AI services

## Core Modules

1. **Voice Layer** (`core/services/VoiceService`)
   - Foreground service for continuous listening
   - VAD + Wake-word stub
   - Streaming response ready

2. **Memory Engine** (`data/local/`)
   - Room database: MemoryEntity (conversations, goals, preferences, routines)
   - Episodic + Semantic memory ready for expansion

3. **Agent System** (`core/agents/`)
   - PlannerAgent
   - ExecutorAgent
   - MemoryAgent
   - SafetyAgent
   - (Future) VisionAgent

4. **UI Layer**
   - Jetpack Compose + Material 3
   - Animated AI Orb with holographic effects
   - Real-time status indicators

5. **Automation**
   - AccessibilityService hook prepared
   - WorkManager for scheduled routines

## Security & Privacy

- Encrypted Room DB (future: SQLCipher)
- DataStore for encrypted API keys
- Biometric + Privacy dashboard stub

## Performance Targets

- Cold start < 2s
- Smooth 60fps Compose animations
- Foreground service battery-optimized

This architecture supports full plug-and-play LLM providers, local TFLite models, and advanced multi-agent orchestration.