# Welcome to the CALL-E Android SDK Wiki 📱

Welcome to the official developer wiki for **`calle-android-sdk`** — the native Kotlin SDK for integrating [CALL-E](https://heycall-e.com) AI voice call agents into Android and Wear OS applications.

---

## 📚 Table of Contents

- [Quickstart Guide](https://github.com/Baklolman69/calle-android-sdk#2-minute-quick-integration-guide)
- [API Reference & Models](https://github.com/Baklolman69/calle-android-sdk/blob/main/CALLE-ANDROID-SDK.md)
- [Security & Architecture](https://github.com/Baklolman69/calle-android-sdk/blob/main/CALLE-ANDROID-SDK.md#security-architecture-production-guidance)
- [Wear OS Guidelines](https://github.com/Baklolman69/calle-android-sdk/blob/main/CALLE-ANDROID-SDK.md#wear-os-support--guidelines)
- [Privacy Policy](https://github.com/Baklolman69/calle-android-sdk/blob/main/PRIVACY.md)
- [Community Discussions](https://github.com/Baklolman69/calle-android-sdk/discussions)

---

## 🚀 Key Capabilities in v2.1.0

1. **CALL-E V2 API Integration (`POST /v2/calls`)**: Asynchronous HTTP 202 execution with automatic `Idempotency-Key` headers.
2. **Structured Scalar Schemas (`ResultSchema`)**: Closed JSON schemas with strict scalar extraction (`summary`, `task_completed`).
3. **Reactive Polling (`pollCallStatus`)**: Real-time Flow adhering to the V2 rule (`result_status != PENDING`).
4. **Lifecycle Events Streaming (`pollCallEvents`)**: Live streaming of callee speech, ringing, and completion events.
5. **Hardware-Backed AES-256 Storage**: Secure credential storage backed by Android Keystore with zero plaintext fallback.
6. **Drop-in Jetpack Compose UI**: Animated `CallEStatusBadge` for instant visual state rendering.
