# GILLA — Preliminary Technical Audit for Meta Quest

**Project type:** Documentation of research and static review of an Android/Unity APK  
**Preparation date:** December 23, 2026  
**Last updated:** December 25, 2026  
**Android package:** `com.playgilla.gilla`  
**Declared version:** `0.1.0`  
**Code version (`versionCode`):** `513271` (previously inspected static APK; live Quest installation reports `515899` — see [Section 82](#82-quest-3s-runtime-snapshot-and-gilla-package-audit-december-25-2026))  
**Reference device:** Meta Quest 3S  
**Status:** Expanded static review including Android, Unity SerializedFiles, IL2CPP, native ARM64 ELF inspection, GILLA/LIV audio and streaming interfaces, GILLA integrity/moderation registrations, Meta Device Application Integrity SDK references, and instruction-level reconstruction of selected GMW routines; no exploitable vulnerability has been confirmed.

[![Status](https://img.shields.io/badge/status-preliminary%20research-orange)](#analysis-status)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Meta%20Quest-blue)](#3-apk-identification-and-extracted-files)
[![Engine](https://img.shields.io/badge/engine-Unity-black)](#4-observed-general-architecture)

> **Independent documentation project.** This repository organizes technical observations made while reviewing a copy of the application available for analysis. It is not an official GILLA product and does not represent its developers. It does not contain the APK, private keys, credentials, or tools for accessing third-party accounts or services.

### Analysis status

- **Type:** Preliminary static analysis and artifact-level native binary review.
- **Scope:** Android manifest and Java wrapper, Unity data files and serialized-object inventories, initialization registry, assembly inventory, IL2CPP metadata, ARM64 ELF libraries, GILLA integrity/moderation class registrations, Meta Device Application Integrity references and native exports, LIV/LCK telemetry endpoints, native microphone capture, Opus/WebRTC capabilities, LIV/LCK encoder, Echo Buffer and RTMP interfaces, dynamic relocations, GMW initialization and GOT interception, all three file-opening wrappers (`open`, `openat`, and `fopen`), APK path resolution, ZIP-entry reading, `GMW1` validation, metadata delivery through `memfd`, and static reconstruction of the cryptographic processing routines.
- **Confirmed vulnerabilities:** None as of December 25, 2026. The latest Quest 3S runtime checks identified configuration and process observations, not a demonstrated exploit.
- **Next objective:** Obtain authorized source/method-body evidence or benign runtime traces to determine whether GILLA invokes Meta integrity APIs and how its own integrity, movement, network, item, and moderation components behave. APK signing-block/certificate binding and server-side validation also remain unresolved.

### About this repository

This README is intended for the root of a GitHub repository. Device-specific local paths have been replaced with relative paths. Before publishing, verify that the hashes, fingerprints, and any included identifiers are approved for disclosure. Values whose context could not be established are omitted or marked as redacted.

> **Important notice:** This document consolidates information obtained from the APK manifest, decompiled Java classes, Unity SerializedFiles and object inventories, initialization metadata, assembly inventories, IL2CPP metadata, native ARM64 ELF libraries (including microphone, audio-processing, LIV/LCK recording and streaming components), compiler notes, hashes, and certificate details shared during the inspection. It is not a complete audit or penetration test. No real servers, user accounts, or third-party devices were tested. Hypotheses are explicitly marked and must not be interpreted as confirmed vulnerabilities.

---

## Table of Contents

### Overview and original findings

1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [APK Identification and Extracted Files](#3-apk-identification-and-extracted-files)
4. [Observed General Architecture](#4-observed-general-architecture)
5. [AndroidManifest.xml](#5-androidmanifestxml)
6. [GILLA-Specific Android Components](#6-gilla-specific-android-components)
7. [Unity, IL2CPP, and Metadata](#7-unity-il2cpp-and-metadata)
8. [Unity Initialization Registry](#8-unity-initialization-registry)
9. [Assembly Inventory](#9-assembly-inventory)
10. [Startup Configuration and OpenXR](#10-startup-configuration-and-openxr)
11. [Audio, Microphone, and Bluetooth](#11-audio-microphone-and-bluetooth)
12. [Networking, Multiplayer, and External Services](#12-networking-multiplayer-and-external-services)
13. [Signing Certificate](#13-signing-certificate)
14. [Other Resources and Helper Classes](#14-other-resources-and-helper-classes)
15. [Additional UUID Found](#15-additional-uuid-found)
16. [Security Assessment by Area](#16-security-assessment-by-area)
17. [Findings, Observations, and Open Questions](#17-findings-observations-and-open-questions)
18. [Recommended Next Steps](#18-recommended-next-steps)
19. [Conclusion](#19-conclusion)

### Extended technical analysis

20. [Android Component Boundary Review](#20-android-component-boundary-review)
21. [Detailed OBB Guard Review Model](#21-detailed-obb-guard-review-model)
22. [Unity Activity and Application Lifecycle](#22-unity-activity-and-application-lifecycle)
23. [Gallery and MediaStore Data Handling](#23-gallery-and-mediastore-data-handling)
24. [IL2CPP and Native-Code Boundary Review](#24-il2cpp-and-native-code-boundary-review)
25. [FMOD Audio Pipeline: Detailed Review](#25-fmod-audio-pipeline-detailed-review)
26. [Photon AudioInAEC and Voice Pipeline](#26-photon-audioinaec-and-voice-pipeline)
27. [Multiplayer Trust Boundaries](#27-multiplayer-trust-boundaries)
28. [Integrity, Moderation, and Abuse-Prevention Review](#28-integrity-moderation-and-abuse-prevention-review)
29. [Privacy and Data-Flow Assessment](#29-privacy-and-data-flow-assessment)
30. [OpenXR and Quest Runtime Review](#30-openxr-and-quest-runtime-review)
31. [Build Provenance and Artifact Verification](#31-build-provenance-and-artifact-verification)
32. [Risk Rating and Evidence Confidence](#32-risk-rating-and-evidence-confidence)
33. [Expanded Evidence Ledger](#33-expanded-evidence-ledger)
34. [Authorized Test Plan](#34-authorized-test-plan)
35. [Reproducibility and Evidence Preservation](#35-reproducibility-and-evidence-preservation)
36. [GitHub Repository Maintenance](#36-github-repository-maintenance)
37. [Open Questions and Evidence Requests](#37-open-questions-and-evidence-requests)
38. [Glossary](#38-glossary)
39. [Finding Report Template](#39-finding-report-template)
40. [Unity SerializedFile Investigation with UnityDataTool](#40-unity-serializedfile-investigation-with-unitydatatool)
41. [`MonoScript`, `MonoBehaviour`, and Script Reference Model](#41-monoscript-monobehaviour-and-script-reference-model)
42. [Unity Data Directory Inventory and Relationships](#42-unity-data-directory-inventory-and-relationships)
43. [Expanded Correlation of the Runtime Registry and Serialized Data](#43-expanded-correlation-of-the-runtime-registry-and-serialized-data)
44. [More Detailed Review Map for GILLA-Specific Class Families](#44-more-detailed-review-map-for-gilla-specific-class-families)
45. [Defensive Threat Model and Trust Boundaries](#45-defensive-threat-model-and-trust-boundaries)
46. [Expanded Evidence Standards for Security Claims](#46-expanded-evidence-standards-for-security-claims)
47. [Additional Prioritized Review Matrix](#47-additional-prioritized-review-matrix)
48. [PowerShell Evidence Collection Cookbook](#48-powershell-evidence-collection-cookbook)
49. [Corrections and Clarifications to Preserve in Future Updates](#49-corrections-and-clarifications-to-preserve-in-future-updates)
50. [Change Log and Current State](#50-change-log-and-current-state)
51. [Latest Evidence Snapshot and Confidence Model](#51-latest-evidence-snapshot-and-confidence-model)
52. [Updated Runtime Initialization Register: Security-Relevant Components](#52-updated-runtime-initialization-register-security-relevant-components)
53. [Consolidated SerializedFile and TypeTree Results](#53-consolidated-serializedfile-and-typetree-results)
54. [Native ARM64 ELF Investigation: Scope and Artifact Identity](#54-native-arm64-elf-investigation-scope-and-artifact-identity)
55. [`libil2cpp.so`: ELF Header, Imports, and Dynamic Symbols](#55-libil2cppso-elf-header-imports-and-dynamic-symbols)
56. [`libgmw.so`: ELF Structure, Dependencies, and Imported Functions](#56-libgmwso-elf-structure-dependencies-and-imported-functions)
57. [GMW Metadata-Handling Strings and Their Evidentiary Meaning](#57-gmw-metadata-handling-strings-and-their-evidentiary-meaning)
58. [Native Memory and Linker-Security Observations](#58-native-memory-and-linker-security-observations)
59. [Compiler and Android Build-Note Comparison](#59-compiler-and-android-build-note-comparison)
60. [Updated SHA-256 Evidence Manifest](#60-updated-sha-256-evidence-manifest)
61. [Reproducible PowerShell Commands for the Native Review](#61-reproducible-powershell-commands-for-the-native-review)
62. [Revised Findings, Limitations, and Defensive Review Priorities](#62-revised-findings-limitations-and-defensive-review-priorities)
63. [Native Investigation Change Log and Updated Status Matrix](#63-native-investigation-change-log-and-updated-status-matrix)
64. [Public Developer Attribution and Corporate Record](#64-public-developer-attribution-and-corporate-record)
65. [GillaMetaWrap Instruction-Level Analysis: Initializer and Module Discovery](#65-gillametawrap-instruction-level-analysis-initializer-and-module-discovery)
66. [Dynamic Relocation Scan and Selected IL2CPP GOT Entries](#66-dynamic-relocation-scan-and-selected-il2cpp-got-entries)
67. [GMW GOT-Slot Update Helper and Memory-Permission Handling](#67-gmw-got-slot-update-helper-and-memory-permission-handling)
68. [The `open` Wrapper and Metadata-Path Recognition](#68-the-open-wrapper-and-metadata-path-recognition)
69. [ARM64 Cache-Coherency Helper at `0x63d0`](#69-arm64-cache-coherency-helper-at-0x63d0)
70. [Consolidated GillaMetaWrap Control-Flow Model and Security Review](#70-consolidated-gillametawrap-control-flow-model-and-security-review)
71. [Latest Reproducible Commands, Evidence Ledger, and Change Log](#71-latest-reproducible-commands-evidence-ledger-and-change-log)
72. [GillaMetaWrap Metadata Pipeline: Wrappers, APK Resolution, Container Validation, and Cryptography](#72-gillametawrap-metadata-pipeline-wrappers-apk-resolution-container-validation-and-cryptography)
73. [GillaMetaWrap Context Interpreter, Constant Pool, and APK Signing-Block Binding](#73-gillametawrap-context-interpreter-constant-pool-and-apk-signing-block-binding)
74. [Player Movement / VR Locomotion — String-Scan Findings](#74-player-movement--vr-locomotion--string-scan-findings-december-23-2026)
75. [Officially Documented Player Locomotion — Arm-Based Movement](#75-officially-documented-player-locomotion--arm-based-movement-december-24-2026)
76. [GILLA Script Registry, XR Metadata, and Network Prefab Catalogue](#76-gilla-script-registry-xr-metadata-and-network-prefab-catalogue-december-24-2026)
77. [Android Permissions, Photon Voice, OpenXR Feature Flags, and Input Actions](#77-android-permissions-photon-voice-openxr-feature-flags-and-input-actions-december-24-2026)
78. [Native Microphone, Opus/WebRTC, LIV/LCK Recording, Echo Buffer, and RTMP Interfaces](#78-native-microphone-opuswebrtc-livlck-recording-echo-buffer-and-rtmp-interfaces-december-24-2026)
79. [GILLA Serialized Object Inventory, Script References, and Bundle Observations](#79-gilla-serialized-object-inventory-script-references-and-bundle-observations-december-24-2026)
80. [GILLA Anticheat, Meta Device Application Integrity, and Native Telemetry Findings](#80-gilla-anticheat-meta-device-application-integrity-and-native-telemetry-findings-december-24-2026)
81. [AssetRipper MonoScript Validation and Expanded GILLA Component Inventory](#81-assetripper-monoscript-validation-and-expanded-gilla-component-inventory-december-25-2026)
82. [Quest 3S Runtime Snapshot and GILLA Package Audit](#82-quest-3s-runtime-snapshot-and-gilla-package-audit-december-25-2026)

### Appendices

- [Appendix A: Identified GILLA Classes](#appendix-a-identified-gilla-classes)
- [Appendix B: Shared Assembly Inventory](#appendix-b-shared-assembly-inventory)
- [Appendix C: Hashes and Local References](#appendix-c-hashes-and-local-references)
- [Appendix D: Component Review Checklists](#appendix-d-component-review-checklists)
- [Appendix E: Runtime Initialization Register Notes](#appendix-e-runtime-initialization-register-notes)
- [Appendix F: Assembly Families and Review Focus](#appendix-f-assembly-families-and-review-focus)
- [Appendix G: Evidence Handling Checklist](#appendix-g-evidence-handling-checklist)

---

## 1. Executive Summary

The inspected APK belongs to an Android virtual-reality application called GILLA, with the package identifier `com.playgilla.gilla`. The manifest and shared files indicate an application based on **Unity**, integrated with **OpenXR**, and declaring support for several Meta Quest headsets. The assembly inventory lists components from **Photon Fusion**, **Photon Realtime**, **Photon Voice**, **PlayFab**, **FMOD**, **LIV**, and multiple Unity libraries.

The following relevant elements were identified during the review:

- An Android main activity named `com.gilla.guard.GillaGameActivity`, derived from `UnityPlayerGameActivity`.
- An Android provider named `com.gilla.guard.GillaObbGuard`, which is not exported. Its shared implementation deletes files found in OBB directories.
- Java integration code for Unity, FMOD, and Photon audio.
- A GILLA gallery class that saves images and videos to the device gallery.
- A `global-metadata.dat` file whose observed header is `GMW1`, rather than the usual header of standard IL2CPP metadata.
- A Unity initialization registry containing many GILLA-specific class names, including `GillaIntegrity`, `GillaNetGuard`, `GillaModeration`, `GillaMoveCheck`, `GillaVoiceChat`, and `GillaSceneGuard`.
- An assembly inventory containing `Assembly-CSharp.dll`, `Fusion.Runtime.dll`, `Photon.Realtime.dll`, `PhotonVoice.dll`, `PlayFab.dll`, `Unity.XR.OpenXR.dll`, and other modules.
- The decoded Android binary manifest contains formal permission elements for `INTERNET`, `ACCESS_NETWORK_STATE`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, and the two OpenXR permissions `org.khronos.openxr.permission.OPENXR` and `org.khronos.openxr.permission.OPENXR_SYSTEM`.
- ARM64 IL2CPP strings include Photon Fusion/Realtime/Voice assemblies and microphone-capture entry points (`microphone_capture_new`, `microphone_capture_start`, `microphone_capture_get_audio`, `microphone_capture_stop`, and `microphone_capture_free`), alongside Unity microphone APIs. These establish included capture/voice infrastructure, not proof of a live transmission in a session.
- The assembly inventory also includes `LIV.NativeAudioBridge.dll`, `LIV.LCK.dll`, `LIV.LCK.Streaming.dll`, and `LIV.LCKCore.dll`; native LCK libraries expose encoder, muxer, Echo Buffer, and RTMP-streaming interfaces. These are static capability findings, not proof that recording or streaming is enabled during gameplay.
- The serialized Android XR configuration links `XRGeneralSettings` to `XRManagerSettings` and `OpenXRLoader`; three of 22 inspected OpenXR feature components have their serialized `m_enabled` flag set to `1`: `MetaQuestFeature`, `FoveatedRenderingFeature`, and `OculusTouchControllerProfile`.
- `InputSystem_Actions` contains a `Player` action map and generic XR controller bindings, including primary axis/action, trigger, secondary button, tracked-device position, and tracked-device orientation. A consuming `PlayerInput` component was not identified in the inspected `globalgamemanagers.assets`.
- An X.509 v3 signing certificate with subject `CN=Gilla, O=Gilla`, a 2048-bit RSA public key, and a `SHA256withRSA` signature algorithm.
- Instruction-level evidence that `libgmw.so` resolves `open`, `openat`, and `fopen`, locates `libil2cpp.so`, scans its dynamic relocations for those symbols, and updates selected GOT slots.
- A disassembled `open` replacement that recognizes read-only requests for paths ending in `global-metadata.dat` and routes them to a dedicated metadata helper.
- Follow-up instruction-level review of the `openat` and `fopen` replacements, the APK path resolver, the embedded ZIP metadata reader, the `GMW1` container checks, and the `memfd` delivery path.
- Static evidence of SHA-256, an HMAC-SHA256-style primitive, a HKDF-style SHA-256 expansion pattern, and a ChaCha20-Poly1305-compatible authenticated-decryption construction; exact protocol conformance and certificate binding are not yet established.

**Security result so far:** no path has been demonstrated that would let an attacker access an account, control a session, execute code on a device, or take control of a server. The reviewed files identify areas that deserve further investigation, but the presence of a library, a class name such as `GillaNetGuard`, or an Android permission does not by itself constitute a vulnerability.

### Status overview

| Area | Current status | What is still needed |
|---|---|---|
| Android manifest | Permission elements decoded from binary AXML; core network/audio/OpenXR permissions identified | Verify final merged manifest behavior and runtime permission grants on a test device |
| Main activity | Java code reviewed | Review interaction with Unity and lifecycle handling |
| OBB provider | Java code reviewed | Check paths, edge cases, and behavior on a test device |
| Unity / IL2CPP | Unity `6000.5.2f1`; ARM64 ELF libraries inspected; custom GMW metadata path strongly indicated | Recover implementation-level evidence for metadata loading and selected managed/native methods |
| Game integrity | Class names identified | Inspect `GillaIntegrity` and `GillaSceneGuard` implementations |
| Networking / multiplayer | Dependencies identified | Review server validation, authentication, and session configuration |
| XR / controllers | Serialized Android OpenXR chain found; 3/22 inspected feature flags set to `1`; Oculus Touch profile enabled | Verify successful loader startup and actual controller/feature behavior on Quest hardware |
| Voice / microphone | `RECORD_AUDIO` declared; Photon Voice/Fusion assemblies, native capture strings, and GILLA voice class names identified | Trace runtime permission grant, capture activation, push-to-talk/mute behavior, and sample destination |
| Certificate | Certificate details shared | Compare fingerprint with a known official APK and verify the signature locally |
| Live servers | Not tested | Authorized, limited testing in a controlled environment |

---

## 2. Scope and Methodology

This review is based on information shared during the inspection. Publishing this document does not imply affiliation with GILLA, authorization from the system owner, or endorsement by GILLA. Any additional testing must have the system owner's explicit permission.

The review used the following information:

1. APK details and files extracted on Windows.
2. Excerpts from `AndroidManifest.xml`.
3. Java code decompiled with JADX.
4. Android resource identifiers.
5. Unity metadata and configuration files.
6. The Unity runtime initialization registry.
7. The managed assembly inventory.
8. Details from an X.509 signing certificate.

The original GILLA C# source code was not available, nor was there a verified reconstruction of `Assembly-CSharp`. No server responses, traffic traces, backend rules, internal vendor documentation, or independently obtained official APK were provided for comparison.

### What “static review” means

Static review means examining files and code without running the game or launching tests against its services. It is useful for identifying permissions, components, dependencies, code paths, and potential programming errors. By itself, it cannot prove that a flaw is exploitable under real-world conditions.

### Classification used in this document

- **Observed:** Explicitly present in a shared excerpt, file, or data item.
- **Reasonable inference:** A likely interpretation based on names or structure, not yet confirmed against the implementation.
- **Pending:** Requires additional files, context, or an authorized test.
- **Not demonstrated:** There is not enough evidence to make the claim.
- **Confirmed vulnerability:** Used only when reproducible evidence of the flaw and its impact exists. That threshold has not been reached so far.

---

## 3. APK Identification and Extracted Files

### 3.1 Application identification

| Field | Observed value |
|---|---|
| Visible name / identifier | GILLA |
| Package name | `com.playgilla.gilla` |
| `versionName` | `0.1.0` |
| `versionCode` | `513271` |
| `minSdkVersion` | `29` |
| `targetSdkVersion` | `34` |
| Platform | Android / Horizon OS |
| Engine | Unity |
| Declared devices | Quest 2, Quest Pro, Quest 3, and Quest 3S |

The version identifiers come from the shared manifest. This version has not been cross-checked against an official distribution listing.

### 3.2 Local location and file size

The APK was obtained from the headset using ADB. The original local path is omitted so this README does not publish personal directory names.

Shared data:

- Size: `928394551` bytes, approximately 928 MB in decimal units.
- APK SHA-256: `176C4E75EDCECADB760935D9CEFE66551A58C0877C7EB596F509A88A4A961380`.

The APK was extracted locally using 7-Zip. The local machine path is omitted from this public documentation.

### 3.3 `global-metadata.dat` details

Observed relative path inside the APK:

```text
assets/bin/Data/Managed/Metadata/global-metadata.dat
```

Shared data:

- Size: `15,976,196` bytes.
- SHA-256: `3E89EC6B99C7E66F2DBF555F37D0FD46C7B023607B15F1B2E81671619F20A123`.
- First eight bytes: `47-4D-57-31-01-00-00-00`.
- Initial ASCII representation: `GMW1` followed by control bytes.

The observed header does not match the usual header of standard IL2CPP metadata (`AF-1B-B1-FA`). Il2CppDumper returned:

```text
System.IO.InvalidDataException:
ERROR: Metadata file supplied is not valid metadata file.
```

This result establishes that the file was not accepted as a standard metadata file by that tool. **It does not establish by itself** whether the content is encrypted, compressed, packaged in a custom container, wrapped in a proprietary format, or transformed in another way. The byte dump looked unreadable when interpreted as text because the file contains binary data, not ordinary readable text.

**Preservation recommendation:** keep an untouched, read-only original copy. Do not modify the header or replace `GMW1` with another signature. Changing identification bytes does not convert an unknown format into valid IL2CPP metadata and destroys evidence about the original file.

### 3.4 Native libraries found

The following files were reported under `lib/arm64-v8a/`:

- `libil2cpp.so`
- `libunity.so`
- `libmain.so`

These libraries are consistent with an Android Unity application using IL2CPP. The presence of `libil2cpp.so` and `global-metadata.dat` indicates that a significant part of the managed runtime/code is represented through native IL2CPP components, but does not reveal the behavior of individual functions.

---

## 4. Observed General Architecture

The structure suggested by the shared files can be summarized as follows:

```text
GILLA (com.playgilla.gilla)
│
├── Android / Horizon OS
│   ├── GillaGameActivity
│   ├── GillaObbGuard
│   ├── Android permissions
│   └── Android resources and themes
│
├── Unity Runtime
│   ├── libunity.so
│   ├── libil2cpp.so
│   ├── libmain.so
│   ├── global-metadata.dat (format not recognized by Il2CppDumper)
│   └── UnityEngine.* modules
│
├── Game-specific code
│   └── Assembly-CSharp.dll (listed in the inventory)
│       ├── GillaIntegrity
│       ├── GillaNetGuard
│       ├── GillaModeration
│       ├── GillaVoiceChat
│       ├── GillaSceneGuard
│       ├── GillaMoveCheck
│       └── many other Gilla* classes
│
├── Networking / multiplayer
│   ├── Photon Fusion
│   ├── Photon Realtime
│   ├── Photon Voice
│   ├── Fusion Sockets / Realtime
│   ├── PlayFab
│   ├── websocket-sharp
│   └── NanoSockets
│
├── Audio
│   ├── FMOD
│   └── Photon AudioInAEC / AppRTC audio
│
└── XR / Quest / capture
    ├── OpenXR
    ├── Oculus Platform
    ├── LIV
    └── Unity XR Management
```

This is a conceptual representation of the inventory. It does not imply that all components run simultaneously or that every library feature is active in every session.

---

## 5. AndroidManifest.xml

### 5.1 Main data

The shared manifest contains, among other values:

- `package="com.playgilla.gilla"`.
- `versionCode="513271"`.
- `versionName="0.1.0"`.
- `minSdkVersion="29"`.
- `targetSdkVersion="34"`.
- Metadata related to Horizon OS.
- Declared compatibility with Quest 2, Quest Pro, Quest 3, and Quest 3S devices.

### 5.2 Observed permissions

The following permissions or permission groups were identified in the shared excerpts:

| Permission / area | Likely use | Security observation |
|---|---|---|
| `INTERNET` | Communication with online services | Normal for an online game; does not identify a destination or a risk by itself |
| `ACCESS_NETWORK_STATE` | Checking network state | Connectivity inspection permission |
| `RECORD_AUDIO` | Microphone capture | Consent and capture lifecycle should be reviewed |
| `MODIFY_AUDIO_SETTINGS` | Configuring audio routes or parameters | Consistent with voice and VR audio |
| OpenXR-related permissions | Virtual reality integration | Must be interpreted together with the XR plugin and components |

The game should not be assumed to listen continuously just because it declares `RECORD_AUDIO`. To determine actual usage, the capture calls, microphone activation controls, and data flow must be traced.

#### December 24, 2026 — decoded AXML permission elements

The binary `AndroidManifest.xml` was decoded sufficiently to enumerate the `name` attributes of `uses-permission` / `uses-permission-sdk-23` elements. The extracted unique permission names were:

- `android.permission.INTERNET`
- `android.permission.ACCESS_NETWORK_STATE`
- `android.permission.RECORD_AUDIO`
- `android.permission.MODIFY_AUDIO_SETTINGS`
- `org.khronos.openxr.permission.OPENXR`
- `org.khronos.openxr.permission.OPENXR_SYSTEM`
- `com.playgilla.gilla.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`

The PowerShell extraction printed this set twice; this report records the seven distinct names and does not treat duplicate output as evidence that Android grants a permission twice. No `CAMERA` or `BLUETOOTH_*` permission appeared in this extracted set. This statement is limited to the permission elements decoded from the inspected manifest and is not a runtime permission-state check.

`RECORD_AUDIO` is therefore a formally declared manifest permission, not merely a string found in a binary. The manifest declaration does not show whether a user granted the runtime permission, when the app requests it, or whether the microphone is active at a particular time. See Sections 11 and 77 for corroborating capture/voice artifacts.

### 5.3 Package visibility queries

The manifest contains a `<queries>` block with package names related to:

- Magisk.
- SuperSU.
- KernelSU.
- APatch.
- LSPosed.
- Spoofing or environment-modification tools.
- GILLA-related helper applications, launchers, or HWID switchers.

On Android, `<queries>` declares which packages an application may query under package-visibility rules. **It does not by itself prove** that GILLA detects root, blocks those applications, modifies the device, or applies penalties. To establish whether an active check exists, locate package-query calls and inspect how the game uses their results.

### 5.4 Relevant Android components

#### `com.gilla.guard.GillaGameActivity`

- This is the observed main activity.
- It extends `UnityPlayerGameActivity`.
- The activity is declared in landscape orientation.
- It includes integration with `UnityPlayer` and the `unityplayer.UnityActivity=true` metadata.
- It overrides `updateUnityCommandLineArguments(String str)`.

In the reviewed excerpt, the function logs that it ignores non-empty arguments and returns `null`. This indicates that Unity command-line arguments delivered through that route are discarded. It does not by itself prove that this is an anti-cheat mechanism or a vulnerability.

#### `com.gilla.guard.GillaObbGuard`

According to the shared manifest, the provider is declared with `exported=false`. In its `onCreate()`, it calls a function named `sweep(getContext())`.

The reviewed code performs the following operations:

1. Queries OBB directories using `Context.getObbDirs()`.
2. Iterates through the files found there.
3. Attempts to delete them recursively.
4. Skips symbolic links or handles them conservatively when it cannot reliably verify the entry type.
5. Maintains counters/states named `removedFiles` and `leftFiles`.
6. Logs the message: `Gilla ships no OBB, and Unity would load the game's data from it`.
7. Provides static methods `left()` and `removed()` to query the states.
8. The provider's CRUD methods appear inert in the reviewed excerpt (for example, returning `null` or `0`).

**Limited interpretation:** the component appears to clean files found in OBB directories. Its log message indicates that the application expects not to ship OBB files and aims to prevent Unity from loading data from those locations. It has not been demonstrated that it deletes arbitrary files outside the directories it queries.

**Areas to review:** error handling, effective permissions, symbolic links, canonical paths, race conditions, and behavior when multiple volumes or OBB directories exist. The available excerpt does not demonstrate an exploitable vulnerability.

### 5.5 Android resources

Resource identifiers such as the following were observed:

- `unitySurfaceView`.
- `BaseUnityGameActivityTheme`.
- `UnityThemeSelector`.
- `app_icon`.
- `app_icon_round`.
- `app_name`.
- `game_view_content_description`.

The shared `R.string` class contains resource identifiers, not the final text values. Most `abc_*` entries are AndroidX/AppCompat strings. The readable value of `app_name` was not found in the excerpt that was provided.

---

## 6. GILLA-Specific Android Components

### 6.1 `GillaGallery`

A class named `com.gilla.gallery.GillaGallery` was reviewed. It provides functions to save media files to the Android gallery.

Observed functions:

- `init(Context)`: stores the application context.
- `save(path, folder, filename, mimeType)`: checks the source file and saves images or videos through `MediaStore`.
- Uses `ContentResolver` and file descriptors to write the data.
- Uses an approximately 1 MB copy buffer.
- Records metadata such as date and file name.
- Uses pending-item handling during the save process and finalizes the item afterward.
- Looks for possible duplicates using path/name/size.
- Attempts to remove partial records if a write is truncated.
- `pathOf` queries a path when available or returns the corresponding URI.

**Assessment:** this is a gallery-integration feature. Its presence is not itself a vulnerability. A complete review should check path validation, permissions, file names, exception handling, and behavior with large files or unexpected MIME types.

### 6.2 `GillaGameActivity`

The activity acts as a bridge between Android and the Unity runtime. The observed override discards command-line arguments received through that method. The excerpt did not show an authentication mechanism or session control.

---

## 7. Unity, IL2CPP, and Metadata

### 7.1 Identified technology

The combination of the following components is consistent with a Unity Android application built with IL2CPP. Unity metadata also included options such as `unity.strip-engine-code=true`, `unity.splash-mode`, and `unity.splash-enable`:

- `libunity.so`.
- `libil2cpp.so`.
- `libmain.so`.
- `assets/bin/Data/Managed/Metadata/global-metadata.dat`.
- Managed assembly `Assembly-CSharp.dll`, listed in the inventory.
- Multiple `UnityEngine.*` assemblies.

### 7.2 Why JADX does not show all game code

JADX primarily analyzes Java/Dex bytecode. C# code compiled through IL2CPP is transformed into native code and does not appear as ordinary Java classes inside `classes.dex`.

Therefore, reviewing only the `Sources` view in JADX is not enough to reconstruct the main game logic. The visible Java classes often belong to Android integration, helper libraries, or bridges to native code.

### 7.3 `global-metadata.dat`

The `GMW1` header and Il2CppDumper error indicate that the tool does not recognize the file as IL2CPP metadata in the expected format.

The following possibilities **cannot be distinguished with the current evidence**:

- A custom container format.
- A prior transformation or packaging step.
- Compression.
- Encryption.
- Custom metadata format or a version unsupported by the tool.

The algorithm or process used has not been identified. Unreadable text is not proof of encryption: any binary file opened as text may produce similar characters.

### 7.4 IL2CPP review result

- The existence of Unity/IL2CPP native libraries was confirmed.
- The metadata file was identified and its SHA-256 was calculated.
- A non-standard initial signature was observed.
- Il2CppDumper rejected the file.
- C# method bodies were not reconstructed from that file.

**Do not modify the original file or guess header bytes.** For a legitimate audit, look for symbols, build documentation, an authorized debug build, or a copy of managed assemblies that can be analyzed in a suitable environment.

---

## 8. Unity Initialization Registry

A JSON file was shared with a `root` key containing method initialization records. Each entry included fields such as:

- `assemblyName`.
- `nameSpace`.
- `className`.
- `methodName`.
- `loadTypes`.
- `isUnityClass`.

This registry is useful because it identifies methods and classes that Unity or libraries register to run during particular lifecycle phases.

### 8.1 Warning about `loadTypes`

The numeric `loadTypes` value is registry metadata. Values `0`, `1`, `2`, `3`, and `4` appear in the excerpts, but **an exact meaning should not be assigned to each number without confirming the Unity version and the schema used by the file generator**. In particular, these values must not be treated as security levels, permissions, or security scores.

### 8.2 GILLA-specific classes listed in the registry

The JSON includes many `Assembly-CSharp` methods. Among the classes of greatest interest for a defensive audit are:

| Class | Registered method(s) | Reason for review |
|---|---|---|
| `GillaIntegrity` | `NoteStart` | Name suggests an integrity-related function; implementation is unavailable |
| `GillaNetGuard` | `Forget` | Network/protection-related name; what it validates is not confirmed |
| `GillaSceneGuard` | `Install` | May register a scene-related protection/component; requires source code |
| `GillaMoveCheck` | `Boot`, `Forget` | May relate to movement checks; criteria are unknown |
| `GillaItemCheat` | `Forget` | Name suggests item-related controls; exact function is unknown |
| `GillaItemProof` | `Forget` | Name suggests item checks or evidence; not confirmed |
| `GillaKeysAtRest` | `WatchProbes` | Name merits review to understand what it monitors |
| `GillaModeration` | `Boot`, `Forget` | Moderation; permissions and actions need review |
| `GillaBotReport` | `Boot`, `Forget` | Reporting system; flow and destination need review |
| `GillaVoiceChat` | `Boot`, `Forget` | Voice-chat initialization |
| `GillaVoiceChecks` | `Boot`, `Forget` | Voice-related checks; exact function is not confirmed |
| `GillaVoiceReports` | `Forget` | Voice-related reports; content and destination are unknown |
| `GillaPlayFabRoute` | `Forget` | PlayFab-related integration/route; source code is missing |
| `GillaPhotonVersion` | `Apply` | Applies or configures a Photon version; source code is missing |
| `GillaFriends` | `Boot`, `Forget` | Friends system |
| `GillaParty` | `Make`, `Forget` | Groups or parties |
| `GillaGroupJoin` | `Make`, `Forget` | Joining groups |
| `GillaPushToTalk` | `Boot`, `Forget` | Push-to-talk control |
| `GillaMic` | `Forget` | Microphone state or integration |
| `GillaNetStats` | `Boot`, `Forget` | Network statistics |
| `GillaNetWatch` | `Forget` | Network monitoring; the name does not prove traffic inspection |
| `GillaNetworkScenes` | `Forget` | Network/multiplayer scenes |
| `NetworkBootstrap` | `ForgetWhy` | Network initialization; implementation is needed |
| `NetworkApe` | `ForgetBudgets`, `ForgetProofs` | Network data and budget/proof-related names; meanings need confirmation |
| `GillaOwnerWatch` | `Boot`, `Fresh` | Ownership-related tracking; source code is needed |
| `GillaOfflineReport` | `Boot`, `Forget` | Offline reporting; flow is pending review |
| `ModMenu` | `Boot` | Menu; its name does not prove it is a cheat menu |
| `ModMenuAccess` | `Forget`, `Report` | Access control/reporting for that menu; function needs confirmation |
| `GillaMenuStand` | `HookModerators` | Apparent relationship with moderators |
| `GillaPurchases` | `Forget` | Purchases; server-side validation should be reviewed |
| `GillaOwned` | `Forget` | User-owned items or properties; authoritative source is unknown |
| `GillaStashSave` | `Fresh` | Stash persistence/state; more context is needed |

**Caution:** names such as `Integrity`, `Guard`, `Proof`, `Cheat`, or `Moderation` are prioritization clues, not proof that a specific anti-cheat system exists or that such a system is effective or vulnerable.

### 8.3 Other game systems present

The registry also includes gameplay, world, item, and effects classes, for example:

- `ApeColor`, `Blood`, `FallRespawn`, `ReverbProbe`.
- `GillaAudioVolume`, `GillaAtmosphere`, `GillaCloud`, `GillaDarkness`.
- `GillaBackpack`, `GillaBalloonBucket`, `GillaComputer`, `GillaContent`.
- `GillaCorpse`, `GillaDoorCut`, `GillaHalfFloor`, `GillaDrips`.
- `GillaDisplayName`, `GillaFriends`, `GillaGallery`, `GillaGroupJoin`.
- `GillaHeadlamp`, `GillaIdle`, `GillaLeaderboard`, `GillaLevel`.
- `GillaLivCamera`, `GillaLivCameraRemote`, `GillaMeta`.
- `GillaMinePick`, `GillaMineZones`, `GillaOre`, `GillaOreField`, `GillaOreSource`.
- `GillaOutOfMap`, `GillaOutfits`, `GillaParty`, `GillaPiano`.
- `GillaPlaces`, `GillaPlayerPunching`, `GillaProximityDoor`, `GillaQuestTracker`, `GillaQuests`.
- `GillaRecycler`, `GillaRoomWord`, `GillaRoundCheck`, `GillaSandboxMachine`.
- `GillaSaw`, `GillaSawPump`, `GillaSeason`, `GillaShapeshiftButton`.
- `GillaShatter`, `GillaShreds`, `GillaSinkPlatform`, `GillaSlice`, `GillaSpawnWatch`.
- `GillaSplashGame`, `GillaSplatter`, `GillaStains`, `GillaStash`, `GillaSticks`.
- `GillaText`, `GillaToys`, `GillaTurn`, `GillaVoiceVolume`, `GillaWaterSim`.
- `GillaWinStreak`, `GillaWounds`, `MonsterBrain`, `MonsterChoice`, `MonsterDirector`.
- `MonsterFooting`, `MonsterNet`, `GrappleHook`, `AugerDrill`, `CrushHammer`, `RobotSaw`, `SkewerBlades`.
- `NameTag`, `NameTitles`, `BlackHoleField`, `PressKey`, `GillaBoombox`, `GillaStreakBoard`, `GillaStreakStand`, `Sfx`.

The exact function of each class can only be determined by reviewing its methods and references.

### 8.4 Registered initialization methods from external libraries

Third-party and Unity initializers also appear, including:

- Fusion: `NetworkRunner.ResetAllSimulationStatics`, `NetworkRunnerUpdaterDefault.ClearStatics`, `NetworkSceneManagerDefault.ClearStatics`, `FusionBootstrap.ResetStaticFields`, `FusionLogInitializer.Initialize`.
- Photon: `AsyncSetup.Startup`, `ConnectionHandler.StaticReset`, `Log.Init`, `RegionHandler.Init`, `RegionPinger.InitStatic`.
- LIV: `LckUpdateManager.Init`, `InteractionSystemDetector.EnsureScanned`, `LckPlatformGuard.RegisterDisabledServiceBeforeSceneLoad`, `LckHeadsetCaptureAutoSetup.EnsureFeaturePresentBeforeFirstRender`, `LckCoreHandler.Initialize`, `LckNativeMicrophone.InitMicrophone`, `StreamingModuleInitializer.Initialize`.
- Unity XR: `XRGeneralSettings.AttemptInitializeXRSDKOnLoad`, `AttemptStartXRSDKOnBeforeSplashScreen`, `XRSystem.XRSystemInit`.
- Unity Input System: `InputSystem.RunInitializeInPlayer`, `InputSystem.RunInitialUpdate`, `InputSystemUIInputModule.ResetDefaultActions`.
- OpenXR: initializers for `ApiDumpLogSupport` and `CoreValidationLogSupport`.
- Other libraries: glTFast, Burst, Collections, Visual Scripting, Navigation, and rendering initializers.

The presence of an initializer in the registry does not by itself prove that it ran in every session or that the feature is enabled on every platform.

---

## 9. Assembly Inventory

A JSON file was shared with two arrays, `names` and `types`. The names identify managed assemblies included in the game. Each entry in the `types` array corresponds by position to the assembly name at the same index.

### 9.1 Warning about `types` values

The array contains values `2` and `16`. Without a reliable definition of the exact file format and generator version, they should be treated as internal classification codes. They are not risk levels or permissions. Their precise interpretation requires documentation for that format.

### 9.2 Game-specific and networking assemblies

| Assembly | Likely area |
|---|---|
| `Assembly-CSharp.dll` | Main game C# code |
| `Fusion.Runtime.dll` | Photon Fusion runtime |
| `Fusion.Common.dll` | Fusion common utilities |
| `Fusion.Realtime.dll` | Fusion realtime functionality |
| `Fusion.Sockets.dll` | Fusion transport/sockets |
| `Fusion.Log.dll` | Fusion logging |
| `PhotonClient.dll` | Photon client |
| `Photon.Realtime.dll` | Photon Realtime API |
| `PhotonVoice.API.dll` | Photon Voice API |
| `PhotonVoice.dll` | Photon Voice implementation |
| `PhotonVoice.Fusion.dll` | Photon Voice/Fusion integration |
| `PlayFab.dll` | PlayFab SDK |
| `websocket-sharp.dll` | WebSocket library |
| `NanoSockets.dll` | Low-level sockets library |
| `Newtonsoft.Json.dll` | JSON serialization |

### 9.3 XR, Quest, LIV, and capture

- `Unity.XR.OpenXR.dll`
- `Unity.XR.OpenXR.Features.MetaQuestSupport.dll`
- `Unity.XR.OpenXR.Features.OculusQuestSupport.dll`
- `Unity.XR.OpenXR.Features.MockRuntime.dll`
- `Unity.XR.OpenXR.Features.RuntimeDebugger.dll`
- `Unity.XR.OpenXR.Features.ConformanceAutomation.dll`
- `Unity.XR.OpenXR.TestTooling.dll`
- `Unity.XR.Management.dll`
- `Unity.XR.CoreUtils.dll`
- `UnityEngine.XRModule.dll`
- `UnityEngine.SpatialTracking.dll`
- `UnityEngine.XR.LegacyInputHelpers.dll`
- `Oculus.Platform.dll`
- `LIV.LCK.dll`
- `LIV.LCK.Streaming.dll`
- `LIV.LCKCore.dll`
- `LIV.LCKCore.ThirdParty.MessagePack.dll`
- `LIV.NativeAudioBridge.dll`

The presence of LIV and capture libraries deserves a privacy review, but does not prove continuous streaming or capture. It is necessary to check when these components initialize, which permissions they request, and what data they pass to other components.

### 9.4 Unity and helper libraries

The following were also identified:

- `glTFast.dll`, `glTFast.Documentation.Examples.dll`, `glTFast.dots.dll`, `glTFast.Export.dll`, `glTFast.Newtonsoft.dll`.
- `NativeGallery.dll`.
- `Unity.InputSystem.dll`, `Unity.InputSystem.ForUI.dll`.
- `Unity.AI.Navigation.dll`.
- `Unity.Burst.dll`, `Unity.Burst.Unsafe.dll`.
- `Unity.Collections.dll`, `Unity.Collections.LowLevel.ILSupport.dll`.
- `Unity.Mathematics.dll`.
- `Unity.Multiplayer.Center.Common.dll`.
- `Unity.ProBuilder.dll` and its CSG, KdTree, Poly2Tri, and STL modules.
- `Unity.TextMeshPro.dll`.
- `Unity.Timeline.dll`.
- `Unity.VisualScripting.Core.dll`, `Unity.VisualScripting.Flow.dll`, `Unity.VisualScripting.State.dll`, and the Antlr3 runtime.
- `Unity.RenderPipelines.*` and `Unity.UnifiedRayTracing.Runtime.dll`.

### 9.5 Inventory interpretation

The inventory confirms that the project bundles a substantial number of libraries. This increases the number of components that should be maintained and reviewed, but does not mean every library is vulnerable. For a practical review, prioritize:

1. GILLA's own `Assembly-CSharp` code.
2. Authentication and state integration with PlayFab.
3. Message validation and state authority in Photon Fusion.
4. Voice and microphone capture.
5. LIV capture/streaming components.
6. Exported Android components and effective permissions.

---

## 10. Startup Configuration and OpenXR

### 10.1 OpenXR configuration

The following JSON was shared:

```json
{
  "name": "OpenXR XR Plugin",
  "version": "1.17.1",
  "libraryName": "UnityOpenXR",
  "displays": [
    { "id": "OpenXR Display" }
  ],
  "inputs": [
    { "id": "OpenXR Input" }
  ]
}
```

This identifies a Unity OpenXR plugin with declared version `1.17.1` and display/input entries. It is not itself a security configuration or credential.

### 10.2 Startup configuration parameters

The following parameters were shared:

```ini
gfx-threading-mode=4
wait-for-native-debugger=0
hdr-display-enabled=0
gc-max-time-slice=3
xrsdk-pre-init-library=UnityOpenXR
xr-meta-enabled=0
xr-request-additional-vulkan-graphics-queue=0
xr-use-vulkan-offscreen-swapchain-no-main-display-buffer=1
xr-latelatching-enabled=0
xr-latelatchingdebug-enabled=0
xr-vulkan-extension-fragment-density-map-enabled=1
xr-low-latency-audio-enabled=1
xr-require-backbuffer-textures=0
xr-keyboard-overlay-enabled=1
xr-pipeline-cache-enabled=1
xr-skip-B10G11R11-special-casing=1
xr-hide-memoryless-render-texture=1
xr-skip-audio-buffer-size-check=1
xr-usable-core-mask-enabled=1
xr-mvpvv-enabled=0
android-preferred-data-location=1
build-guid=70b891bda4a643f2a88c04eb170a9899
```

Cautious interpretation:

| Parameter | General reading |
|---|---|
| `gfx-threading-mode=4` | Configured graphics threading mode; the exact meaning of this value requires the specific runtime version/documentation |
| `wait-for-native-debugger=0` | Does not request waiting for a native debugger at startup |
| `hdr-display-enabled=0` | HDR disabled in this configuration |
| `gc-max-time-slice=3` | Time limit/setting for a garbage-collection phase |
| `xrsdk-pre-init-library=UnityOpenXR` | XR library designated for pre-initialization |
| `xr-meta-enabled=0` | Meta-specific flag disabled in this configuration; does not prove all Meta compatibility is disabled |
| `xr-request-additional-vulkan-graphics-queue=0` | Does not request an additional Vulkan graphics queue through this option |
| `xr-use-vulkan-offscreen-swapchain-no-main-display-buffer=1` | Option related to off-screen Vulkan swapchain configuration |
| `xr-latelatching-enabled=0` | Latelatching disabled through this option |
| `xr-latelatchingdebug-enabled=0` | Latelatching debug option disabled |
| `xr-vulkan-extension-fragment-density-map-enabled=1` | Vulkan Fragment Density Map extension option enabled |
| `xr-low-latency-audio-enabled=1` | Low-latency audio option enabled |
| `xr-require-backbuffer-textures=0` | Does not require backbuffer textures through this option |
| `xr-keyboard-overlay-enabled=1` | Keyboard overlay option enabled |
| `xr-pipeline-cache-enabled=1` | Pipeline cache enabled |
| `xr-skip-B10G11R11-special-casing=1` | Internal handling option for that graphics format |
| `xr-hide-memoryless-render-texture=1` | Setting related to memoryless render textures |
| `xr-skip-audio-buffer-size-check=1` | Skips a specific audio-buffer-size check; should be verified against documentation for that version, but does not by itself prove a security flaw |
| `xr-usable-core-mask-enabled=1` | Usable-core-mask option enabled |
| `xr-mvpvv-enabled=0` | Internal flag disabled; no more specific meaning is assigned without version documentation |
| `android-preferred-data-location=1` | Internal preference for Android data location |
| `build-guid=...` | Build identifier; not a password or private key |

Many of these names are internal or specific to XR integration. Their exact semantics require knowing the runtime and Unity version that consumes them.

### 10.3 Build GUID

```text
70b891bda4a643f2a88c04eb170a9899
```

This is interpreted as a build identifier (`build-guid`). No evidence was observed that it is an authentication token or private key.

---

## 11. Audio, Microphone, and Bluetooth

The APK includes several audio layers: FMOD, Android AudioTrack/AudioRecord, and Photon audio components. Output playback, microphone capture, local processing, and voice transmission must be distinguished.

### 11.1 `org.fmod.FmodAndroidAudioManager`

The shared class contains:

- An `Activity` instance.
- An Android `AudioManager`.
- A `BroadcastReceiver` for SCO state changes.
- A flag selecting Bluetooth usage.
- A flag representing SCO connection state.

Observed methods:

| Method | Observed function |
|---|---|
| `getInstance()` | Returns a singleton instance |
| `setActivity(Activity)` | Updates the activity and obtains `AudioManager` |
| `setUseBluetooth(boolean)` | Selects whether the Bluetooth route is used |
| `startBluetoothSco()` | Registers an SCO receiver if needed and starts SCO |
| `stopBluetoothSco()` | Stops SCO |
| `isBluetoothScoConnected()` | Checks SCO connection state |
| `isBuiltinInputDeviceAvailable()` | Looks for a built-in input device |
| `isBluetoothInputDeviceAvailable()` | Looks for a Bluetooth input device |
| `getBluetoothInputDeviceId()` | Returns the Bluetooth input device ID or `-1` |
| `isInputSampleRateAvailable(int)` | Checks sample rates for the selected route |
| `isBuiltinSpeakerDevice(int)` | Checks a built-in output device by ID and type |

**Technical observations:** some functions depend on `Activity` and `AudioManager` having been initialized. The excerpt does not show `null` checks in every method. Incorrect call order could cause an exception or crash. This class alone provides no evidence of remote access.

### 11.2 `org.fmod.FMODAudioDevice`

The class implements `Runnable` and coordinates audio through a worker thread.

Main observed fields:

- Audio `Thread`.
- Running flag.
- `AudioTrack`.
- Audio `ByteBuffer`.
- Byte array used to transfer samples.
- Reference to an auxiliary capture object.

Important methods:

| Method | Observed function |
|---|---|
| `start()` | Starts the `FMODAudioDevice` thread and the auxiliary thread when applicable |
| `stop()` | Stops the loop and waits for the thread to finish |
| `close()` | Calls `stop()` |
| `isRunning()` | Checks whether the thread exists and is alive |
| `run()` | Configures `AudioTrack`, obtains audio from FMOD, and writes it to the output device |
| `releaseAudioTrack()` | Stops, releases, and clears playback resources |
| `startAudioRecord(int,int,int)` | Starts the auxiliary recording object if one does not exist |
| `stopAudioRecord()` | Stops and clears the reference to the auxiliary recording object |
| `fmodGetInfo(int)` | Native method for querying audio parameters |
| `fmodProcess(ByteBuffer)` | Native method that processes the output buffer |
| `fmodProcessMicData(ByteBuffer,int)` | Declared native method for processing microphone data |

The excerpt demonstrates that microphone capture and processing infrastructure exists. **It does not show where the samples are sent**, nor that they are recorded without consent. To determine this, review the helper class `org.fmod.FMODAudioDevice$a` (or the equivalent class name shown by JADX) and the native use of `fmodProcessMicData`.

### 11.3 Photon AudioInAEC

Code from `com.exitgames.photon.audioinaec.AudioInAEC` was shared.

Observed functions:

- Captures audio through `AudioRecord`.
- Uses 16-bit PCM format.
- Selects `VOICE_COMMUNICATION` as the audio source in the reviewed excerpt.
- Configures channels according to parameters.
- Can integrate `AcousticEchoCanceler`, `AutomaticGainControl`, and `NoiseSuppressor`.
- Delivers samples to a data callback.
- On Android 12 or later, it can configure communication devices through `AudioManager`; in other cases it uses AppRTC audio management.

This demonstrates audio capture/processing for voice functionality. It does not demonstrate surveillance or non-consensual transmission. The destination depends on the callback consumers and the code that processes the data afterward.

### 11.4 `AppRTCAudioManager` and `AppRTCBluetoothManager`

The reviewed components manage:

- Speaker.
- Earpiece/built-in audio route.
- Wired headsets.
- Bluetooth headsets.
- Audio focus.
- Bluetooth Headset profile and SCO.
- Route-change notifications.
- State restoration when the manager stops.

The Bluetooth manager code showed a 4000 ms connection timeout and a maximum of two SCO attempts. These are operational library details, not an indication of an attack.

### 11.5 `AppRTCUtils`

The utility logs device information such as Android version, brand, model, manufacturer, hardware, product, and build. The excerpt showed local logging using `Log.d`.

No call transmitting this information to a server was found in that excerpt. To establish exfiltration, the code that reads the data and the network path that sends it would have to be located.

### 11.6 Audio privacy: what remains to be checked

To determine precisely when the microphone is used, the following flow must be reconstructed:

```text
RECORD_AUDIO permission
        ↓
AudioRecord / FMOD / Photon AudioInAEC
        ↓
Callback or sample buffer
        ↓
GillaVoiceChat / PhotonVoice / native function
        ↓
Local processing or transmission?
        ↓
Destination, consent, push-to-talk state, and mute controls
```

The initialization registry includes `GillaPushToTalk`, `GillaVoiceChat`, `GillaVoiceChecks`, `GillaVoiceReports`, `GillaMic`, and `MicLevel`, but these are only class and method names. They are not enough to confirm capture or transmission behavior.

---

### 11.7 December 24, 2026 — GILLA voice classes and ARM64 capture references

The following GILLA-specific script-name records were previously identified in the Unity object inventory: `GillaVoiceChat` (object ID 881), `GillaVoiceGate` (902), `GillaVoiceRecall` (980), `GillaPushToTalk` (1326), `GillaVoiceClient` (2040), `GillaMicIcon` (2488), `GillaVoiceVolume` (2777), `GillaVoiceReports` (2843), `GillaVoiceChecks` (2980), `GillaVoiceRules` (3015), `MicLevel` (3414), `GillaVoiceDoor` (3532), and `GillaMic` (3586). The initialization registry also contained entries for several of these classes. These are class/script identity observations, not recovered C# method bodies.

String extraction from `lib/arm64-v8a/libil2cpp.so` returned the following assembly identifiers and native/managed API names:

| Category | Observed strings |
|---|---|
| Photon/Fusion assemblies | `PhotonClient.dll`, `Photon.Realtime.dll`, `PhotonVoice.dll`, `PhotonVoice.API.dll`, `PhotonVoice.Fusion.dll`, `Fusion.Unity.dll`, `Fusion.Common.dll`, `Fusion.Log.dll`, `Fusion.Realtime.dll`, `Fusion.Runtime.dll`, `Fusion.Sockets.dll` |
| Native microphone capture | `microphone_capture_new`, `microphone_capture_start`, `microphone_capture_get_audio`, `microphone_capture_stop`, `microphone_capture_free` |
| Unity microphone API | `UnityEngine.Microphone::StartRecord_Injected`, `EndRecord`, `IsRecording`, `get_devices`, `GetRecordPosition`, and `GetDeviceCaps` |

Taken together with the `RECORD_AUDIO` manifest declaration, Photon Voice/Fusion assemblies, previously observed Photon Voice component names (`Recorder`, `Speaker`, `FusionVoiceClient`, `UnityVoiceClient`, and related types), and GILLA voice class names, the artifacts provide strong static evidence that the build includes a multiplayer voice/microphone pipeline. They do **not** prove that the microphone is currently recording, that audio is transmitted in every session, which users receive it, or that permission was granted on a headset. Those questions require tracing runtime callbacks and, where authorized, observing the application on a test device.

## 12. Networking, Multiplayer, and External Services

### 12.1 Photon Fusion and Photon Realtime

The inventory includes:

- `Fusion.Runtime.dll`.
- `Fusion.Common.dll`.
- `Fusion.Realtime.dll`.
- `Fusion.Sockets.dll`.
- `Fusion.Log.dll`.
- `PhotonClient.dll`.
- `Photon.Realtime.dll`.
- `PhotonVoice.API.dll`.
- `PhotonVoice.dll`.
- `PhotonVoice.Fusion.dll`.

This is consistent with a multiplayer system using Photon/Fusion components. The presence of Fusion and Photon does not establish whether the game uses dedicated servers, a player-hosted model, a shared topology, or another configuration. That information requires connection configuration and code.

### 12.2 PlayFab

The presence of `PlayFab.dll` and the registered class `GillaPlayFabRoute` indicate integration with the PlayFab SDK or a related component.

No endpoints, title configuration, authentication policies, CloudScript, or authorization rules were shared. Therefore, it is not possible to determine whether sensitive data is correctly validated server-side.

### 12.3 WebSocket and sockets

The following are also present:

- `websocket-sharp.dll`.
- `NanoSockets.dll`.

Their presence indicates that transport libraries are available in the package. It does not prove that all of them are used, or that exposed ports or insecure servers exist.

### 12.4 Areas a network review should cover

An authorized defensive review of the network architecture should check, preferably in a test environment:

1. **Authentication:** how each player is identified and how sessions are renewed or invalidated.
2. **Authorization:** which actions are decided by the server and which are accepted from the client.
3. **Authoritative state:** who decides inventory, items, currency, scores, purchases, penalties, and match results.
4. **Message validation:** size limits, types, allowed values, and frequency.
5. **Replay protection:** expiration and reuse of messages or tokens.
6. **Privacy:** voice content, reports, identifiers, and personal data.
7. **Errors and logs:** ensure credentials or tokens are not written to logs.

No tests were performed against real services, and no network vulnerability has been demonstrated.

---

## 13. Signing Certificate

Certificate information associated with the application signature was shared.

### 13.1 Declared details

| Field | Value |
|---|---|
| Format | X.509 v3 |
| Serial number | `0x58d5b3a2be881285` |
| Subject | `CN=Gilla, O=Gilla` |
| Valid from | November 2, 2026, 04:03:01 GMT-3 |
| Valid until | March 20, 2054, 04:03:01 GMT-3 |
| Public key | 2048-bit RSA |
| RSA exponent | `65537` |
| Signature algorithm | `SHA256withRSA` |
| OID | `1.2.840.113549.1.1.11` |

The subject identifies the certificate as `Gilla`, but that text is an identity declared by whoever created the certificate; it is not, by itself, external verification of a company or developer's identity.

### 13.2 Shared fingerprints

**MD5**

```text
7D EA 19 81 4A B5 09 A5 25 5A 05 C7 55 3C C5 B8
```

**SHA-1**

```text
7E 9F 99 C2 CF 65 A6 25 D7 BD 21 0B 10 19 DC 7A 8E EB B0 AA
```

**SHA-256**

```text
87 E8 10 C6 E9 2C 3F 28 5D 37 82 CA D3 C6 45 89 AF BC DD B1 32 57 6A 70 C6 2C 43 FB F6 0A 61 58
```

### 13.3 Interpretation

- RSA 2048-bit keys and exponent 65537 are common cryptographic parameters.
- `SHA256withRSA` is a widely used signature algorithm.
- A long validity period does not by itself demonstrate poor practice.
- A complete `Issuer` field was not provided in the excerpt. Therefore, the available information does not establish whether the certificate is self-signed.
- An Android certificate can be self-signed and still be valid for signing an APK. Trust in the distributor's identity is established by comparing the certificate against a known official source, not merely by reading the `Subject` field.

### 13.4 Recommended local verification

On Windows, with Android SDK Build Tools installed, the APK signature and certificate can be checked with:

```powershell
apksigner verify --print-certs "GILLA.apk"
```

To check authenticity, compare the certificate SHA-256 fingerprint against an official APK obtained from a trusted source. Comparing only the APK hash is not enough to prove that the signer is the legitimate developer; comparing only the `CN=Gilla` name is not enough either.

**Never share the signing private key** (`.jks`, `.keystore`, or equivalent files). Public certificate fingerprints and the public certificate are not the private key.

---

## 14. Other Resources and Helper Classes

### 14.1 `INotificationSideChannel`

The following interface was shared:

```text
android.support.v4.app.INotificationSideChannel
```

It implements Binder IPC communication for sending and cancelling notifications. Its main methods are:

- `notify(...)`.
- `cancel(...)`.
- `cancelAll(...)`.
- `onTransact(...)` to process Binder transactions.
- `Proxy` to prepare `Parcel` objects and call `transact`.

The interface does not create an entry point by itself. To determine whether exposure exists, identify the service that implements the interface, check whether it is declared in the manifest, whether it is exported, and which permission it requires. No GILLA service demonstrating exposure of this interface was identified in the shared excerpts.

### 14.2 `org.khronos.openxr.openxr_loader_for_android.R`

An empty `R` resource class from the OpenXR Android loader. It is generated code and contains no visible business logic or vulnerability.

### 14.3 JetBrains annotations

Two annotations from `org.jetbrains.annotations` were shared:

#### `@Contract`

- Applies to methods.
- Has `pure()` and `value()` attributes.
- Is retained in compiled class files (`RetentionPolicy.CLASS`).
- Provides declarative information for static analysis/method contracts.

#### `@Nls`

- Can be applied to methods, fields, parameters, local variables, types, and packages.
- Is retained in compiled class files.
- Is an annotation indicating that a value is natural-language text/localizable.

Neither annotation contains a network, authentication, or execution function by itself.

### 14.4 Android `R` classes and resources

Several `R` classes associated with different packages were seen, including `com.exitgames.photon.audioinaec.R` and Android resource classes. These classes contain numeric resource identifiers; they are not the final text values or feature implementations.

### 14.5 Gradle metadata

The following was shared:

```properties
appMetadataVersion=1.1
androidGradlePluginVersion=9.0.0
```

This is Android Gradle Plugin build metadata. It is not a credential, access key, or evidence of a vulnerability.

### 14.6 `bitter.jnibridge` native bridge

The classes `bitter.jnibridge.a` and `bitter.jnibridge.JNIBridge` were reviewed. The shared code shows a Java dynamic-proxy/`InvocationHandler` mechanism that delegates calls to a native method `JNIBridge.invoke(long, Class, Method, Object[])`. A native handle/field that can be set to zero through `disableInterfaceProxy` also appears.

This is a generic bridge between Java interfaces and native code. It does not by itself prove that it is anti-cheat, captures data, or represents a vulnerability. To understand its actual use, identify which interfaces are connected to the bridge and which native implementation receives the calls.

### 14.7 Photon AudioInAEC `BuildConfig`

A `BuildConfig` class was shared with the following values:

- `BUILD_TYPE="release"`.
- `DEBUG=false`.
- `LIBRARY_PACKAGE_NAME="com.exitgames.photon.audioinaec"`.

These values describe the build mode declared by that library. They do not prove that the entire APK is a release build or that no logs exist elsewhere in the application.

### 14.8 `public.xml` and `R.string`

The shared `public.xml` contains mostly AndroidX/AppCompat resource identifiers and Unity integration resources. The `R.string` class includes `app_name`, `game_view_content_description`, `androidx_startup`, and typical AppCompat `abc_*` strings.

The text value of `app_name` was not obtained; the identifier `0x7f0d0021` does not contain the readable text. The `res/values` folder could not be located in the viewer at that time.

---

## 15. Additional UUID Found

The following identifier was shared:

```text
[REDACTED: UUID shared during review; purpose and public/private status not verified]
```

It has the format of a UUID/GUID. The exact file, path, or context in which it appeared was not specified. Therefore, it cannot be reliably associated with:

- an account;
- a session;
- a server;
- an API key;
- a user;
- a build version;
- a telemetry identifier.

**Classification:** unattributed identifier; purpose unknown. It has not been demonstrated to be a secret. The file or line where it was found is needed to classify it.

---

## 16. Security Assessment by Area

### 16.1 Android components

**Status:** partial review.

The main activity and a non-exported provider were identified. No exposed GILLA Android component that enables remote access has been demonstrated. The complete final manifest should be extracted and every `activity`, `service`, `receiver`, and `provider` reviewed, along with its permissions and intent filters.

### 16.2 OBB files

**Status:** behavior identified.

`GillaObbGuard` deletes files from OBB directories. Edge cases should be tested on a controlled device, and the processed paths should be confirmed to remain within the expected locations. No vulnerability has been confirmed.

### 16.3 Integrity and anti-cheat

**Status:** class names identified; logic not reviewed.

The names `GillaIntegrity`, `GillaNetGuard`, `GillaSceneGuard`, `GillaMoveCheck`, `GillaItemCheat`, and `GillaItemProof` make this area a priority. Without method bodies, it is not possible to determine what they validate, whether they rely on the client, whether they report to the server, or whether they are only internal utilities.

Additional static evidence collected on December 24, 2026 is documented in [Section 80](#80-gilla-anticheat-meta-device-application-integrity-and-native-telemetry-findings-december-24-2026). In particular, Meta Device Application Integrity classes are present in Unity serialized resources and the Oculus native loader exports the corresponding token functions. This establishes SDK/API presence, not invocation by GILLA. The `GillaIntegrity.NoteStart` registration remains the only explicitly named GILLA integrity initializer identified in the focused registry filter; its method body is unavailable.

### 16.4 Networking and multiplayer

**Status:** dependencies identified; behavior not tested.

Photon/Fusion and PlayFab are an important review surface. There is not enough information to claim that the backend trusts client-supplied values or allows match-state manipulation.

### 16.5 Audio and privacy

**Status:** capture infrastructure identified; data destination unknown.

`AudioRecord`, FMOD, and Photon AudioInAEC can capture/process audio. Hidden recording or non-consensual transmission has not been demonstrated. Activation, mute, push-to-talk, and sample consumers must be reviewed.

### 16.6 Third-party libraries

**Status:** inventory available; versions and exposure not fully established.

The assembly list can be used to build a component inventory and compare versions with relevant security advisories. However, a dependency should not be labelled vulnerable merely because of its name or presence in the package.

### 16.7 Certificate

**Status:** parameters and fingerprints obtained from the viewer.

No obvious cryptographic weakness was identified in the shared parameters. The fingerprint still needs to be compared against a known official version, and the local APK signature needs to be verified.

### 16.8 IL2CPP metadata

**Status:** format not recognized by the tool used.

The `GMW1` header is worth documenting, but it is not a security flaw. The transformation method has not been identified, and C# code was not reconstructed from the file.

---

## 17. Findings, Observations, and Open Questions

### 17.1 Observed findings

| ID | Observation | Available evidence | Classification |
|---|---|---|---|
| OBS-01 | Android Unity application with package `com.playgilla.gilla` | Manifest and native libraries | Confirmed in shared files |
| OBS-02 | Declared support for Quest 2, Pro, 3, and 3S | Manifest metadata | Confirmed in excerpt |
| OBS-03 | Main activity `GillaGameActivity` | Manifest and Java class | Confirmed |
| OBS-04 | `GillaObbGuard` is not exported | Manifest | Confirmed in excerpt |
| OBS-05 | Provider cleans OBB directories | `GillaObbGuard` Java code | Observed behavior |
| OBS-06 | `GillaGallery` saves images and videos | Shared Java code | Observed behavior |
| OBS-07 | FMOD manages audio output and capture | Shared Java classes | Partially observed behavior |
| OBS-08 | Photon AudioInAEC uses `AudioRecord` | Shared class | Observed behavior |
| OBS-09 | Photon/Fusion/PlayFab integration | Assembly inventory | Dependencies present |
| OBS-10 | OpenXR plugin 1.17.1 | Shared JSON | Configuration observed |
| OBS-11 | Initialization registry with GILLA classes | `root` JSON | Names/methods observed |
| OBS-12 | `global-metadata.dat` begins with `GMW1` | Shared hex/ASCII bytes | Confirmed from reported bytes |
| OBS-13 | Il2CppDumper rejects metadata | Shared error message | Confirmed for that tool/file |
| OBS-14 | RSA-2048 / SHA256withRSA certificate | Viewer data | Declared data; local re-verification pending |
| OBS-15 | UUID found without context | Shared string | Unattributed identifier |

### 17.2 Potential review areas (not vulnerabilities)

1. **OBB provider handling:** validate paths, symbolic links, errors, and operation limits.
2. **`GillaGameActivity` lifecycle:** check state when Unity is paused, resumed, or recreated.
3. **Microphone usage:** verify user controls, capture shutdown, mute, and transmission.
4. **FMOD native methods:** check errors and buffer-size validation at the Java/C++ boundary.
5. **Binder services:** identify implementations and verify export status and permissions.
6. **Multiplayer validation:** confirm that the server validates actions and match state.
7. **Client/server integrity:** determine whether important checks happen only on the client or also on the backend.
8. **Purchases and item ownership:** verify that the server is authoritative for purchases, currency, and items.
9. **Reports and moderation:** review who can submit, view, and resolve reports.
10. **Dependencies:** obtain exact versions and compare them with vendor advisories before declaring a library vulnerable.

### 17.3 Confirmed vulnerabilities

**None confirmed based on the evidence collected as of December 23, 2026.**

No reproducible demonstration was obtained of:

- unauthorized account access;
- remote control of a player or device;
- remote code execution;
- private data access by a third party;
- authentication bypass;
- server-accepted manipulation of purchases or inventories;
- session impersonation;
- exposure of a vulnerable Android service.

This conclusion is limited to the materials reviewed. It does not mean the game is secure in every component.

---

## 18. Recommended Next Steps

The following order prioritizes areas with potentially higher impact and with the strongest connection to the identified classes.

### Phase 1: obtain the code for priority classes

Recommended priority:

1. `GillaIntegrity`.
2. `GillaNetGuard`.
3. `GillaSceneGuard`.
4. `GillaMoveCheck`.
5. `GillaModeration`.
6. `GillaItemCheat` and `GillaItemProof`.
7. `GillaPlayFabRoute`.
8. `GillaPhotonVersion`.
9. `NetworkBootstrap`.
10. `GillaVoiceChat` and `GillaVoiceChecks`.

For each class, document:

- public and private methods;
- fields and state;
- references to external services;
- native calls;
- network calls;
- data received from the client;
- permission or authorization checks;
- actions performed when a validation fails.

Names are not enough: method bodies must be read and their callers traced.

### Phase 2: review the final manifest

Prepare a list of all components and attributes:

- `android:exported`;
- `android:permission`;
- `intent-filter`;
- provider, activity, service, and receiver declarations;
- URI grants;
- tasks and processes;
- requested permissions and permissions actually used.

Pay attention to components that are exported unnecessarily, but do not assume an exported component is vulnerable if it has appropriate controls.

### Phase 3: understand the voice flow

In a test environment owned or authorized by the reviewer:

- identify when `AudioRecord` is created;
- check that capture depends on the permission and the game's microphone state;
- confirm that push-to-talk and mute stop or block capture/transmission as designed;
- identify which object receives the audio callback;
- document the voice destination and privacy controls.

Do not capture other people's conversations or send voice data to an unauthorized service.

### Phase 4: review the network architecture

With authorization from the service operator:

- document the endpoints used by the application;
- distinguish authentication, matchmaking, voice, and telemetry services;
- review server-side validation of important actions;
- check message limits and protocol errors;
- review session expiration and revocation;
- ensure logs do not expose tokens or credentials.

Network tests must be limited to authorized accounts, rooms, and environments. Do not attempt to access other players' sessions or alter production services without permission.

### Phase 5: verify signature and provenance

- Run `apksigner verify --print-certs` against the saved APK.
- Compare the certificate SHA-256 fingerprint with an official APK obtained from a trusted source.
- Repeat verification on a future update to detect signer changes.
- Preserve the APK SHA-256 and hashes of key files for traceability.

### Phase 6: document each potential vulnerability reproducibly

To report a vulnerability, document at least:

1. Finding identifier.
2. Affected component and version.
3. Preconditions.
4. Technical evidence.
5. Actual impact.
6. Reproducibility in an authorized environment.
7. Expected result and observed result.
8. Recommended mitigation.

A class name, dependency, or configuration option must not be reported as a vulnerability without evidence.

---

## 19. Conclusion

The information collected makes it possible to reconstruct a significant part of GILLA's architecture: a Unity/IL2CPP Android application for Meta Quest, with OpenXR integration, FMOD/Photon audio systems, Photon Fusion/Realtime multiplayer, PlayFab, and LIV capture/streaming components.

The analysis also identified concrete areas for further review: `GillaIntegrity`, `GillaNetGuard`, `GillaSceneGuard`, `GillaModeration`, `GillaMoveCheck`, `GillaPlayFabRoute`, `GillaVoiceChat`, and native audio methods.

However, the available excerpts do not show the C# implementations of these classes or the backend logic. Therefore, it cannot be claimed that a hacker has an entry point. It is also not possible to certify that the game is completely secure.

**Final conclusion:** a technical inventory and preliminary static review have been completed; no exploitable vulnerability has been confirmed. The next stage should focus on `Assembly-CSharp`, authentication and network flows, and the path taken by voice data, always in an authorized environment.

---

## Appendix A: Identified GILLA Classes

The following list compiles GILLA-specific `Assembly-CSharp` classes that appeared in the shared initialization JSON. Methods are listed as they appeared; a method name does not necessarily describe its implementation.

| Class | Registered methods |
|---|---|
| `ApeColor` | `Forget` |
| `GillaAudioVolume` | `Forget`, `Boot` |
| `ReverbProbe` | `Boot` |
| `CosmeticCatalog` | `ForgetIds` |
| `Blood` | `Fresh` |
| `FallRespawn` | `Boot` |
| `GillaAdvent` | `Forget` |
| `GillaAge` | `Forget` |
| `GillaAnonymous` | `Forget` |
| `GillaAtmosphere` | `Dry` |
| `GillaBackpack` | `Hook` |
| `GillaBalloonBucket` | `Hook` |
| `GillaBanHammer` | `Boot`, `Forget` |
| `GillaBotReport` | `Forget`, `Boot` |
| `GillaBrokenArm` | `Forget` |
| `GillaCaveFuses` | `Fresh` |
| `GillaCaveWater` | `Forget` |
| `GillaCheapLogs` | `NoStackTraces`, `QuietVoice` |
| `GillaCloud` | `Forget`, `Boot` |
| `GillaComputer` | `Forget`, `ForgetDisguise` |
| `GillaContent` | `Forget`, `OpenContentFirst` |
| `GillaCorpse` | `FreshRips` |
| `GillaDoorCut` | `FreshCounts`, `FreshTurns` |
| `GillaHalfFloor` | `FreshCount` |
| `GillaDarkness` | `Forget` |
| `GillaDisplayName` | `Forget` |
| `GillaDrips` | `Make` |
| `GillaFadeOthers` | `Forget` |
| `GillaFrameStats` | `Forget`, `Boot` |
| `GillaFriends` | `Forget`, `Boot` |
| `GillaGallery` | `Begin` |
| `GillaGroupJoin` | `Forget`, `Make` |
| `GillaHeadlamp` | `Forget` |
| `GillaIdle` | `Forget`, `Boot` |
| `GillaIntegrity` | `NoteStart` |
| `GillaItemCheat` | `Forget` |
| `GillaItemProof` | `Forget` |
| `GillaKeysAtRest` | `WatchProbes` |
| `GillaLeaderboard` | `Forget` |
| `GillaLevel` | `Forget` |
| `GillaLevelPanel` | `Fresh` |
| `GillaLiftCar` | `Forget` |
| `GillaLivCamera` | `Fresh` |
| `GillaLivCameraRemote` | `Fresh` |
| `GillaMeta` | `Forget`, `Boot` |
| `GillaMic` | `Forget` |
| `GillaMicIcon` | `Forget` |
| `GillaMinePick` | `Forget` |
| `GillaMineZones` | `Forget` |
| `GillaModeRound` | `Fresh` |
| `GillaModeration` | `Forget`, `Boot` |
| `GillaMoveCheck` | `Forget`, `Boot` |
| `GillaMutes` | `Forget` |
| `GillaName` | `Forget` |
| `GillaNetGuard` | `Forget` |
| `GillaNetStats` | `Forget`, `Boot` |
| `GillaNetWatch` | `Forget` |
| `GillaNetworkScenes` | `Forget` |
| `GillaOfflineReport` | `Forget`, `Boot` |
| `GillaOneArm` | `Forget` |
| `GillaOnline` | `Forget` |
| `GillaOre` | `TellAgain` |
| `GillaOreField` | `Forget` |
| `GillaOreSource` | `Forget`, `Drive` |
| `GillaOutOfMap` | `Forget`, `Boot` |
| `GillaOutfits` | `Forget` |
| `GillaOwned` | `Forget` |
| `GillaOwnerWatch` | `Fresh`, `Boot` |
| `GillaParty` | `Forget`, `Make` |
| `GillaPerformance` | `Boot` |
| `GillaPhotonVersion` | `Apply` |
| `GillaPiano` | `Forget` |
| `GillaPickWatch` | `Forget` |
| `GillaPlaces` | `ForgetSchool` |
| `GillaPlayFabRoute` | `Forget` |
| `GillaPlayerPunching` | `Forget` |
| `GillaProximityDoor` | `Forget` |
| `GillaPull` | `Make` |
| `GillaPushToTalk` | `Forget`, `Boot` |
| `GillaQuestTracker` | `Boot` |
| `GillaQuests` | `Forget` |
| `GillaRecycler` | `ForgetHeld` |
| `GillaRoomWord` | `Fresh` |
| `GillaRoundCheck` | `Forget` |
| `GillaSandboxMachine` | `Fresh` |
| `GillaSaw` | `ForgetCuts` |
| `GillaSawPump` | `Forget` |
| `GillaSceneGuard` | `Install` |
| `GillaSeason` | `Forget` |
| `GillaSendPriority` | `Forget`, `Boot` |
| `GillaShapeshiftButton` | `Forget` |
| `GillaSharpen` | `Boot` |
| `GillaShatter` | `Fresh` |
| `GillaShreds` | `Fresh` |
| `GillaSinkPlatform` | `ForgetSnaps` |
| `GillaPieceId` | `Forget` |
| `GillaSlice` | `Forget` |
| `GillaSpawnWatch` | `Forget` |
| `GillaSplashGame` | `Forget` |
| `GillaSplatter` | `FreshRays` |
| `GillaStains` | `Fresh` |
| `GillaStash` | `ForgetOwed` |
| `GillaStashSave` | `Fresh` |
| `GillaSticks` | `Forget` |
| `GillaText` | `Boot` |
| `GillaToys` | `Boot` |
| `GillaTurn` | `Forget` |
| `GillaVoiceChat` | `Forget`, `Boot` |
| `GillaVoiceChecks` | `Forget`, `Boot` |
| `GillaVoiceRecall` | `Forget` |
| `GillaVoiceReports` | `Forget` |
| `GillaVoiceVolume` | `Forget` |
| `GillaWaterSim` | `Forget` |
| `GillaWinStreak` | `Fresh` |
| `GillaWounds` | `Fresh` |
| `MicLevel` | `Forget` |
| `ModMenu` | `Boot` |
| `ModMenuAccess` | `Forget`, `Report` |
| `AugerDrill` | `ResetStatics`, `NoHoles` |
| `CrushHammer` | `ResetStatics` |
| `GillaMonsterSkins` | `Begin` |
| `GillaSplashMonster` | `ForgetRefused` |
| `GrappleHook` | `ResetStatics` |
| `MonsterBrain` | `FreshEars` |
| `MonsterChoice` | `ResetStatics` |
| `MonsterDirector` | `Forget` |
| `MonsterFooting` | `Forget` |
| `MonsterNet` | `ForgetSpawned` |
| `RobotSaw` | `ResetStatics` |
| `SkewerBlades` | `ResetStatics` |
| `NameTag` | `Forget` |
| `NameTitles` | `WatchForVip`, `Forget` |
| `NetworkApe` | `ForgetBudgets`, `ForgetProofs` |
| `NetworkBootstrap` | `ForgetWhy` |
| `BlackHoleField` | `Forget` |
| `PressKey` | `ForgetShared` |
| `GillaBoombox` | `ForgetShop` |
| `GillaMenuStand` | `HookModerators` |
| `GillaPurchases` | `Forget` |
| `GillaStreakBoard` | `Forget`, `Hook` |
| `GillaStreakStand` | `Hook` |
| `Sfx` | `Fresh` |

---

## Appendix B: Shared Assembly Inventory

The following list preserves the shared assembly names. They are grouped by family for easier reference; grouping is descriptive and does not imply that all modules are active at the same time.

### B.1 `UnityEngine.*` modules

```text
UnityEngine.dll
Unity.Scripting.dll
UnityEngine.AIModule.dll
UnityEngine.ARModule.dll
UnityEngine.AccessibilityModule.dll
UnityEngine.AdaptivePerformanceModule.dll
UnityEngine.AndroidJNIModule.dll
UnityEngine.AnimationModule.dll
UnityEngine.AssetBundleModule.dll
UnityEngine.AudioModule.dll
UnityEngine.ClothModule.dll
UnityEngine.ContentLoadModule.dll
UnityEngine.CoreModule.dll
UnityEngine.CrashReportingModule.dll
UnityEngine.DSPGraphModule.dll
UnityEngine.DirectorModule.dll
UnityEngine.GIModule.dll
UnityEngine.GameCenterModule.dll
UnityEngine.GraphicsStateCollectionSerializerModule.dll
UnityEngine.GridModule.dll
UnityEngine.HierarchyModule.dll
UnityEngine.HierarchyCoreModule.dll
UnityEngine.HotReloadModule.dll
UnityEngine.IMGUIModule.dll
UnityEngine.IdentifiersModule.dll
UnityEngine.ImageConversionModule.dll
UnityEngine.InputModule.dll
UnityEngine.InputForUIModule.dll
UnityEngine.InputLegacyModule.dll
UnityEngine.InsightsModule.dll
UnityEngine.JSONSerializeModule.dll
UnityEngine.LocalizationModule.dll
UnityEngine.MarshallingModule.dll
UnityEngine.MathematicsModule.dll
UnityEngine.MultiplayerModule.dll
UnityEngine.ParticleSystemModule.dll
UnityEngine.PerformanceReportingModule.dll
UnityEngine.PhysicsModule.dll
UnityEngine.Physics2DModule.dll
UnityEngine.PhysicsBackendPhysXModule.dll
UnityEngine.PhysicsCore2DModule.dll
UnityEngine.PropertiesModule.dll
UnityEngine.RenderAs2DModule.dll
UnityEngine.RuntimeInitializeOnLoadManagerInitializerModule.dll
UnityEngine.ScreenCaptureModule.dll
UnityEngine.ScriptingModule.dll
UnityEngine.ShaderVariantAnalyticsModule.dll
UnityEngine.SharedInternalsModule.dll
UnityEngine.SpriteMaskModule.dll
UnityEngine.SpriteShapeModule.dll
UnityEngine.StreamingModule.dll
UnityEngine.SubstanceModule.dll
UnityEngine.SubsystemsModule.dll
UnityEngine.TLSModule.dll
UnityEngine.TerrainModule.dll
UnityEngine.TerrainPhysicsModule.dll
UnityEngine.TextCoreFontEngineModule.dll
UnityEngine.TextCoreTextEngineModule.dll
UnityEngine.TextRenderingModule.dll
UnityEngine.TilemapModule.dll
UnityEngine.U2DRuntimeModule.dll
UnityEngine.UIModule.dll
UnityEngine.UIElementsModule.dll
UnityEngine.UmbraModule.dll
UnityEngine.UnityAnalyticsModule.dll
UnityEngine.UnityAnalyticsCommonModule.dll
UnityEngine.UnityConnectModule.dll
UnityEngine.UnityConsentModule.dll
UnityEngine.UnityCurlModule.dll
UnityEngine.UnityWebRequestModule.dll
UnityEngine.UnityWebRequestAssetBundleModule.dll
UnityEngine.UnityWebRequestAudioModule.dll
UnityEngine.UnityWebRequestTextureModule.dll
UnityEngine.UnityWebRequestWWWModule.dll
UnityEngine.VFXModule.dll
UnityEngine.VectorGraphicsModule.dll
UnityEngine.VehiclesModule.dll
UnityEngine.VideoModule.dll
UnityEngine.WindModule.dll
UnityEngine.XRModule.dll
```

### B.2 Game, networking, voice, and service assemblies

```text
Assembly-CSharp.dll
Fusion.Unity.dll
glTFast.dll
glTFast.Documentation.Examples.dll
glTFast.dots.dll
glTFast.Export.dll
glTFast.Newtonsoft.dll
LIV.LCK.dll
LIV.LCK.Streaming.dll
LIV.LCKCore.dll
LIV.LCKCore.ThirdParty.MessagePack.dll
LIV.NativeAudioBridge.dll
NativeGallery.dll
Oculus.Platform.dll
Photon.Realtime.dll
PhotonVoice.API.dll
PhotonVoice.dll
PhotonVoice.Fusion.dll
PlayFab.dll
Unity.AI.Navigation.dll
Unity.Burst.dll
Unity.Collections.dll
Unity.InputSystem.dll
Unity.InputSystem.ForUI.dll
Unity.InternalAPIEngineBridge.004.dll
Unity.InternalAPIEngineBridge.RenderPipelines.Core.Runtime.Shared.dll
Unity.Mathematics.dll
Unity.Multiplayer.Center.Common.dll
Unity.ProBuilder.Csg.dll
Unity.ProBuilder.dll
Unity.ProBuilder.KdTree.dll
Unity.ProBuilder.Poly2Tri.dll
Unity.ProBuilder.Stl.dll
Unity.RenderPipeline.Universal.ShaderLibrary.dll
Unity.RenderPipelines.Core.Runtime.dll
Unity.RenderPipelines.Core.Runtime.Shared.dll
Unity.RenderPipelines.Core.ShaderLibrary.dll
Unity.RenderPipelines.GPUDriven.Runtime.dll
Unity.RenderPipelines.ShaderGraph.ShaderGraphLibrary.dll
Unity.RenderPipelines.Universal.2D.Runtime.dll
Unity.RenderPipelines.Universal.Config.Runtime.dll
Unity.RenderPipelines.Universal.Runtime.dll
Unity.RenderPipelines.Universal.Shaders.dll
Unity.SurfaceCache.Runtime.dll
Unity.TextMeshPro.dll
Unity.Timeline.dll
Unity.UnifiedRayTracing.Runtime.dll
Unity.VisualScripting.Core.dll
Unity.VisualScripting.DocCodeExamples.dll
Unity.VisualScripting.Flow.dll
Unity.VisualScripting.State.dll
Unity.XR.CoreUtils.dll
Unity.XR.Management.dll
Unity.XR.OpenXR.dll
Unity.XR.OpenXR.Features.ConformanceAutomation.dll
Unity.XR.OpenXR.Features.MetaQuestSupport.dll
Unity.XR.OpenXR.Features.MockRuntime.dll
Unity.XR.OpenXR.Features.OculusQuestSupport.dll
Unity.XR.OpenXR.Features.RuntimeDebugger.dll
Unity.XR.OpenXR.TestTooling.dll
UnityEngine.SpatialTracking.dll
UnityEngine.UI.dll
UnityEngine.XR.LegacyInputHelpers.dll
PhotonClient.dll
Unity.Collections.LowLevel.ILSupport.dll
Fusion.Log.dll
websocket-sharp.dll
Fusion.Common.dll
NanoSockets.dll
Fusion.Sockets.dll
Fusion.Runtime.dll
Unity.VisualScripting.Antlr3.Runtime.dll
Unity.Burst.Unsafe.dll
Newtonsoft.Json.dll
Fusion.Realtime.dll
```

---

## Appendix C: Hashes and Local References

### C.1 Hashes

| File | SHA-256 |
|---|---|
| APK `GILLA.apk` | `176C4E75EDCECADB760935D9CEFE66551A58C0877C7EB596F509A88A4A961380` |
| `global-metadata.dat` | `3E89EC6B99C7E66F2DBF555F37D0FD46C7B023607B15F1B2E81671619F20A123` |

### C.2 Shared relative paths

```text
GILLA.apk
assets/bin/Data/Managed/Metadata/global-metadata.dat
lib/arm64-v8a/libil2cpp.so
lib/arm64-v8a/libunity.so
lib/arm64-v8a/libmain.so
```

### C.3 Certificate

```text
Subject: CN=Gilla, O=Gilla
Serial: 0x58d5b3a2be881285
Public key: RSA 2048
Exponent: 65537
Signature: SHA256withRSA
Certificate SHA-256:
87 E8 10 C6 E9 2C 3F 28 5D 37 82 CA D3 C6 45 89 AF BC DD B1 32 57 6A 70 C6 2C 43 FB F6 0A 61 58
```

---

## Final Traceability Note

This README was prepared from excerpts and data shared by the user during the conversation. To turn it into a formal audit report, attach the original files, preserve their hashes, record the exact version of each tool used, and associate every observation with the corresponding source-file path and line. Conclusions should be updated only when new, reproducible evidence becomes available.


---

## 20. Android Component Boundary Review

This chapter expands the Android-side review beyond the individual classes already described. Android components are important because they define how an application is launched, how Android communicates with it, and which entry points may be reachable by another application or by the operating system.

### 20.1 Component types to inventory

The final merged manifest should be reviewed for every declaration of the following component types:

| Component type | Typical responsibility | Questions for this review |
|---|---|---|
| `activity` | User-facing or launchable screen | Can another app launch it? Does it accept untrusted Intent data? |
| `service` | Background or bound work | Is it exported? Does it require a permission? Can callers influence its work? |
| `receiver` | Receives broadcasts | Which actions can reach it? Are broadcasts protected? |
| `provider` | Structured data access | Is it exported? Are URI grants enabled? Are paths and queries constrained? |

The shared excerpt identifies the main game activity and `GillaObbGuard` provider. It does not establish that these are the only components in the complete merged manifest. The final manifest should be extracted from the exact APK under review rather than reconstructed from partial excerpts.

### 20.2 Exported status is a boundary, not a verdict

The `android:exported` attribute controls whether a component can be launched or accessed by other applications, subject to Android's rules and any applicable permissions. An exported component is not automatically vulnerable. A non-exported component is not automatically safe if it processes untrusted data through another route.

For each component, record:

- component class name;
- component type;
- `android:exported` value;
- declared permission, if any;
- intent filters and actions;
- URI-grant settings, if applicable;
- process name, if explicitly configured;
- whether the component is enabled;
- the data it receives;
- the security checks performed before acting on that data.

### 20.3 Intent data review

For activities and services that accept Intents, check whether code reads:

- `getAction()`;
- `getData()` or `getDataString()`;
- `getType()`;
- `getExtras()`;
- `getClipData()`;
- flags that grant URI access;
- nested or parcelled objects.

Any values coming from an external Intent should be treated as untrusted until validated. Validation should include type, length, allowed values, expected URI scheme, expected authority, and ownership/permission checks where relevant.

No exploitable Intent-handling path has been identified from the excerpts shared so far. This section is a review checklist, not a finding.

### 20.4 Binder and notification side-channel interface

The interface `android.support.v4.app.INotificationSideChannel` uses Binder IPC and Parcel serialization. Its presence in a DEX file is not sufficient to prove that GILLA exposes a Binder service. The key question is whether an application component implements and publishes an endpoint for this interface.

A complete review would trace:

1. the implementation of `INotificationSideChannel`;
2. the service or provider that returns its Binder;
3. the corresponding manifest declaration;
4. exported status and service permission;
5. caller identity checks, if any;
6. validation of package names, notification IDs, tags, and notification payloads.

The shared excerpt contained the interface and generated proxy/stub code, but no GILLA-specific service implementation. There is therefore no evidence of an exposed notification side channel in the reviewed material.

### 20.5 Package visibility and environment checks

The `<queries>` entries observed in the manifest permit package-visibility queries for listed package names or package groups. The entries are not equivalent to code that detects or blocks those packages.

To verify active behavior, locate uses of APIs such as package-manager queries and trace how results are consumed. Record whether the game merely logs the result, changes a local warning, blocks startup, or reports a server-side event. A package name in `<queries>` should never be reported as proof of device scanning or anti-cheat enforcement on its own.

---

## 21. Detailed OBB Guard Review Model

`com.gilla.guard.GillaObbGuard` is one of the few GILLA-specific Android classes for which implementation details were shared. This makes it possible to document its observed behavior more precisely than the IL2CPP-only classes.

### 21.1 Observed behavior summary

The reviewed implementation:

1. obtains the Android context from the provider;
2. calls `getObbDirs()`;
3. iterates over the returned OBB directories;
4. inspects entries in those directories;
5. attempts recursive deletion of eligible files/directories;
6. avoids following symbolic links or treats uncertain entries conservatively;
7. updates counters exposed by `removed()` and `left()`;
8. writes a log explaining that GILLA ships no OBB and that Unity could otherwise load game data from an OBB location.

The manifest excerpt declared the provider with `exported=false`.

### 21.2 Security properties worth verifying

A defensive review should verify the following properties in the exact implementation:

- **Path confinement:** every deletion target remains under one of the OBB directories returned for the application.
- **Canonicalization:** path comparisons do not rely on string-prefix checks alone.
- **Symbolic-link handling:** a symlink cannot redirect recursive traversal outside the intended directory.
- **Mount and storage handling:** secondary storage locations are handled safely.
- **Failure behavior:** permission errors, I/O errors, and partial deletion do not lead to unsafe fallback paths.
- **Concurrency:** repeated calls do not race while the directory tree changes.
- **Resource limits:** traversal handles unexpectedly large directory trees without unbounded resource consumption.
- **Observability:** the `removed` and `left` counters accurately represent outcomes and do not leak sensitive file names.

### 21.3 What the current evidence does and does not show

| Question | Current answer |
|---|---|
| Does the code inspect OBB directories? | Yes, in the shared excerpt. |
| Does it attempt to delete OBB entries? | Yes, in the shared excerpt. |
| Is the provider exported? | The shared manifest says `exported=false`. |
| Does it delete arbitrary files anywhere on storage? | Not demonstrated. |
| Does it create a remote entry point? | Not demonstrated. |
| Does it prove that external OBB data is a real attack vector? | No. |
| Has a path traversal or symlink vulnerability been reproduced? | No. |

### 21.4 Suggested test cases for an authorized local test build

Use disposable test data in an emulator or device controlled by the reviewer. Do not use personal or other applications' data.

| Test case | Safe expected outcome |
|---|---|
| Empty OBB directory | No crash; counters remain consistent. |
| One ordinary test file | Only the intended test file is removed. |
| Nested test directory | Traversal remains within the target OBB directory. |
| Read-only or inaccessible entry | Failure is handled without escaping the target directory. |
| Broken symlink | It is not followed as a path to another location. |
| Symlink to a directory outside the test tree | The outside directory is untouched. |
| Missing OBB directory | The operation completes safely. |
| Repeated invocation | No inconsistent state or crash. |

These are validation cases for the owner or an authorized reviewer. They are not instructions to alter another application's storage.

---

## 22. Unity Activity and Application Lifecycle

The Android activity `com.gilla.guard.GillaGameActivity` extends `UnityPlayerGameActivity`, placing it at the boundary between Android's application lifecycle and the Unity runtime.

### 22.1 Relevant lifecycle transitions

A Unity-based Android application can experience transitions such as:

- process creation;
- activity creation;
- Unity player initialization;
- XR subsystem initialization;
- activity resume;
- activity pause;
- focus gained or lost;
- activity recreation;
- process termination by Android.

The shared Java excerpt showed a custom override of `updateUnityCommandLineArguments(String)`. The method returns `null` after optionally logging that non-empty incoming arguments are ignored. This is the only specific launch-argument behavior established by the excerpt.

### 22.2 Review questions

The following questions should be answered from the activity and Unity lifecycle code:

1. Is the application state restored safely after activity recreation?
2. Are audio capture and Bluetooth routing stopped or restored consistently during pause/resume?
3. Are OpenXR sessions started and stopped according to lifecycle callbacks?
4. Are network sessions closed or suspended cleanly when the activity loses focus?
5. Are callbacks unregistered when their owning activity is replaced?
6. Are repeated initialization calls idempotent?
7. Are exceptions from native or Unity initialization handled without leaving a partially initialized state?

No lifecycle vulnerability has been established. The FMOD manager excerpt does, however, make lifecycle ordering worth reviewing because it retains an `Activity`, an `AudioManager`, and a broadcast receiver.

### 22.3 Command-line argument handling

Ignoring Unity command-line arguments may reduce the set of launch parameters consumed through this particular override. It should not be described as a complete hardening control without understanding all other argument sources and configuration paths.

The reviewed behavior is:

```text
Android launch / Unity activity
          |
          v
updateUnityCommandLineArguments(String)
          |
          +-- non-empty value: log that arguments are ignored
          |
          +-- return null
```

This diagram describes only the method excerpt. It does not describe all Unity startup configuration sources.

---

## 23. Gallery and MediaStore Data Handling

`com.gilla.gallery.GillaGallery` is a Java helper that writes image and video files into Android's media collection.

### 23.1 Observed processing path

The shared implementation indicates a flow similar to:

```text
Source file path
      |
      v
Check source file exists
      |
      v
Choose image or video MediaStore collection
      |
      v
Create or locate MediaStore record
      |
      v
Open file descriptor / output stream
      |
      v
Copy bytes using a fixed-size buffer
      |
      v
Finalize pending media record
      |
      v
Return or resolve MediaStore URI/path
```

This is a conceptual diagram of the observed operations, not a full reproduction of the class.

### 23.2 Input validation questions

The review should check:

- whether the source path can be influenced by untrusted game data;
- whether the source file must be inside an application-owned location;
- whether the MIME type is allowlisted or merely trusted from the caller;
- whether file names are sanitized for path separators and control characters;
- whether duplicate detection uses stable identifiers or only path/name/size;
- whether the code handles a source file that changes while it is being copied;
- whether partially written records are consistently deleted or finalized;
- whether URI permissions are granted only when needed.

### 23.3 Privacy implications

Saving a screenshot or video to MediaStore is a local user-visible media operation. It does not prove that media is uploaded to a remote service. Any upload claim would require evidence of a separate network path and an identifiable consumer of the resulting file or URI.

### 23.4 Current assessment

The class is a media-export helper. No remote execution, arbitrary file disclosure, or unauthorized upload has been demonstrated. Its main review focus is local file handling and correct MediaStore cleanup.

---

## 24. IL2CPP and Native-Code Boundary Review

The APK contains `libil2cpp.so`, `libunity.so`, and `libmain.so`, and the managed assembly inventory includes `Assembly-CSharp.dll`. This is consistent with Unity IL2CPP deployment.

### 24.1 Managed-to-native architecture

At a high level, an IL2CPP build converts managed game code into native code and uses the IL2CPP runtime to support managed metadata and runtime behavior. The APK still contains native code and metadata-related files, but a conventional Java decompiler does not reconstruct the original C# source from these components.

A simplified view is:

```text
Original C# scripts and managed assemblies
                  |
                  v
             IL2CPP build
                  |
          +-------+--------+
          |                |
          v                v
   Native game code   Metadata/runtime data
   (libil2cpp.so)     (global-metadata.dat)
          |                |
          +-------+--------+
                  |
                  v
              Unity runtime
```

This diagram is explanatory and does not assert the exact internal layout of this particular build.

### 24.2 The observed `GMW1` header

The first bytes reported for `global-metadata.dat` are:

```text
47 4D 57 31 01 00 00 00
```

The first four bytes render as `GMW1` in ASCII. The standard IL2CPP metadata signature commonly expected by tools was not present in this file as supplied. Il2CppDumper rejected the file with an invalid-metadata error.

Only the following conclusions are justified:

- the file is binary data;
- the leading bytes are `GMW1` plus additional binary values;
- the tested Il2CppDumper version did not accept it as standard metadata;
- the file's exact container or transformation format is unknown.

It is not possible to conclude from these observations alone that the file is encrypted, compressed, obfuscated, protected by a particular vendor, or intentionally modified for anti-cheat.

### 24.3 Preservation and compatibility

Keep the original file unchanged and record its hash. If another legitimate tool or vendor-supported workflow is used, record the tool version and the exact input file hash. Do not patch the signature bytes to force a parser to accept the file; this would alter the evidence and does not transform the underlying format.

### 24.4 Native boundary review topics

For any native method exposed to Java or managed code, review:

- input pointer validity;
- buffer length and capacity;
- integer conversion and overflow handling;
- lifetime of direct buffers;
- thread ownership;
- null handling;
- return codes and error propagation;
- resource cleanup after exceptions;
- whether a caller can provide unexpectedly large or malformed values.

These are general native-boundary review topics. No memory corruption or native-code vulnerability has been demonstrated in the available excerpts.

### 24.5 Known limitation

The actual C# method bodies for `GillaIntegrity`, `GillaNetGuard`, `GillaModeration`, and the other `Assembly-CSharp` types were not reconstructed in the material provided. Their presence in a registry is useful for prioritization but is not enough to make implementation-level security claims.

---

## 25. FMOD Audio Pipeline: Detailed Review

The Java classes shared under `org.fmod` show an Android audio integration layer. The review should keep playback and microphone capture separate because their data flows and privacy implications differ.

### 25.1 Playback path in `FMODAudioDevice`

The shared `run()` method:

1. checks whether the worker should remain active;
2. asks native FMOD code for audio parameters using `fmodGetInfo(...)`;
3. computes a minimum and desired `AudioTrack` buffer size;
4. creates an `AudioTrack` instance;
5. allocates a direct `ByteBuffer` and a byte array when initialization succeeds;
6. requests output data through `fmodProcess(ByteBuffer)`;
7. copies the direct buffer into the byte array;
8. writes the bytes to `AudioTrack`;
9. releases the track when playback is stopped or a relevant state changes.

This indicates an audio playback loop. The `AudioTrack` output code alone is not microphone capture.

### 25.2 Capture-related declarations

The same class contains:

- `startAudioRecord(int, int, int)`;
- `stopAudioRecord()`;
- a reference to an auxiliary object represented by JADX as an inner class;
- a native declaration `fmodProcessMicData(ByteBuffer, int)`.

The excerpt shows the existence of a capture-related worker object and a native processing method declaration. It does not include the inner object's implementation and does not show a visible invocation of `fmodProcessMicData` in the displayed `run()` method.

### 25.3 Lifecycle and thread review

Potential code-quality questions from the visible implementation include:

- `start()` calls `stop()` when a thread reference already exists;
- `stop()` clears a running flag and joins the worker thread;
- interrupted joins are caught, but the shared excerpt does not show an interrupt restoration or explicit error report;
- `isRunning()` checks the thread reference and its liveness;
- a separate capture thread is created through the auxiliary object;
- the `AudioTrack` is released when the playback loop ends.

These patterns deserve review for deadlocks, stale references, race conditions, and cleanup consistency. They are not proof of a remotely triggerable denial of service. A reproducible local crash or hang would still need to be tied to a reachable input and assessed for impact.

### 25.4 Buffer arithmetic and native parameters

The playback buffer size is derived from values returned by native FMOD calls and Android's `AudioTrack.getMinBufferSize`. A careful source review should confirm:

- values returned by `fmodGetInfo` are valid for the target device;
- multiplication and alignment cannot overflow;
- a negative or invalid minimum buffer size is handled;
- buffer allocation sizes remain within reasonable limits;
- native processing never writes beyond the direct buffer capacity;
- the playback loop handles a failed `AudioTrack` state safely.

No invalid buffer or memory corruption condition was demonstrated by the Java excerpt.

### 25.5 `FmodAndroidAudioManager`

The class stores an `Activity`, an `AudioManager`, a `BroadcastReceiver`, a Bluetooth preference flag, and SCO connection state. It starts/stops Bluetooth SCO and inspects available input/output devices.

Review topics:

- whether `setActivity()` always runs before calls that use `AudioManager`;
- whether the receiver is unregistered for every activity replacement and final shutdown path;
- whether calls can race across threads;
- whether Bluetooth SCO is stopped on all failure paths;
- whether route changes are propagated correctly to the recording object;
- whether the singleton instance can be accessed concurrently during initialization.

The shown `getInstance()` implementation is a simple lazy singleton without visible synchronization. Whether that creates a practical problem depends on how and when the class is accessed. No concurrency bug has been reproduced.

### 25.6 What is still required

The most useful missing class is the inner class displayed by JADX as `FMODAudioDevice$a` or a similar generated name. Its `run()` method may show how `AudioRecord` samples are acquired and delivered to FMOD. The implementation of `fmodProcessMicData` is native and would require analysis of the relevant native library to understand its behavior.

---

## 26. Photon AudioInAEC and Voice Pipeline

The shared Photon audio code belongs to `com.exitgames.photon.audioinaec` and includes `AudioInAEC`, `AppRTCAudioManager`, `AppRTCBluetoothManager`, and `AppRTCUtils`.

### 26.1 Audio capture characteristics observed

The `AudioInAEC` excerpt indicates:

- Android `AudioRecord` capture;
- 16-bit PCM samples;
- mono/stereo configuration based on parameters;
- `VOICE_COMMUNICATION` as the selected Android audio source in the shared code;
- optional acoustic echo cancellation;
- optional automatic gain control;
- optional noise suppression;
- a data callback that receives audio samples;
- routing support for communication devices.

This is a common design for real-time voice communication. It establishes a capture capability, not the destination or retention policy of the samples.

### 26.2 Audio route management

The AppRTC manager code supports routing to devices such as:

- built-in speaker;
- earpiece;
- wired headset;
- Bluetooth headset.

It requests audio focus, starts/stops Bluetooth management, and changes route state in response to device availability. The separate Bluetooth manager interacts with the Android Bluetooth Headset profile and SCO audio state.

### 26.3 Device information logging

`AppRTCUtils` logs values such as Android release, SDK version, brand, device, build ID, hardware, manufacturer, model, and product. In the supplied excerpt, these values are passed to Android logging methods. No transmission to a server was shown.

### 26.4 Voice-data path that remains unresolved

The following chain should be documented with actual call references:

```text
Android microphone permission
          |
          v
AudioRecord / FMOD / AudioInAEC
          |
          v
PCM sample callback or native buffer
          |
          v
GillaVoiceChat / Photon Voice integration
          |
          v
Encoding and transport layer
          |
          v
Remote voice receiver / service
```

The existence of each named library does not establish that each stage is used in every session. The callback consumers and runtime state must be traced before drawing a conclusion.

### 26.5 Privacy and consent checks

For a privacy review, document:

- how microphone permission is requested;
- whether the operating system permission is granted;
- whether the in-game microphone setting is enabled;
- push-to-talk behavior;
- mute behavior;
- behavior when the application loses focus;
- behavior when the headset enters standby;
- whether capture stops on disconnect or application pause;
- whether voice data is retained, recorded, moderated, or transmitted to another service;
- what notice is provided to the player.

No hidden or non-consensual recording has been demonstrated in the evidence reviewed.

---

## 27. Multiplayer Trust Boundaries

The assembly inventory suggests several networking layers, but it does not reveal the actual authority model. This distinction is central to a multiplayer security review.

### 27.1 Client, transport, and server roles

A conceptual multiplayer architecture may contain:

```text
Player A client                 Player B client
      |                               |
      +---------------+---------------+
                      |
                      v
             Multiplayer transport
                      |
                      v
         Room / simulation authority
                      |
                      v
             Backend services
```

This is a generic illustration only. It does not state whether GILLA uses a dedicated server, a host-client, a Photon-managed room, or another topology.

### 27.2 Questions that determine the authority model

The following must be established from configuration and code:

- who creates and owns a room;
- who is the simulation state authority;
- which player or process may write each networked property;
- whether players can transfer authority;
- whether critical actions are validated by a trusted server;
- whether the backend maintains inventory and purchase state;
- whether the client can submit arbitrary match results;
- how reconnects and host migration are handled.

### 27.3 High-value state that should not rely only on client trust

For a typical online game, a reviewer should identify the authoritative source for:

- account identity;
- display-name policy;
- item ownership;
- purchases and entitlements;
- room membership;
- inventory changes;
- rewards and progression;
- moderation actions;
- match outcomes;
- persistent player statistics.

The exact GILLA data model has not been established from the provided excerpts. These entries are review topics, not claims about the current implementation.

### 27.4 Protocol validation principles

At a high level, network messages should be validated for:

- message type and expected schema;
- field presence and type;
- numeric range;
- string length and character policy;
- object ownership;
- state-transition validity;
- timing and rate limits;
- authentication and authorization context.

The client should not be treated as a trusted authority merely because it runs an unmodified APK. Conversely, the presence of Photon or Fusion does not prove that the server trusts the client. The implementation must be inspected.

### 27.5 Evidence required before reporting a network flaw

A credible report should include an authorized test account, controlled room, repeatable request/response evidence, the expected server decision, the observed server decision, and a clear impact statement. Do not publish live tokens, room credentials, player identifiers, or private endpoint secrets.

---

## 28. Integrity, Moderation, and Abuse-Prevention Review

The initialization registry contains several names that are useful for finding the game's integrity and moderation logic. The method bodies were not provided, so this chapter defines the questions that should be answered rather than asserting what the system does.

### 28.1 Priority classes and evidence status

| Class | Registered method(s) | Current evidence | Main question |
|---|---|---|---|
| `GillaIntegrity` | `NoteStart` | Registry entry only | What integrity event is recorded at startup? |
| `GillaSceneGuard` | `Install` | Registry entry only | What scene state or lifecycle does it observe? |
| `GillaNetGuard` | `Forget` | Registry entry only | What state does it clear, and what does the class validate? |
| `GillaMoveCheck` | `Boot`, `Forget` | Registry entry only | Are movement constraints checked locally, remotely, or both? |
| `GillaItemCheat` | `Forget` | Registry entry only | What item-related state is handled? |
| `GillaItemProof` | `Forget` | Registry entry only | What is meant by “proof” in this context? |
| `GillaKeysAtRest` | `WatchProbes` | Registry entry only | What objects or state are being monitored? |
| `GillaModeration` | `Boot`, `Forget` | Registry entry only | Who can moderate and how are permissions checked? |
| `GillaBotReport` | `Boot`, `Forget` | Registry entry only | How are reports created and delivered? |
| `ModMenuAccess` | `Forget`, `Report` | Registry entry only | What menu is controlled and which roles may access it? |

**Additional static observations (December 24, 2026):** the focused registry output also included `GillaBanHammer.Boot`, `GillaBotReport.Boot`, `GillaModeration.Boot`, `GillaMoveCheck.Boot`, `GillaOutOfMap.Boot`, `GillaOwnerWatch.Boot`, `GillaOfflineReport.Boot`, `GillaVoiceChecks.Boot`, `GillaSceneGuard.Install`, `GillaKeysAtRest.WatchProbes`, and `ModMenuAccess.Report`, alongside multiple `Forget`/`Fresh` registrations. The raw `loadTypes` values and their phase labels are recorded in Section 80. These names and registrations establish neither detection rules nor successful execution.

The same review found `DeviceApplicationIntegrityClient` and `DeviceApplicationIntegrity` strings in `globalgamemanagers.assets`, plus exported Meta token functions in `libovrplatformloader.so`. No direct import of those functions was found in the other inspected `.so` dynamic-symbol tables, and the targeted string scan of `libil2cpp.so` did not find their names. Dynamic lookup remains a general possibility because some libraries import dynamic-loader functions, but no specific `dlsym` call for these Meta functions was established.

### 28.2 Client-side integrity is not server-side authorization

A client-side integrity component can help detect local anomalies, report events, or prevent accidental misuse. However, a client can be modified in principle, so high-impact decisions should be validated by a trusted backend where appropriate.

This is an architectural principle, not a claim that GILLA's checks are client-only. The current evidence does not show where the checks execute or what the backend independently verifies.

### 28.3 Moderation controls

A moderation review should establish:

- which roles can mute, kick, ban, or otherwise restrict players;
- how moderator identity is established;
- whether the server checks moderator permissions for every action;
- whether actions are logged with actor, target, timestamp, and reason;
- whether there is an appeal or reversal path;
- whether reports are rate-limited and deduplicated;
- whether private report content is visible only to authorized staff;
- whether moderator actions can be replayed or forged.

Class names such as `GillaBanHammer`, `GillaMutes`, `GillaModeration`, and `GillaBotReport` indicate relevant feature areas but do not reveal who can invoke them.

### 28.4 Abuse prevention and privacy balance

Integrity and anti-abuse systems should collect only the information needed to protect the service, communicate their behavior clearly where appropriate, and restrict access to sensitive reports. A good review assesses false positives, appeal mechanisms, retention, and staff access as well as detection coverage.

---

## 29. Privacy and Data-Flow Assessment

This chapter consolidates the privacy-relevant evidence from the microphone, gallery, LIV, and device-information components.

### 29.1 Data categories suggested by the inventory

| Data category | Related code or library | What is known |
|---|---|---|
| Microphone samples | FMOD, AudioInAEC, Photon Voice | Capture and audio-processing capabilities are present. Destination is not established. |
| Device information | `AppRTCUtils` | Shared code logs device/build properties locally. Network transmission was not shown. |
| Screenshots and videos | `GillaGallery`, NativeGallery, ScreenCapture modules | Media export/integration is present. Upload behavior is not established. |
| Voice route state | FMOD/AppRTC Bluetooth managers | Bluetooth and audio-device state is queried. |
| Player identifiers | Photon/PlayFab-related components | Services are present; exact identifiers and payloads were not provided. |
| Moderation reports | GILLA report-related class names | Report classes are listed; contents and recipients are unknown. |
| LIV capture/streaming | LIV assemblies | Capture/streaming capability is present; actual activation and data destination are unknown. |

### 29.2 Data-flow evidence standard

To make a reliable statement that data leaves the device, the review should identify all of the following:

1. the source of the data;
2. the code that reads or serializes it;
3. the function that initiates the network request or stream;
4. the destination or service role;
5. the conditions that enable the transfer;
6. whether the transfer is visible to or controlled by the player;
7. whether the transfer is encrypted and authenticated;
8. whether data is retained after transmission.

A microphone permission, audio library, camera/capture dependency, or device-info logger does not meet this evidence standard by itself.

### 29.3 Local data handling

For files and local state, review:

- whether data is stored in app-private or shared locations;
- whether files are encrypted where necessary;
- whether data is deleted on logout or account removal;
- whether debug logs include identifiers or private content;
- whether temporary recordings or media files remain after a session;
- whether backups can include sensitive data;
- whether URI permissions are revoked when no longer needed.

No local-storage disclosure or unauthorized media access has been demonstrated from the shared excerpts.

### 29.4 Privacy questions for the application owner

The following questions would help complete a privacy assessment:

- Is voice chat recorded or transcribed?
- Are voice clips retained for moderation, and for how long?
- Are voice reports submitted only after a user action, or can the system submit them automatically?
- What LIV capture and streaming features are enabled in the production build?
- Are screenshots/videos uploaded or only saved locally?
- Which device identifiers are collected, and for what purpose?
- Which third-party processors receive player or session data?
- What retention and deletion policies apply?

These are open questions, not allegations.

---

## 30. OpenXR and Quest Runtime Review

The shared files indicate that the application is configured for a Unity/OpenXR-based VR runtime and declares compatibility with multiple Quest devices.

### 30.1 OpenXR plugin information

Observed configuration:

```json
{
  "name": "OpenXR XR Plugin",
  "version": "1.17.1",
  "libraryName": "UnityOpenXR",
  "displays": [{ "id": "OpenXR Display" }],
  "inputs": [{ "id": "OpenXR Input" }]
}
```

This establishes the declared plugin name, version, library name, and display/input identifiers in the shared JSON. It does not establish that every optional OpenXR feature listed in the assembly inventory is active.

### 30.2 XR-related managed assemblies

The inventory includes:

- `Unity.XR.OpenXR.dll`;
- `Unity.XR.Management.dll`;
- `Unity.XR.CoreUtils.dll`;
- `Unity.XR.OpenXR.Features.MetaQuestSupport.dll`;
- `Unity.XR.OpenXR.Features.OculusQuestSupport.dll`;
- `Unity.XR.OpenXR.Features.MockRuntime.dll`;
- `Unity.XR.OpenXR.Features.RuntimeDebugger.dll`;
- `Unity.XR.OpenXR.Features.ConformanceAutomation.dll`;
- `Unity.XR.OpenXR.TestTooling.dll`;
- `Oculus.Platform.dll`.

Some names suggest development, diagnostic, mock-runtime, or conformance functionality. Their presence in the assembly list does not prove that the corresponding features are enabled or reachable in the production session. Runtime feature configuration and actual initialization paths are needed.

### 30.3 Startup options

The shared startup configuration lists OpenXR, Vulkan, rendering, audio-latency, and other runtime flags. The exact semantics of internal flags may depend on the Unity and XR runtime versions. Unknown options should be recorded verbatim and not assigned an unsupported security meaning.

### 30.4 XR-specific security topics

A defensive review may cover:

- permission prompts for microphone and any other sensor access;
- lifecycle transitions when the headset enters standby;
- safe handling of controller and hand-tracking inputs;
- trust boundaries for remote LIV capture features;
- validation of remote camera or streaming configuration;
- exposure of runtime-debug or test features;
- logging of headset or user identifiers;
- resource cleanup after XR session loss.

No XR runtime vulnerability has been demonstrated by the files shared so far.

---

### 30.5 December 24, 2026 — serialized Android XR manager and loader chain

The Unity object inventory and raw serialized references produced this chain:

```text
XRGeneralSettings (object 3709; "Android Settings")
  └── XRManagerSettings (object 3671; "Android Providers")
        └── OpenXRLoader (object 3699)
```

The raw reference scan found object 3709 pointing to object 3671, and object 3671 pointing to object 3699. Object 3699 identifies the `OpenXRLoader` MonoScript. Separately, `OpenXRSettings` (object 3712) contains references to the serialized feature/profile objects listed below. This is a configuration/reference graph; it does not prove that initialization succeeds on a particular headset.

### 30.6 Serialized OpenXR feature flags

The inspected `OpenXRSettings` collection referenced 22 Android feature/profile components. Their serialized `m_enabled` values were read from the corresponding `MonoBehaviour` records:

| Object ID | Feature | `m_enabled` |
|---:|---|---:|
| 3710 | `MetaQuestFeature` | 1 |
| 3714 | `FoveatedRenderingFeature` | 1 |
| 3674 | `OculusTouchControllerProfile` | 1 |
| 3679 | `AndroidMouseInteractionProfile` | 0 |
| 3713 | `ApiLayersFeature` | 0 |
| 3725 | `SpaceWarpFeature` | 0 |
| 3675 | `AutomaticDynamicResolutionFeature` | 0 |
| 3706 | `ConformanceAutomationFeature` | 0 |
| 3726 | `DebugUtilsFeature` | 0 |
| 3683 | `DPadInteraction` | 0 |
| 3720 | `EyeGazeInteraction` | 0 |
| 3703 | `HandCommonPosesInteraction` | 0 |
| 3717 | `HandInteractionProfile` | 0 |
| 3707 | `KHRSimpleControllerProfile` | 0 |
| 3728 | `MetaQuestTouchPlusControllerProfile` | 0 |
| 3685 | `MetaQuestTouchProControllerProfile` | 0 |
| 3686 | `MicrosoftHandInteraction` | 0 |
| 3711 | `MockRuntime` | 0 |
| 3718 | `OculusQuestFeature` | 0 |
| 3724 | `PalmPoseInteraction` | 0 |
| 3681 | `RuntimeDebuggerOpenXRFeature` | 0 |
| 3684 | `XrPerformanceSettingsFeature` | 0 |

Three of the 22 inspected components therefore have `m_enabled = 1` in this serialized Android configuration: Meta Quest support, Foveated Rendering, and the Oculus Touch controller interaction profile. The Oculus Touch profile being enabled while `OculusQuestFeature` is disabled is not inherently contradictory: one is an input interaction profile and the other is a platform-support feature. The Meta Quest and Oculus Quest feature objects are distinct.

The `HandTracking` string offset previously checked at `0x7B932C` falls inside object 3686, whose actual profile name is `MicrosoftHandInteraction` and whose extension string is `com.unity.openxr.feature.input.handtracking` / `XR_MSFT_hand_interaction`. It is **not** the `AndroidMouseInteractionProfile` object 3679. This corrects an earlier provisional association. The inspected Microsoft hand interaction, common hand poses, hand interaction, and palm pose components all have `m_enabled = 0`. Searches of the examined files did not identify the Unity XR Hands package or the usual `XRHandSubsystem` / `XR_EXT_hand_tracking` strings. This is a bounded negative search, not proof that no custom hand tracking exists elsewhere.

### 30.7 `InputSystem_Actions` and generic XR bindings

Object 3690 identifies an `InputActionAsset` named `InputSystem_Actions`. Its `Player` action map contains actions including `Move` (`Vector2`), `Look`, `Attack`, `Interact`, `Hold`, `Crouch`, `Jump`, `Previous`, `Next`, and `Sprint`. The asset also contains UI actions such as `Navigate`, `Submit`, `Cancel`, `Point`, `Click`, `RightClick`, `MiddleClick`, `ScrollWheel`, `TrackedDevicePosition`, and `TrackedDeviceOrientation`.

Observed generic XR bindings include:

- `<XRController>/{Primary2DAxis}`
- `<XRController>/{PrimaryAction}`
- `<XRController>/trigger`
- `<XRController>/secondaryButton`
- `<XRController>/devicePosition`
- `<XRController>/deviceRotation`

The asset also includes bindings for Gamepad, Keyboard, Touch, and Joystick. A byte-pattern scan of the inspected `globalgamemanagers.assets` found no other object with a direct reference to object 3690; the only match was the `InputActionAsset` record itself. The subsequent MonoBehaviour-to-MonoScript inventory likewise identified object 3690 as an `InputActionAsset`, but did not identify a separate `PlayerInput`, `PlayerInputManager`, or `InputActionReference` component consuming it in that file. Editor-only strings such as `PlayerInputEditor` and `PlayerInputManagerEditor` are not evidence of runtime components. The asset's bindings establish declared input paths, not the complete runtime input wiring.

## 31. Build Provenance and Artifact Verification

A public security report is only as reliable as the artifact it describes. This chapter defines the minimum provenance information to preserve for future comparisons.

### 31.1 Artifact identity

For each APK under review, preserve:

- original filename;
- byte size;
- SHA-256 hash;
- package name;
- version name and version code;
- signing certificate SHA-256 fingerprint;
- acquisition date and source;
- device or distribution channel from which it was obtained;
- extraction tool and version;
- analysis tool and version.

Avoid publishing account details, private download links, authentication tokens, or personal directory paths.

### 31.2 APK hash versus certificate fingerprint

These two values answer different questions:

- The **APK SHA-256** identifies the exact bytes of one APK file. Rebuilding, resigning, or changing any byte normally changes the hash.
- The **certificate SHA-256 fingerprint** identifies the certificate used to sign the APK. Multiple releases can have different APK hashes but the same signing certificate fingerprint.

A matching certificate fingerprint between two builds is useful evidence of signer continuity. It is not proof that every file in the APK is safe or that the distribution channel is legitimate.

### 31.3 Certificate interpretation

The shared certificate details report RSA-2048, exponent 65537, and SHA256withRSA. Those are conventional parameters. The subject string `CN=Gilla, O=Gilla` is self-asserted certificate metadata; it does not independently verify the legal identity of the publisher.

The `Issuer` field was not included in the supplied excerpt. Do not label the certificate self-signed unless the complete certificate details and signature verification support that conclusion.

### 31.4 Build GUID and unrelated UUID

The Unity startup file contains a `build-guid` value. A separate UUID was also shared without context. Neither should be called a credential or secret solely because it is a UUID-shaped string.

Before publishing any identifier, record:

- the exact file where it appeared;
- the field name, if any;
- whether it is repeated across builds;
- whether it is visible in official public artifacts;
- whether it grants access or merely identifies a build/resource.

If its meaning remains unknown, omit it from public documentation or mark it as redacted/unattributed.

---

## 32. Risk Rating and Evidence Confidence

The report intentionally avoids assigning a numerical severity to items that are not vulnerabilities. The following framework can be used if a concrete issue is later demonstrated.

### 32.1 Evidence confidence

| Confidence | Definition | Example |
|---|---|---|
| High | Direct implementation or reproducible behavior has been examined | A verified method body or repeatable test result |
| Medium | Multiple consistent artifacts support the interpretation, but a key implementation detail is missing | Manifest entry plus matching component code |
| Low | Based mainly on a name, dependency, or incomplete excerpt | A class named `GillaNetGuard` appears in a registry |
| Unknown | Source context or provenance is missing | UUID pasted without file path |

### 32.2 Severity requires impact and reachability

A potential weakness should not be given a severity based only on the name of a class or on a theoretical risk. A severity assessment should consider:

- whether an attacker can reach the affected code;
- whether authentication is required;
- whether the attacker must already be a player or room member;
- whether the issue affects one user or multiple users;
- confidentiality impact;
- integrity impact;
- availability impact;
- required privileges and user interaction;
- reproducibility and reliability;
- whether a server-side control prevents the impact.

### 32.3 Current confidence table

| Topic | Evidence confidence | Reason |
|---|---|---|
| Package and version | High for the shared APK | Manifest values were supplied. |
| `GillaObbGuard` behavior | High for the reviewed method excerpt | Java implementation was provided. |
| `GillaGallery` behavior | High for the reviewed method excerpt | Java implementation was provided. |
| FMOD playback loop | High for visible Java operations | `FMODAudioDevice` excerpt was provided. |
| Microphone transmission destination | Unknown | Callback consumers/native implementation are missing. |
| GILLA integrity behavior | Low | Only class/method registry names were supplied. |
| Multiplayer authority model | Low | Assemblies are listed; topology and backend rules are absent. |
| Certificate parameters | Medium pending local verification | Viewer output was shared; `apksigner` verification is pending. |
| Metadata transformation | Unknown | `GMW1` header observed; format not identified. |

### 32.4 Current vulnerability status

No vulnerability in this review has reached the threshold of a confirmed, reproducible security finding. This is a statement about the current evidence, not a certification that the application is secure.

---

## 33. Expanded Evidence Ledger

The ledger links every major conclusion to the kind of material that supports it. Add exact source paths and line numbers when the original files are available.

| Evidence ID | Artifact or excerpt | Observation supported | Limitation |
|---|---|---|---|
| E-001 | `AndroidManifest.xml` | Package, version, SDK levels, permissions, device metadata | Shared excerpt may not contain the complete merged manifest |
| E-002 | `AndroidManifest.xml` | `GillaGameActivity` declaration | Activity implementation requires full lifecycle review |
| E-003 | `AndroidManifest.xml` | `GillaObbGuard` provider marked not exported | Does not prove behavior outside the reviewed class |
| E-004 | `GillaObbGuard` Java class | OBB directory scanning/deletion behavior | Runtime behavior not tested |
| E-005 | `GillaGameActivity` Java class | Command-line arguments are ignored in the override | Other configuration paths are not covered |
| E-006 | `GillaGallery` Java class | Image/video export to MediaStore | Upload path not shown |
| E-007 | `FmodAndroidAudioManager` Java class | Bluetooth SCO and input/output device management | Lifecycle and concurrency not tested |
| E-008 | `FMODAudioDevice` Java class | Audio playback loop and capture-related declarations | Inner class and native methods unavailable |
| E-009 | Photon `AudioInAEC` Java class | AudioRecord capture and audio processing | Callback destination not shown |
| E-010 | AppRTC audio classes | Routing and Bluetooth management | No evidence of remote transmission in these classes alone |
| E-011 | AppRTC utility class | Device information is logged | No transmission path shown |
| E-012 | `INotificationSideChannel` interface | Binder notification transaction definitions | No published GILLA implementation identified |
| E-013 | Unity OpenXR JSON | Plugin name/version and display/input IDs | Does not show all runtime feature toggles |
| E-014 | Unity startup configuration | Rendering/XR/runtime settings and build GUID | Internal flag semantics may be version-specific |
| E-015 | Initialization registry JSON | GILLA and third-party class/method names | Does not include method bodies |
| E-016 | Assembly inventory JSON | Managed assembly names | Versions and actual runtime use are not provided |
| E-017 | `global-metadata.dat` header | `GMW1` bytes | Format and transformation unknown |
| E-018 | Il2CppDumper error | Tool rejected the supplied metadata | Only establishes compatibility failure for that attempt |
| E-019 | Certificate viewer output | Subject, serial, validity, key and fingerprints | Needs local verification against the exact APK |
| E-020 | Gradle metadata properties | AGP version string and metadata version | Does not provide a full build environment |
| E-021 | `R` classes and `public.xml` | Resource identifiers | Not the final resource text or feature logic |
| E-022 | `bitter.jnibridge` classes | Java-to-native proxy/bridge pattern | Actual native call targets not established |
| E-023 | UUID string | UUID-shaped identifier | File, purpose, and exposure unknown |

### 33.1 Evidence quality improvements

For each entry, improve traceability by recording:

- exact relative path inside the APK;
- exact class or JSON object path;
- tool and version used to extract it;
- original file hash;
- whether the observation is direct or inferred;
- reviewer and review date;
- whether the observation was independently reproduced.

### 33.2 Evidence retention

Retain the original APK and extracted files in a private, access-controlled location. The public GitHub repository should contain only information that is safe and appropriate to disclose. Do not commit user data, private account files, personal screenshots, session tokens, or private signing material.

---

## 34. Authorized Test Plan

This plan is designed for defensive validation by the application owner or a reviewer who has explicit permission. It avoids testing against unrelated players, accounts, devices, or production services without authorization.

### 34.1 Test environment requirements

Before testing, define:

- written authorization and permitted scope;
- exact APK hash and version;
- dedicated test device or emulator;
- test account(s) owned by the reviewer;
- test room or staging environment;
- time window and rate limits;
- contact for stopping the test;
- process for reporting unexpected impact;
- data retention and deletion plan.

### 34.2 Static review phase

| Task | Goal | Evidence to preserve |
|---|---|---|
| Extract final manifest | Inventory Android entry points | Manifest and APK hash |
| Inventory permissions | Map requested platform capabilities | Permission list and code references |
| Review exported components | Identify component boundaries | Component table with attributes |
| Review GILLA Java classes | Understand Android-specific behavior | Class excerpts and source paths |
| Review initialization registry | Prioritize managed code | Original JSON and hash |
| Review assembly inventory | Identify dependencies | Names, versions if available, hashes |
| Review certificate | Establish signer fingerprint | Full certificate output |

### 34.3 Local runtime phase

Use only a test device and a build/account within the authorized scope. Confirm normal behavior first, then test error handling and lifecycle boundaries without trying to affect other users.

Suggested non-invasive observations:

- application launch and clean shutdown;
- permission denied and permission granted paths;
- pause/resume and headset standby;
- microphone disabled/enabled states;
- Bluetooth device connect/disconnect;
- loss and restoration of network connectivity;
- missing or inaccessible local media files;
- repeated initialization and shutdown;
- expected failure handling when a dependency is unavailable.

### 34.4 Network phase

Network testing should use a staging environment or explicit owner approval. Document only traffic generated by test accounts. Check authentication, authorization, server-side validation, error handling, and session expiration. Avoid replaying, modifying, or sending messages that could disrupt production players or expose another user's data.

### 34.5 Stop conditions

Stop testing immediately if any of the following occurs:

- unexpected access to another user's data;
- disruption of a production room or service;
- account lockout or penalty outside the test account;
- device instability or data loss;
- discovery of a credential or private key;
- uncertainty about whether an action is within the approved scope.

### 34.6 Exit criteria

A test phase is complete only when the reviewer has:

- documented the exact artifact/version;
- preserved reproducible evidence;
- separated expected behavior from unexpected behavior;
- assessed impact;
- recorded false positives and limitations;
- written a clear mitigation recommendation where needed.

---

## 35. Reproducibility and Evidence Preservation

The following commands are intended for local artifact identification and verification. They do not access remote accounts or services.

### 35.1 Calculate the APK SHA-256 on Windows PowerShell

```powershell
Get-FileHash .\GILLA.apk -Algorithm SHA256
```

### 35.2 Calculate a metadata file hash

```powershell
Get-FileHash .\assets\bin\Data\Managed\Metadata\global-metadata.dat -Algorithm SHA256
```

### 35.3 Verify APK signature and print certificate information

With Android SDK Build Tools installed:

```powershell
apksigner verify --print-certs .\GILLA.apk
```

### 35.4 Inspect APK package metadata

With Android SDK Build Tools installed:

```powershell
aapt dump badging .\GILLA.apk
```

This can help confirm package/version metadata. Preserve the command output and the tool version used.

### 35.5 Record file size

```powershell
Get-Item .\GILLA.apk | Select-Object Name, Length, LastWriteTime
```

### 35.6 Evidence manifest example

A small text file can record the evidence set for each review run:

```text
Review ID: GILLA-STATIC-2026-12-23
APK filename: GILLA.apk
APK SHA-256: <record exact output>
Package: com.playgilla.gilla
Version name: 0.1.0
Version code: 513271
Extraction tool: <name and version>
Decompiler: JADX <version>
Signature tool: apksigner <version>
Reviewer notes: <scope and limitations>
```

Do not replace the original artifact after recording its hash. If a new version is reviewed, create a separate evidence record.

---

## 36. GitHub Repository Maintenance

This repository is intended as public technical documentation. It should not become a storage location for sensitive artifacts or unverified claims.

### 36.1 Recommended repository layout

```text
.
├── README.md
├── LICENSE                 # Add only after choosing an appropriate license
├── SECURITY.md             # Responsible disclosure contact/process, if applicable
├── CHANGELOG.md            # Document changes to this research record
├── docs/
│   ├── evidence-ledger.md
│   ├── component-inventory.md
│   ├── network-review.md
│   ├── privacy-review.md
│   └── findings/
│       └── TEMPLATE.md
└── evidence-private/       # Do not commit; keep outside the public repository
```

The `evidence-private/` entry is shown only to illustrate a local working layout. It should be excluded from Git and should not be uploaded to the public repository.

### 36.2 Suggested `.gitignore`

```gitignore
# Local APKs and extracted application data
*.apk
*.aab
*.obb
*.dex
*.so
*.dll
*.dat

# Local analysis output
*.log
*.tmp
*.dump
*.bin

# Signing material and secrets
*.jks
*.keystore
*.p12
*.pfx
.env
.env.*

# Local evidence directories
/evidence-private/
/private/
/local-analysis/
```

Review the ignore list before use. Some file types may be intentionally needed for a private, authorized lab, but should not be committed publicly by default.

### 36.3 Public disclosure hygiene

Before pushing a change, check for:

- API keys, access tokens, refresh tokens, or session cookies;
- private signing keys and keystore passwords;
- private endpoints or staging credentials;
- usernames, account IDs, device serials, or personally identifying data;
- voice recordings, screenshots, or player reports;
- proprietary source code or assets that are not authorized for redistribution;
- exploit instructions that would affect unrelated users.

### 36.4 Change management

Each meaningful README update should state:

- date of the update;
- sections changed;
- new evidence added;
- conclusions changed;
- whether the change corrects earlier wording;
- whether the artifact version changed.

Do not silently change a confirmed observation into a confirmed vulnerability. Keep the evidence and classification separate.

---

## 37. Open Questions and Evidence Requests

The following list captures the highest-value missing evidence. It is ordered by how much it would improve the current understanding, not by certainty that a defect exists.

### 37.1 Highest-priority missing material

1. Full final `AndroidManifest.xml` from the exact APK.
2. Full `GillaIntegrity` type information and method references.
3. Full `GillaNetGuard` type information and method references.
4. Full `GillaSceneGuard` type information and method references.
5. Full `GillaModeration` type information and method references.
6. `GillaPlayFabRoute` and `NetworkBootstrap` references.
7. `GillaVoiceChat`, `GillaVoiceChecks`, and `GillaPushToTalk` references.
8. The implementation of the FMOD audio-recording inner class.
9. The consumers of Photon AudioInAEC data callbacks.
10. The complete certificate details, including issuer and verification output.

### 37.2 Build and version context

- What exact Unity editor/runtime version produced this APK?
- What exact IL2CPP metadata format or generation path is in use?
- Which versions of Fusion, Photon Voice, PlayFab, and LIV are included?
- Is this a public production build or a test/development build?
- Does the APK hash match a version distributed through an official channel?

### 37.3 Server-side context

Only the service owner can provide definitive answers about backend policy. Useful authorized materials include:

- staging API schema;
- authentication configuration;
- room/session authority configuration;
- server-side validation rules;
- moderation permission model;
- privacy and retention documentation;
- versioned service release notes.

No credentials or private production configuration should be placed in this public repository.

### 37.4 Question tracking

Use an issue tracker to record each question with:

- an ID;
- the evidence currently available;
- the exact missing artifact;
- the owner responsible for answering it;
- status (`open`, `in review`, `answered`, `not applicable`);
- date of the last update.

---

## 38. Glossary

| Term | Meaning in this report |
|---|---|
| APK | Android application package. |
| ADB | Android Debug Bridge, used to communicate with an Android device. |
| Android manifest | XML metadata describing application components, permissions, and platform configuration. |
| AppRTC | A family of WebRTC-related audio utilities used for real-time communication. |
| Binder | Android inter-process communication mechanism. |
| Build GUID | Identifier associated with a particular Unity build. |
| Certificate fingerprint | Hash of a certificate, commonly used to compare signer identity across APKs. |
| DEX | Dalvik Executable format containing Android bytecode. |
| FMOD | Audio engine/middleware integrated into the application. |
| Fusion | Photon multiplayer networking/simulation framework. |
| GUID / UUID | A 128-bit identifier represented in a standard textual form. |
| IL2CPP | Unity scripting backend that converts managed code into native code. |
| Intent | Android message object used to request an action or pass data between components. |
| JNI | Java Native Interface, a bridge between Java and native code. |
| MediaStore | Android media collection API for images, videos, and other media. |
| Metadata | Data describing an artifact or runtime structure rather than the complete application logic. |
| Native library | Compiled machine-code library, commonly packaged as `.so` on Android. |
| OBB | Android expansion-file format historically used for large application assets. |
| OpenXR | Cross-platform API for XR/VR runtimes. |
| Parcel | Android serialization container used by Binder IPC. |
| PlayFab | Backend services and SDK used by games for selected online features. |
| Provider | Android component exposing structured data through a content URI. |
| SHA-256 | Cryptographic hash function used here to identify files and certificates. |
| Static analysis | Review of files/code without executing the target application. |
| Subject | Identity fields embedded in an X.509 certificate. |
| Target SDK | Android API level against which the application declares it is designed. |
| X.509 | Standard format for public-key certificates. |
| XR | Extended reality, including virtual and augmented reality. |

---

## 39. Finding Report Template

Use this template only after a concrete issue has been reproduced within the authorized scope.

```markdown
# [FINDING-ID] Short, specific title

- Status: Draft / Confirmed / Fixed / Retest required
- Severity: Informational / Low / Medium / High / Critical
- Affected version: <exact version and APK hash>
- Affected component: <class, method, endpoint, or Android component>
- Evidence confidence: High / Medium / Low
- Test environment: <authorized device/account/staging environment>

## Summary
<One paragraph describing the behavior and impact.>

## Preconditions
<Required account role, device state, or configuration.>

## Evidence
<Exact file path, code reference, sanitized logs, or test output.>

## Reproduction
<Minimal steps that are safe and authorized.>

## Expected behavior
<What should happen.>

## Observed behavior
<What actually happens.>

## Security impact
<Confidentiality, integrity, availability, and affected users.>

## Limitations
<What was not tested or cannot be concluded.>

## Recommendation
<Defensive mitigation.>

## Retest
<How the owner can verify the fix.>
```

### 39.1 Rules for writing findings

- Use neutral, precise titles.
- Do not use “critical,” “RCE,” “account takeover,” or “bypass” unless the evidence supports that impact.
- Include enough detail for the owner to reproduce the issue safely.
- Redact secrets and user data from screenshots and logs.
- Separate root cause from impact.
- State the tested version and environment.
- Include both positive and negative test results.

---

## Appendix D: Component Review Checklists

### D.1 Android activity checklist

- [ ] Exact manifest declaration captured.
- [ ] Exported status verified in the final manifest.
- [ ] Intent filters documented.
- [ ] Incoming Intent fields inventoried.
- [ ] External URI handling reviewed.
- [ ] Lifecycle callbacks reviewed.
- [ ] State restoration behavior reviewed.
- [ ] Permission checks documented.
- [ ] Error handling reviewed.
- [ ] No sensitive data is written to logs.

### D.2 Android provider checklist

- [ ] Exported status verified.
- [ ] Provider permission requirements reviewed.
- [ ] URI matching rules identified.
- [ ] Query/insert/update/delete behavior documented.
- [ ] File path handling reviewed.
- [ ] URI grants reviewed.
- [ ] Caller identity and ownership checks reviewed.
- [ ] Error handling and resource cleanup reviewed.

### D.3 Native interface checklist

- [ ] Every JNI/native declaration listed.
- [ ] Callers and callees identified.
- [ ] Buffer ownership documented.
- [ ] Buffer length validation checked.
- [ ] Numeric conversions checked.
- [ ] Error return values handled.
- [ ] Threading assumptions documented.
- [ ] Cleanup paths reviewed.
- [ ] No unsupported exploitability claim made from declarations alone.

### D.4 Audio and microphone checklist

- [ ] Permission request path recorded.
- [ ] Microphone activation control identified.
- [ ] Push-to-talk behavior reviewed.
- [ ] Mute behavior reviewed.
- [ ] Capture stop behavior reviewed.
- [ ] Activity pause/resume behavior reviewed.
- [ ] Bluetooth route changes reviewed.
- [ ] Audio callback consumer identified.
- [ ] Network destination identified, if transmission occurs.
- [ ] Retention and reporting behavior documented.

### D.5 Multiplayer and backend checklist

- [ ] Authentication method documented.
- [ ] Session expiration documented.
- [ ] Room authority model documented.
- [ ] Player ownership rules documented.
- [ ] Critical state validated by a trusted service.
- [ ] Purchases and entitlements validated server-side.
- [ ] Report/moderation permissions verified.
- [ ] Message schemas and limits reviewed.
- [ ] Rate limits documented.
- [ ] Error messages do not expose secrets.

---

## Appendix E: Runtime Initialization Register Notes

The shared registry used a JSON structure similar to:

```json
{
  "root": [
    {
      "assemblyName": "Assembly-CSharp",
      "nameSpace": "",
      "className": "GillaIntegrity",
      "methodName": "NoteStart",
      "loadTypes": 4,
      "isUnityClass": false
    }
  ]
}
```

### E.1 Field interpretation

| Field | Meaning supported by the shared file |
|---|---|
| `assemblyName` | Managed assembly associated with the registered type. |
| `nameSpace` | Namespace string; an empty value indicates no namespace in the record. |
| `className` | Type/class name. |
| `methodName` | Method name registered for initialization. |
| `loadTypes` | Numeric registry/lifecycle classification; exact enum mapping not confirmed here. |
| `isUnityClass` | Boolean flag distinguishing Unity-class records from non-Unity-class records in this registry. |

### E.2 Interpretation safeguards

- Do not treat `loadTypes` as a security score.
- Do not infer method behavior from the method name alone.
- Do not assume every listed method runs in every platform build.
- Do not assume an initialization registration proves that a feature is enabled in every session.
- Preserve the original JSON because it is more useful than a manually retyped list.

### E.3 Priority records from the shared JSON

```text
GillaIntegrity.NoteStart
GillaSceneGuard.Install
GillaNetGuard.Forget
GillaMoveCheck.Boot
GillaMoveCheck.Forget
GillaItemCheat.Forget
GillaItemProof.Forget
GillaKeysAtRest.WatchProbes
GillaModeration.Boot
GillaModeration.Forget
GillaBotReport.Boot
GillaBotReport.Forget
GillaVoiceChat.Boot
GillaVoiceChat.Forget
GillaVoiceChecks.Boot
GillaVoiceChecks.Forget
GillaPushToTalk.Boot
GillaPushToTalk.Forget
GillaPlayFabRoute.Forget
GillaPhotonVersion.Apply
NetworkBootstrap.ForgetWhy
NetworkApe.ForgetBudgets
NetworkApe.ForgetProofs
ModMenu.Boot
ModMenuAccess.Forget
ModMenuAccess.Report
```

This list is a navigation aid only. It does not describe the methods' implementation or prove a vulnerability.

---

## Appendix F: Assembly Families and Review Focus

The managed assembly inventory should be maintained as a dependency inventory rather than a vulnerability list.

### F.1 Networking and backend family

| Assembly | Review focus |
|---|---|
| `Assembly-CSharp.dll` | Application-specific business logic and validation |
| `Fusion.Runtime.dll` | Simulation lifecycle and network state |
| `Fusion.Common.dll` | Common networking abstractions |
| `Fusion.Realtime.dll` | Realtime connection/session behavior |
| `Fusion.Sockets.dll` | Transport integration and error handling |
| `Fusion.Log.dll` | Logging and possible sensitive-data exposure |
| `Fusion.Unity.dll` | Unity integration and scene/network lifecycle |
| `Photon.Realtime.dll` | Connection, room, and region management |
| `PhotonClient.dll` | Photon client integration |
| `PhotonVoice.API.dll` | Voice API boundary |
| `PhotonVoice.dll` | Voice implementation and sample flow |
| `PhotonVoice.Fusion.dll` | Fusion/voice integration |
| `PlayFab.dll` | Backend authentication, player data, and service calls |
| `websocket-sharp.dll` | WebSocket message validation and TLS settings |
| `NanoSockets.dll` | Socket transport boundary |
| `Newtonsoft.Json.dll` | Serialization settings and untrusted JSON handling |

### F.2 Audio family

| Component | Review focus |
|---|---|
| FMOD Android integration | Audio lifecycle, buffer safety, native interface |
| Photon AudioInAEC | Capture state, audio effects, callback consumers |
| AppRTC audio manager | Focus, route changes, Bluetooth lifecycle |
| `LIV.NativeAudioBridge.dll` | Audio bridge and capture lifecycle |
| `PhotonVoice.dll` | Voice data handling and transport configuration |

### F.3 XR and capture family

| Assembly | Review focus |
|---|---|
| `Unity.XR.OpenXR.dll` | Runtime initialization and feature configuration |
| `Unity.XR.Management.dll` | XR loader lifecycle |
| `Unity.XR.CoreUtils.dll` | Shared XR utilities |
| `Oculus.Platform.dll` | Platform identity and service calls |
| `LIV.LCK.dll` | LIV core feature integration |
| `LIV.LCK.Streaming.dll` | Streaming lifecycle and destinations |
| `LIV.LCKCore.dll` | LIV core components |
| `LIV.NativeAudioBridge.dll` | Native audio boundary |

### F.4 Media, rendering, and utility family

| Assembly | Review focus |
|---|---|
| `NativeGallery.dll` | Local media export permissions and paths |
| `glTFast.dll` | Parsing of imported 3D model data |
| `Unity.InputSystem.dll` | Input configuration and event lifecycle |
| `Unity.TextMeshPro.dll` | Text rendering and input/display separation |
| `Unity.VisualScripting.*` | Runtime graph execution and exposed entry points |
| `Unity.RenderPipelines.*` | Rendering configuration and resource lifecycle |
| `UnityEngine.UnityWebRequestModule.dll` | Network request configuration and TLS handling |
| `UnityEngine.AssetBundleModule.dll` | Asset bundle origin, integrity, and parsing |
| `UnityEngine.ScreenCaptureModule.dll` | Screenshot capture lifecycle and user expectations |

The above review focus is based on general component responsibilities. The specific features used by GILLA need confirmation from call sites and runtime configuration.

---

## Appendix G: Evidence Handling Checklist

Before publishing a new update to this report, verify:

- [ ] The APK version and SHA-256 are recorded.
- [ ] The source file path inside the APK is recorded.
- [ ] The extracted file hash is recorded where practical.
- [ ] The tool name and version are recorded.
- [ ] The evidence is distinguished from inference.
- [ ] Unrelated player/account data has been removed.
- [ ] Tokens, cookies, passwords, and private keys are absent.
- [ ] Private endpoints and internal-only configuration are reviewed before publication.
- [ ] The claim can be traced to a source excerpt or reproducible result.
- [ ] No severity is assigned without a demonstrated impact.
- [ ] Any correction to earlier statements is described in the changelog.

---

## Extended Final Assessment

The current material provides a useful map of the APK's Android wrapper, Unity/IL2CPP deployment, XR configuration, managed assembly dependencies, audio stack, and a number of GILLA-specific initialization records. It also provides two concrete Java implementations (`GillaObbGuard` and `GillaGallery`) and several audio integration excerpts that can be reviewed at the code level.

The largest remaining evidence gap is the managed game logic. The class names `GillaIntegrity`, `GillaNetGuard`, `GillaModeration`, `GillaMoveCheck`, and `GillaSceneGuard` are strong navigation clues, but the code bodies and their callers are not present in the shared record. The network and backend inventory has the same limitation: dependency names do not expose room authority, account permissions, server-side validation, or data retention rules.

The audio stack clearly contains microphone-capture infrastructure. That is expected for a multiplayer VR application with voice features. No evidence supplied so far establishes covert recording or transmission outside the intended voice feature. The correct next step is to identify the capture callback, trace its consumers, and document the conditions under which voice data is sent.

The unusual `GMW1` metadata header remains unexplained. It should be recorded as an unknown format or container marker until a reliable format identification is available. It is not a vulnerability by itself, and altering its bytes would compromise the integrity of the evidence.

The certificate parameters are conventional for an Android APK signing certificate. The exact signer identity should be established by verifying the certificate from the APK and comparing its fingerprint with a trusted official release. The subject name alone does not authenticate the publisher.

**Overall status remains unchanged: preliminary static review completed; no exploitable vulnerability confirmed.** A deeper assessment requires additional source-level or symbol-level evidence, the complete final manifest, and authorized validation of the network/backend behavior.

---

# Extended Technical Addendum — Serialized Files, Script References, and Evidence Traceability

> **Addendum date:** December 23, 2026  
> **Purpose:** Extend the preliminary review with the later UnityDataTool inspection results. This addendum supplements the earlier chapters; it does not replace or silently revise their conclusions.

## 40. Unity SerializedFile Investigation with UnityDataTool

This chapter records the second-stage inspection of Unity's serialized data files. The work moved from a high-level APK inventory to examining the header, metadata summary, object table, and references contained in `globalgamemanagers.assets`.

The key distinction is that a SerializedFile can expose useful structural information even when its serialized objects cannot be decoded into readable fields. The header, file metadata, object IDs, offsets, sizes, and external references are one layer of evidence. The field names and values inside a `MonoBehaviour` or another serialized object are a different layer and may require TypeTrees.

### 40.1 Tool and command context

The Windows analysis environment used the UnityDataTool executable installed under the current user's local program directory. The exact installed tool version was not recorded in the shared transcript and should be captured before reproducing the investigation.

The executable was invoked from PowerShell using a path under `%LOCALAPPDATA%`. The tool provides a SerializedFile inspection command, abbreviated as `sf`, with subcommands for the header, metadata, object list, and external references. These commands are designed to expose structural information without first decoding every object.

Official documentation:

- [UnityDataTools repository](https://github.com/Unity-Technologies/UnityDataTools)
- [SerializedFile (`sf`) command](https://github.com/Unity-Technologies/UnityDataTools/blob/main/Documentation/command-serialized-file.md)
- [The `dump` command and TypeTree requirement](https://github.com/Unity-Technologies/UnityDataTools/blob/main/Documentation/command-dump.md)
- [Unity content format and TypeTrees](https://github.com/Unity-Technologies/UnityDataTools/blob/main/Documentation/unity-content-format.md)

### 40.2 Reassembled file identity

The original extracted directory contained eight sequential file fragments for `globalgamemanagers.assets`:

```text
assets/bin/Data/globalgamemanagers.assets.split0
assets/bin/Data/globalgamemanagers.assets.split1
assets/bin/Data/globalgamemanagers.assets.split2
assets/bin/Data/globalgamemanagers.assets.split3
assets/bin/Data/globalgamemanagers.assets.split4
assets/bin/Data/globalgamemanagers.assets.split5
assets/bin/Data/globalgamemanagers.assets.split6
assets/bin/Data/globalgamemanagers.assets.split7
```

The fragments were concatenated in numeric order into a local file named `globalgamemanagers.assets`. The reported resulting file size was **8,121,032 bytes**.

The reconstruction command used in the Windows shell was equivalent to:

```powershell
cmd /c "copy /b globalgamemanagers.assets.split0+globalgamemanagers.assets.split1+globalgamemanagers.assets.split2+globalgamemanagers.assets.split3+globalgamemanagers.assets.split4+globalgamemanagers.assets.split5+globalgamemanagers.assets.split6+globalgamemanagers.assets.split7 globalgamemanagers.assets"
```

The operation succeeded according to the shell output shared during the review. The exact hash of the reconstructed file was not supplied. A future evidence package should calculate and record that hash before any additional processing.

**Preservation note:** keep all original `.splitN` fragments unchanged. The reassembled output is a derived artifact. Do not overwrite or delete the source fragments after reconstruction.

### 40.3 SerializedFile header

The following values were returned by the `sf header` inspection:

| Field | Observed value | Interpretation |
|---|---:|---|
| SerializedFile version | `23` | Binary SerializedFile format version; not the Unity Editor version. |
| Format | `Modern (64-bit)` | Tool's description of the serialized-file layout. |
| File size | `8,121,032` bytes | Reported size of the reconstructed file. |
| Metadata size | `92,912` bytes | Header-reported metadata section size. |
| Data offset | `92,960` | Header-reported start offset for the data section. |
| Endianness | `Little Endian` | Byte order reported by the tool. |

The SerializedFile version number must not be confused with the Unity version string. The separate metadata command reported `6000.5.2f1` as the Unity version. These two values describe different things.

### 40.4 SerializedFile metadata summary

The `sf metadata` output reported:

| Field | Observed value |
|---|---|
| Unity version | `6000.5.2f1` |
| Target platform | `13` (Android, as reported/understood in this inspection) |
| TypeTree Definitions | `No` |
| TypeTree Count | `58` |
| RefType Count | `13` |

The most important limitation is `TypeTree Definitions: No`. The count of 58 does not mean that 58 complete readable schemas are available. A count or type-registration record is not equivalent to the embedded property layout required to decode serialized fields. The tool's subsequent `dump` error confirms that the necessary definitions were unavailable to that command for this file.

The metadata JSON also contained 58 type entries. The supplied summary identified six built-in Unity types with persistent type IDs `115`, `150`, `21`, `28`, `48`, and `72`, alongside many entries with persistent type ID `114` (`MonoBehaviour`). The MonoBehaviour-related entries used `scriptTypeIndex` values from `0` through `51` and had corresponding 32-character `scriptID` strings. The type information was not accompanied by populated class, namespace, assembly names, or usable field layouts in the JSON excerpt reviewed.

The metadata JSON included 13 serialized-reference type records. Their `persistentTypeID` values were `-1`, and their field lists were empty in the supplied output. This is an observation about that metadata export; it does not establish that the running game has no managed types or no serialized references.

### 40.5 Object-list inspection

The `sf objectlist` command returned a JSON array of serialized objects. The visible early portion contained these object categories:

| Object ID range / item | Reported type | Notes |
|---|---|---|
| `1` | `PreloadData` | First visible object in the shared excerpt. |
| `2` | `Material` | A Unity material object. |
| `3`–`49` | `Texture2D` | Texture objects in the visible excerpt. |
| `50`–`89` | `Shader` | Shader objects in the visible excerpt. |
| `90`–`91` | `ComputeShader` | Compute shader objects in the visible excerpt. |
| From `92` onward in the supplied range | `MonoScript` | Many MonoScript records were listed. |

The visible object entries contained fields such as `id`, `offset`, `size`, `typeId`, and `typeName`. The object-list output is useful for navigation and cross-referencing, but an object ID is not a C# class name. An offset is not a field name, and an object size does not describe the object's semantics.

The supplied object-list excerpts included a long run of `MonoScript` records. At least the IDs from `92` through `939` were shown as complete records in the shared material, and the next object was partially shown. This is a count of visible object-list records in that excerpt, not a count of GILLA scripts, classes, or active game features.

### 40.6 Why the `dump` command failed

A single-object dump was attempted for object ID `117`:

```powershell
& "$env:LOCALAPPDATA\Programs\UnityDataTool\UnityDataTool.exe" dump .\globalgamemanagers.assets --objectid 117 --stdout
```

The tool returned:

```text
Error: "...globalgamemanagers.assets" has no TypeTrees.
The dump command needs TypeTrees to interpret the serialized object data,
so this file cannot be dumped.
```

This result is expected from the reported metadata state. Unity's TypeTree data describes the serialized structure of an object: field names, types, and the layout needed to interpret bytes. Without an applicable TypeTree, a generic dumper cannot safely infer the meaning and boundaries of the serialized fields.

The failure does **not** mean:

- that object ID `117` is corrupt;
- that every asset in the APK is unreadable;
- that all metadata is encrypted;
- that the game has no C# classes;
- that the object is malicious or vulnerable;
- that changing the object ID or editing bytes would solve the issue.

It means that this `dump` operation did not have the schema information needed to interpret this SerializedFile's object data.

Unity's documentation describes TypeTrees as the schema used to interpret serialized objects and documents that `dump` and `analyze` rely on those definitions. The `sf` metadata and object-list commands can still inspect the SerializedFile structure without dumping the individual object contents.

### 40.7 Unity 6.5+ external TypeTree option

The metadata reported Unity version `6000.5.2f1`. The current UnityDataTools documentation describes an external TypeTree data option (`--typetree-data`, short form `-d`) for supported Unity 6.5+ workflows. This is relevant only if a legitimate, matching external TypeTree data file exists for the build being examined.

The existence of this option does not establish that GILLA shipped such a file, that one can be derived from the available assets, or that an arbitrary TypeTree file would match this build. No external TypeTree file was identified in the material reviewed so far.

Do not invent a schema, substitute one from an unrelated Unity build, or change the source file to make a parser accept it. A mismatched schema can produce misleading output and corrupt the evidentiary record.

### 40.8 The 52 `scriptTypes` references

The metadata JSON contained a `scriptTypes` array with **52 entries**. Each entry included a `fileID` and `pathID`. The entries reviewed used `fileID: 0`, with the `pathID` values pointing to objects in the same SerializedFile.

The PowerShell filter correlated those 52 path IDs with the object-list JSON. The resulting table contained 52 matching objects whose reported `typeName` was `MonoScript`.

This is a meaningful relationship: the metadata's script-type reference list can be mapped to actual object records in the object list. It does **not** reveal the class names or method bodies. The result is a cross-reference index, not decompiled source code.

| `scriptTypes` path ID / object ID | Reported offset | Reported size |
|---:|---:|---:|
| 117 | 95,824 | 116 |
| 163 | 101,616 | 180 |
| 179 | 103,568 | 148 |
| 255 | 112,960 | 124 |
| 313 | 120,192 | 152 |
| 565 | 151,472 | 132 |
| 669 | 164,176 | 132 |
| 672 | 164,560 | 152 |
| 693 | 167,280 | 168 |
| 732 | 172,144 | 188 |
| 878 | 190,160 | 112 |
| 940 | 197,696 | 132 |
| 1061 | 212,512 | 192 |
| 1185 | 227,744 | 144 |
| 1237 | 234,256 | 140 |
| 1253 | 236,320 | 164 |
| 1280 | 239,936 | 140 |
| 1498 | 266,400 | 140 |
| 1561 | 274,048 | 136 |
| 1639 | 284,016 | 132 |
| 1817 | 305,792 | 132 |
| 1856 | 310,720 | 148 |
| 1979 | 326,048 | 124 |
| 2108 | 341,552 | 156 |
| 2171 | 349,216 | 132 |
| 2233 | 356,976 | 128 |
| 2279 | 362,896 | 172 |
| 2280 | 363,072 | 160 |
| 2418 | 380,464 | 124 |
| 2528 | 394,016 | 172 |
| 2558 | 397,856 | 136 |
| 2583 | 400,992 | 108 |
| 2735 | 419,120 | 164 |
| 2748 | 420,720 | 132 |
| 2814 | 428,816 | 168 |
| 2822 | 429,824 | 140 |
| 2926 | 442,832 | 132 |
| 2942 | 444,752 | 132 |
| 3011 | 453,008 | 124 |
| 3027 | 454,928 | 100 |
| 3102 | 464,240 | 128 |
| 3198 | 476,064 | 156 |
| 3224 | 479,376 | 132 |
| 3413 | 502,720 | 116 |
| 3433 | 505,104 | 136 |
| 3490 | 512,128 | 124 |
| 3514 | 514,992 | 164 |
| 3516 | 515,312 | 160 |
| 3523 | 516,272 | 132 |
| 3551 | 519,728 | 144 |
| 3584 | 523,856 | 140 |
| 3643 | 531,056 | 152 |

**Count check:** the table contains 52 rows. The row count matches the `scriptTypes` entry count reported in the metadata JSON.

### 40.9 How to interpret the 52-row result

The result supports the following statements:

1. The metadata contains 52 script-type references.
2. The references use local-file IDs (`fileID: 0`) in the shared JSON.
3. Each listed path ID matched a `MonoScript` object in the object-list JSON used for the filter.
4. The matched object records expose offsets and sizes in the SerializedFile inventory.
5. The class names, namespaces, assembly names, and source code were not recovered by this operation.

The result does **not** support the following statements:

- that GILLA contains only 52 C# scripts;
- that GILLA contains 848 or any other exact total number of C# classes based on the long object-list sequence;
- that every `MonoScript` record is referenced by a scene or active object;
- that each script is loaded during every game session;
- that the 52 records correspond one-to-one with the 52 GILLA classes listed in the initialization registry;
- that object IDs are stable across game versions;
- that object size or offset reveals a method's functionality.

### 40.10 PowerShell reproduction procedure

The following commands reproduce the correlation from the two JSON files already generated during the inspection. Run them from the directory containing `gilla-metadata.json` and `gilla-objects.json`.

```powershell
$metadata = Get-Content .\gilla-metadata.json -Raw | ConvertFrom-Json
$objects  = Get-Content .\gilla-objects.json -Raw | ConvertFrom-Json

$referencedIds = @(
    $metadata.scriptTypes |
        Where-Object { [long]$_.fileID -eq 0 } |
        ForEach-Object { [long]$_.pathID }
)

$matches = @(
    $objects |
        Where-Object {
            $_.typeName -eq 'MonoScript' -and
            $referencedIds -contains [long]$_.id
        } |
        Sort-Object { [long]$_.id }
)

"Metadata scriptTypes entries: $($metadata.scriptTypes.Count)"
"Matched MonoScript objects:  $($matches.Count)"
$matches | Format-Table id, offset, size -AutoSize

$matches |
    Export-Csv .\gilla-script-type-references.csv -NoTypeInformation -Encoding UTF8
```

Expected result for the shared data: **52 metadata entries and 52 matching MonoScript objects**. If a different APK, a different file, or a new UnityDataTool output is used, the counts may change. Do not assume that IDs from a different build refer to the same objects.

### 40.11 Recommended next SerializedFile checks

At the time this section was first drafted, separate TypeTree results for `globalgamemanagers`, `level0`, and `sharedassets0.assets` had not yet been supplied. The later checks recorded in Section 53 supersede that earlier pending status: each of those three files, as well as `globalgamemanagers.assets`, reported `TypeTree Definitions: No`. Each SerializedFile must still be tracked independently because its header, type counts, object list, and external references may differ.

Suggested read-only inspection commands:

```powershell
$tool = "$env:LOCALAPPDATA\Programs\UnityDataTool\UnityDataTool.exe"

& $tool --version
& $tool sf header .\globalgamemanagers
& $tool sf metadata .\globalgamemanagers
& $tool sf objectlist .\globalgamemanagers --format json |
    Out-File -Encoding utf8 .\globalgamemanagers-objects.json

& $tool sf header .\level0
& $tool sf metadata .\level0
& $tool sf objectlist .\level0 --format json |
    Out-File -Encoding utf8 .\level0-objects.json
```

If the command returns a parsing error, preserve the exact error text and record the file hash. Do not rename unrelated files or concatenate fragments unless the file format and fragment order are established.

### 40.12 Structural inspection versus object decoding

For this investigation, commands fall into two different categories:

| Task | Command family | TypeTree dependency |
|---|---|---|
| Read SerializedFile header | `sf header` | No TypeTree needed for the reported header fields. |
| Read version/platform/TypeTree summary | `sf metadata` | Does not require decoding every object. |
| List object IDs, types, offsets, and sizes | `sf objectlist` | The supplied object-list operation succeeded without TypeTrees. |
| List external file references | `sf externalrefs` | Structural metadata operation. |
| Convert serialized objects into named fields | `dump` | Requires matching TypeTrees or supported external TypeTree data. |
| Populate detailed object/property analysis | `analyze` | Requires applicable TypeTree information to interpret serialized object structures. |

This distinction prevents an incorrect conclusion that the entire Unity data directory is unusable merely because a single object dump failed.

---

## 41. `MonoScript`, `MonoBehaviour`, and Script Reference Model

The serialized Unity model contains several related but distinct concepts. These should not be conflated in the report.

### 41.1 `MonoScript`

A `MonoScript` object is Unity's serialized representation of a script asset/type association. In a SerializedFile object list it may appear as a type named `MonoScript`. Its object ID identifies that serialized record within that file.

The object-list record does not, by itself, provide the script's full C# source. Depending on the available schema and serialized fields, an object decoder may be able to expose identifiers such as class name, namespace, and assembly name. In the current `globalgamemanagers.assets` case, the absence of TypeTrees prevented the attempted generic dump.

### 41.2 `MonoBehaviour`

`MonoBehaviour` is a Unity serialized component type. The metadata export included entries with persistent type ID `114`, which is the identifier reported for the MonoBehaviour type in the inspected metadata. These records were associated with script type indices.

A serialized MonoBehaviour instance, a MonoScript reference, and a managed C# type are not interchangeable concepts:

- A MonoBehaviour is a component/object serialized in a scene or asset.
- A MonoScript record describes the script/type association.
- A managed C# type is the definition in the application's managed code assembly.
- A method body is executable implementation code, which is not recovered from an object-list row.

### 41.3 `scriptTypes`

The `scriptTypes` array functions as a table of script-type references. The 52 records in the supplied JSON are metadata relationships. They are not a list of every class declared in `Assembly-CSharp.dll`, and they are not a list of methods called by the game.

### 41.4 `scriptID` values

The metadata JSON contained 32-character script ID strings for the MonoBehaviour-related type entries. The supplied record did not include a verified mapping from each `scriptID` to a class name or a stable source-control identifier.

A script ID should be stored exactly as extracted and associated with its metadata index and `scriptTypeIndex`. Do not infer a class name from a hash-shaped string. Do not assume the ID alone proves which source file produced the type.

### 41.5 Why object count is not class count

A Unity file may contain many objects of the same serialized type, including scripts, textures, materials, shaders, or other data. A list of hundreds of `MonoScript` objects therefore cannot be interpreted as hundreds of distinct GILLA gameplay classes without additional evidence.

Similarly, the 52 `scriptTypes` references describe the entries used by that file's script-type table, not necessarily the entire application. Other SerializedFiles may contain different object records, and compiled C# types may exist without being referenced in this particular file.

### 41.6 Evidence needed for class-name attribution

A class name should be attributed only when a reliable source supplies it, such as:

- a decoded `MonoScript` object with interpretable fields and a matching schema;
- a managed assembly or symbol set from an authorized build;
- a matching script GUID and project metadata supplied by the application owner;
- an authoritative build report that maps serialized script references to managed types.

The current object-list table does not meet that threshold. Its purpose is to make later correlation possible.

---

## 42. Unity Data Directory Inventory and Relationships

The shared extraction revealed multiple Unity data files. They should be recorded as separate artifacts because their purpose and serialization behavior can differ.

### 42.1 Reported paths and selected sizes

| Relative path | Reported size / note | Current review status |
|---|---:|---|
| `assets/bin/Data/Managed/Metadata/global-metadata.dat` | 15,976,196 bytes | Header inspected; standard Il2CppDumper parsing rejected it. |
| `assets/bin/Data/globalgamemanagers` | 283,684 bytes | Metadata inspected: TypeTree Definitions `No`, TypeTree Count `20`, RefType Count `0`. |
| `assets/bin/Data/globalgamemanagers.assets.split0`–`split7` | Eight fragments, each around 1 MB except the final fragment | Reassembled into `globalgamemanagers.assets`. |
| `assets/bin/Data/globalgamemanagers.assets` | 8,121,032 bytes | Header, metadata, and object list inspected; TypeTree Definitions `No`, TypeTree Count `58`, RefType Count `13`. |
| `assets/bin/Data/level0` | 5,124 bytes | Metadata inspected: TypeTree Definitions `No`, TypeTree Count `14`, RefType Count `0`. |
| `assets/bin/Data/RuntimeInitializeOnLoads.json` | 31,376 bytes | Initialization names and methods reviewed, including a focused 20-record security-related subset. |
| `assets/bin/Data/ScriptingAssemblies.json` | 5,624 bytes | Assembly inventory reviewed. |
| `assets/bin/Data/sharedassets0.assets` | Size not recorded in the shared output | Metadata inspected: TypeTree Definitions `No`, TypeTree Count `7`, RefType Count `0`. |
| `assets/bin/Data/sharedassets0.assets.split0` and `.split1` | Two fragments reported | Not reconstructed in the shared record. |
| `assets/bin/Data/sharedassets0.resource` | 353,952 bytes | Present; not decoded in this review. |
| `assets/bin/Data/unity_app_guid` | 36 bytes | Present; content was not attributed in the current evidence. |
| `assets/bin/Data/boot.config` | 710 bytes | Text configuration reviewed. |

Sizes and filenames above are the values reported during the inspection. They have not all been independently re-measured in this addendum. The list is not an exhaustive inventory of the APK's complete asset tree.

### 42.2 `globalgamemanagers` versus `globalgamemanagers.assets`

The file named `globalgamemanagers` and the reconstructed file named `globalgamemanagers.assets` are separate artifacts in the supplied inventory. Similar names do not prove that one is a copy of the other or that they share a serialization layout.

They must be inspected independently. Record each file's hash, header, metadata, and object list separately. Never substitute one file's TypeTree status or object IDs for the other file.

### 42.3 `level0`

The file `level0` was reported as 5,124 bytes. Its small size alone does not identify its contents or importance. It may be a serialized scene/data file, but that classification should be confirmed by its own header and metadata output rather than inferred from its filename alone.

### 42.4 Shared asset fragments

The two shared asset fragments and `sharedassets0.resource` suggest that the data set includes more than one shared asset artifact. The separate file `sharedassets0.assets` was inspected and reported `TypeTree Definitions: No`, `TypeTree Count: 7`, and `RefType Count: 0`. The two numbered fragments were not reconstructed in the shared record, and `sharedassets0.resource` was not decoded. No claim is made about their internal contents.

### 42.5 File manifest recommended for the next pass

Create a local manifest before deeper inspection:

```powershell
Get-ChildItem . -File -Recurse |
    Where-Object { $_.FullName -notmatch '\\(cache|temp)\\' } |
    Get-FileHash -Algorithm SHA256 |
    Select-Object Path, Hash |
    Export-Csv .\gilla-data-file-hashes.csv -NoTypeInformation -Encoding UTF8
```

This command creates a hash inventory for the current folder tree. Review the resulting CSV before sharing it publicly, because local paths may disclose a Windows account name or private directory structure. Replace local paths with APK-relative paths in the public report.

---

## 43. Expanded Correlation of the Runtime Registry and Serialized Data

The investigation now has two kinds of evidence that answer different questions:

1. The Unity initialization registry identifies named classes and registered initialization methods.
2. The SerializedFile metadata/object-list correlation identifies script-type references and their object records in one serialized file.

Both are useful, but the available evidence does not yet establish a direct one-to-one mapping between a specific initialization-registry class name and one of the 52 object IDs.

### 43.1 Runtime registry evidence

The initialization JSON includes names such as:

```text
GillaIntegrity.NoteStart
GillaSceneGuard.Install
GillaNetGuard.Forget
GillaMoveCheck.Boot
GillaMoveCheck.Forget
GillaItemCheat.Forget
GillaItemProof.Forget
GillaKeysAtRest.WatchProbes
GillaModeration.Boot
GillaModeration.Forget
GillaBotReport.Boot
GillaVoiceChat.Boot
GillaVoiceChecks.Boot
GillaVoiceReports.Forget
GillaPushToTalk.Boot
GillaPlayFabRoute.Forget
GillaPhotonVersion.Apply
NetworkBootstrap.ForgetWhy
NetworkApe.ForgetBudgets
NetworkApe.ForgetProofs
ModMenu.Boot
ModMenuAccess.Forget
ModMenuAccess.Report
```

These records reveal method names and class names present in the registry. They do not provide method bodies or prove that the method successfully completed at runtime.

### 43.2 Serialized script references

The 52-row table in Section 40.8 is a set of references associated with the script-type table inside `globalgamemanagers.assets`. It should be treated as an index for future investigation, not as a decoded class catalogue.

### 43.3 Why the two lists cannot yet be merged

The data currently lacks at least one of the following linking elements:

- decoded MonoScript class and namespace fields;
- an authoritative script GUID map from the build project;
- an assembly/type metadata mapping from the exact same build;
- an object-level component reference showing which MonoScript object is attached to which serialized MonoBehaviour instance.

Without such a link, assigning a path ID to `GillaIntegrity`, `GillaNetGuard`, `GillaModeration`, or any other named class would be speculation.

### 43.4 Correlation spreadsheet fields

When new evidence becomes available, maintain a table with the following columns:

| Column | Purpose |
|---|---|
| `build_id` | Identifies the APK/build from which the record came. |
| `serialized_file` | Relative path of the relevant SerializedFile. |
| `object_id` | Object ID/path ID in that file. |
| `object_type` | Reported serialized type such as `MonoScript`. |
| `offset` | Offset as emitted by the inspection tool. |
| `size` | Serialized object size as emitted by the tool. |
| `script_type_index` | Index from the relevant metadata type entry, if available. |
| `script_id` | Exact script ID string from metadata, if available. |
| `class_name` | Only when directly decoded or authoritatively mapped. |
| `namespace` | Only when directly decoded or authoritatively mapped. |
| `assembly_name` | Only when directly decoded or authoritatively mapped. |
| `evidence_source` | File, line, JSON path, or tool output supporting the mapping. |
| `confidence` | High, medium, low, or unknown, with rationale. |

Never fill the name columns based only on a guess or on a similar method name elsewhere in the registry.

---

## 44. More Detailed Review Map for GILLA-Specific Class Families

This section organizes class names already seen in the initialization registry into defensive review groups. The grouping is a prioritization aid only. It does not confirm that the class is active, that it performs the function suggested by its name, or that a security flaw exists.

### 44.1 Integrity and environment-related names

Observed names include:

- `GillaIntegrity`
- `GillaSceneGuard`
- `GillaNetGuard`
- `GillaMoveCheck`
- `GillaItemCheat`
- `GillaItemProof`
- `GillaKeysAtRest`
- `NetworkApe`
- `NetworkBootstrap`

**Defensive questions:**

- Which code paths create the integrity state, and what events update it?
- Is integrity state local to the headset, replicated to other peers, or validated by a trusted service?
- Does a failed check merely log an event, disconnect the client, or affect account privileges?
- Are environment checks documented and proportionate to the behavior being protected?
- Is the server independently validating player movement, item ownership, and inventory changes?
- Do any checks collect device identifiers or unrelated personal data?
- Are false positives handled safely, with a clear recovery or appeal path?

The class names alone do not justify trying to disable or circumvent checks. The correct audit objective is to determine what each check protects and whether security-relevant decisions are enforced by a trusted authority.

### 44.2 Moderation and abuse-reporting names

Observed names include:

- `GillaModeration`
- `GillaBotReport`
- `GillaOfflineReport`
- `GillaMutes`
- `GillaBanHammer`
- `GillaVoiceReports`
- `ModMenuAccess`

**Defensive questions:**

- Which authenticated roles can submit, view, or act on a report?
- Are moderator-only actions checked by a backend rather than only hidden in the client UI?
- Is a report associated with a server-generated event/session identifier?
- Are report payloads size-limited and validated?
- Can a player submit duplicate or automated reports at an abusive rate?
- Are moderation decisions auditable and reversible when necessary?
- Are voice report and mute states consistent across devices and sessions?
- Are sensitive reporter details restricted to authorized staff?

A name such as `GillaBanHammer` or `ModMenuAccess` is not proof that an unrestricted menu exists or that a ban can be applied by an ordinary player. The actual permissions and server enforcement remain unknown.

### 44.3 Voice and microphone names

Observed names include:

- `GillaVoiceChat`
- `GillaVoiceChecks`
- `GillaVoiceReports`
- `GillaVoiceRecall`
- `GillaPushToTalk`
- `GillaMic`
- `GillaMicIcon`
- `GillaVoiceVolume`
- `MicLevel`

**Defensive questions:**

- Does the microphone activate only after the user grants permission and enables the feature?
- Is the microphone-active state represented accurately in the UI?
- Is push-to-talk state enforced by the capture pipeline or only by the interface?
- Are voice buffers discarded when the user mutes, leaves a room, or exits the app?
- Does the system store voice recordings, or does it only transmit live voice?
- Are voice reports explicitly user-initiated and subject to clear disclosure?
- Are audio permissions and destinations documented in the privacy policy?

These questions are not evidence of covert recording. The reviewed code establishes the existence of microphone-capture infrastructure but not the complete data destination or retention behavior.

### 44.4 Network and session names

Observed names include:

- `GillaPlayFabRoute`
- `GillaPhotonVersion`
- `GillaNetworkScenes`
- `GillaOnline`
- `GillaFriends`
- `GillaGroupJoin`
- `GillaParty`
- `NetworkBootstrap`
- `NetworkApe`

**Defensive questions:**

- Which service issues or validates the user identity?
- Which component creates and joins rooms?
- Which peer is authoritative for movement, inventory, and game progression?
- Does the client send proposed actions or authoritative final state?
- Are room properties and player properties constrained by a schema?
- Are join codes or session identifiers sufficiently random and access-controlled?
- Are sensitive service credentials limited to short-lived, least-privilege client tokens?
- Are server-to-server secrets absent from the APK?

The dependency inventory indicates that Photon and PlayFab libraries are present. It does not reveal the production topology or prove that all of these services are used for every feature.

### 44.5 Purchases, ownership, and inventory names

Observed names include:

- `GillaPurchases`
- `GillaOwned`
- `GillaOutfits`
- `CosmeticCatalog`
- `GillaBackpack`
- `GillaStash`
- `GillaStashSave`
- `GillaItemProof`

**Defensive questions:**

- Does the backend validate receipts and entitlement ownership?
- Can the client request an item, or can it directly dictate ownership state?
- Are inventory operations idempotent and protected against duplicate submission?
- Are item IDs validated against a server-side catalogue?
- Are save/load operations versioned and checked for consistency?
- Are restricted items or moderator-issued grants audited?

Do not infer that an item can be created or acquired by manipulating a local field. Such a conclusion requires an authorized test build and verification of backend state.

---

## 45. Defensive Threat Model and Trust Boundaries

A multiplayer VR title contains multiple trust boundaries. A useful audit asks which component makes each security decision, rather than simply searching for suspicious class names.

### 45.1 Assets and device boundary

The APK and extracted files are under the control of the device owner once installed. A client-side application should therefore treat local state as potentially observable or modifiable by a sufficiently privileged device owner.

This does not imply that an attacker can automatically affect other players or backend records. The impact depends on which actions the server accepts and validates.

### 45.2 Application process boundary

The Unity process handles game logic, user interaction, XR input, rendering, audio, and network client behavior. It may hold short-lived tokens and player state. Sensitive values should be minimized, scoped, and removed when no longer required.

### 45.3 Network transport boundary

Photon, WebSocket, and other network components transport messages. Encryption in transit protects data against some network-level threats, but does not itself prove that message contents are valid or that the sender is authorized to perform the requested action.

The review should establish:

- endpoint identity and TLS configuration where applicable;
- session authentication and expiry;
- message schema validation;
- message size and rate limits;
- replay and duplicate handling;
- authorization for room and player operations;
- safe handling of disconnections and reconnects.

### 45.4 Backend authority boundary

A trusted backend should make or validate important decisions such as account entitlements, purchases, moderation privileges, progression, and other persistent state. A client can request an action; the service should decide whether the authenticated principal is allowed to complete it.

The current evidence does not identify the exact GILLA server authority model. Photon and PlayFab assembly presence is not a substitute for backend configuration or server-side code.

### 45.5 Other players and peer trust

In peer-hosted or shared-session games, one participant may have a different network role from another. The role may be called host, master client, state authority, input authority, or another product-specific term.

A host role is not automatically equivalent to a trusted server. Critical actions should be constrained by the platform's authority model and validated where possible by a backend or authoritative simulation.

### 45.6 Moderation and staff boundary

Moderation controls should have explicit role checks, server-side authorization, immutable event logs for sensitive actions, and a process for false-positive correction. Merely hiding a control in the Unity interface is not an access-control boundary.

### 45.7 Privacy boundary

Voice, device diagnostics, display names, and gameplay reports can contain personal or identifying information. Their collection, storage, access, and retention should be clearly defined. The presence of a microphone API or device-info logger does not prove that data is uploaded; the data-flow path must be traced end to end.

---

## 46. Expanded Evidence Standards for Security Claims

The report should distinguish an inventory observation from a security finding. A defensible vulnerability report must establish more than the existence of a class or an unusual configuration value.

### 46.1 Minimum evidence chain

For each proposed issue, record:

1. **Artifact identity:** exact APK/build version and SHA-256.
2. **Location:** file path, class, method, object ID, or service endpoint.
3. **Reachability:** how an ordinary or unauthorized actor can reach the behavior.
4. **Preconditions:** required account, role, device state, room membership, or user action.
5. **Observed result:** reproducible behavior with timestamps and sanitized logs.
6. **Expected result:** the documented or logically required secure behavior.
7. **Impact:** what data, account, session, service, or user could be affected.
8. **Authority:** which party was allowed to run the test and which environment was used.
9. **Limitations:** what the test did not establish.
10. **Remediation and retest:** corrective control and evidence that it works.

### 46.2 What is not sufficient evidence

The following, standing alone, is not enough to report a vulnerability:

- a class whose name contains `Guard`, `Integrity`, `Proof`, `Cheat`, or `ModMenu`;
- a dependency that supports networking, audio, or authentication;
- the presence of a microphone API;
- a manifest permission without analysis of its usage and scope;
- an object offset or serialized object size;
- a non-standard metadata header;
- a tool failing to parse a file;
- an unusual but undocumented configuration flag;
- a certificate whose subject contains the developer name;
- a local-only test that does not demonstrate an effect on protected state.

### 46.3 Reproducibility record

A good reproduction record includes the environment, the exact build, the exact test account role, sanitized command output, expected and actual results, and a clear stop condition. Avoid including other users' account identifiers, chat logs, session tokens, or personal information.

### 46.4 Confidence is separate from severity

A high-impact scenario may still have low confidence if it is only hypothetical. A low-severity issue can have high confidence if it is directly reproduced. Keep confidence and severity as separate fields in the tracking system.

---

## 47. Additional Prioritized Review Matrix

The following matrix ranks the next review targets by the value of the missing evidence. It does not assign a vulnerability severity to any existing class or dependency.

| Priority | Area | Missing evidence | Why it matters | Current status |
|---|---|---|---|---|
| P1 | Backend authority | Service-side validation of player actions and persistent state | Determines whether client-side manipulation can affect other players or durable data | Not reviewed |
| P1 | Authentication / PlayFab | Token issuance, scopes, expiry, and server-only secrets | Establishes account and service trust boundaries | Assembly presence only |
| P1 | Photon session model | Room roles, authority, ownership, and state replication rules | Determines which peer can influence shared state | Assembly presence only |
| P1 | `Assembly-CSharp` | Authorized managed symbols, debug build, or source mapping | Needed to understand GILLA-specific code behavior | Method names only |
| P2 | Voice pipeline | Capture callback consumers, transport, retention, and user controls | Resolves voice privacy and consent questions | Partial Android capture code |
| P2 | Moderation | Backend role enforcement and report audit trail | Protects players from unauthorized moderation actions | Class names only |
| P2 | Purchases and entitlements | Receipt validation and server-side item ownership | Protects account value and persistent inventory | Class names only |
| P2 | Android exported components | Complete merged manifest and runtime reachability | Identifies externally reachable Android entry points | Partial manifest review |
| P2 | Unity serialized files | TypeTree availability for each distinct file | May allow legitimate object property inspection | One file has no embedded TypeTrees |
| P3 | Signing provenance | Official reference fingerprint and release comparison | Establishes whether this APK matches a trusted publisher build | Viewer data shared; comparison pending |
| P3 | Privacy disclosures | Current privacy policy and data-retention details | Helps verify that data collection is transparent | Not supplied |
| P3 | Third-party components | Exact library versions and known security advisories | Supports dependency risk assessment | Names/inventory only |

### 47.1 Evidence required to move a row forward

A row should move from `Not reviewed` to `Reviewed` only when the missing artifact or behavior has been examined and the result documented. Do not mark a control as secure merely because no issue was found in a source excerpt that did not include the relevant code.

### 47.2 Suggested work order

A practical sequence is:

1. Preserve the exact APK and calculate all file hashes.
2. Complete the Android manifest and component inventory.
3. Obtain an authorized debug/symbol build or source-level mapping for `Assembly-CSharp`.
4. Document the identity, room-authority, and backend state model.
5. Trace the voice capture path and permissions through to its destination.
6. Review the remaining SerializedFiles one at a time for their own TypeTree status.
7. Validate any concrete concern in a dedicated test environment.

---

## 48. PowerShell Evidence Collection Cookbook

The commands in this chapter are intended for read-only collection and local organization. They do not modify the APK, patch the application, or alter runtime protections.

### 48.1 Record the tool version

```powershell
$tool = "$env:LOCALAPPDATA\Programs\UnityDataTool\UnityDataTool.exe"
& $tool --version
```

Save the exact output in the evidence notes. Tool versions matter because parsers, supported formats, and command-line options evolve.

### 48.2 Calculate the reconstructed SerializedFile hash

```powershell
Get-FileHash .\globalgamemanagers.assets -Algorithm SHA256
```

Store the hash together with the file size and the names/order of the fragments used to create it.

### 48.3 Export the metadata and object list

```powershell
& $tool sf metadata .\globalgamemanagers.assets --format json |
    Out-File -Encoding utf8 .\gilla-metadata.json

& $tool sf objectlist .\globalgamemanagers.assets --format json |
    Out-File -Encoding utf8 .\gilla-objects.json
```

Do not regenerate these files from a different APK and overwrite the originals without changing the evidence-set identifier. Keep separate files for each build.

### 48.4 Check the number of script references

```powershell
$metadata = Get-Content .\gilla-metadata.json -Raw | ConvertFrom-Json
$metadata.scriptTypes.Count
```

For the supplied file this returned 52 entries.

### 48.5 Export the correlated table

Use the full script in Section 40.10. It filters the object list using the local `fileID: 0` path IDs and creates `gilla-script-type-references.csv`.

### 48.6 Record a command transcript

PowerShell can record commands and output in a transcript file:

```powershell
Start-Transcript -Path .\gilla-analysis-transcript.txt

# Run read-only inspection commands here.

Stop-Transcript
```

The transcript may contain local paths or account names. Review and sanitize it before sharing.

### 48.7 Preserve original and derived files separately

A simple local structure is:

```text
GILLA-Audit/
├── originals/
│   ├── GILLA.apk
│   ├── globalgamemanagers.assets.split0
│   ├── globalgamemanagers.assets.split1
│   └── ...
├── derived/
│   ├── globalgamemanagers.assets
│   ├── gilla-metadata.json
│   ├── gilla-objects.json
│   └── gilla-script-type-references.csv
├── logs/
│   └── gilla-analysis-transcript.txt
└── reports/
    └── README.md
```

The folder names are examples. Avoid committing the APK or the full extracted data directory to a public repository unless you have the distribution rights and have checked for private or copyrighted material.

---

## 49. Corrections and Clarifications to Preserve in Future Updates

This section records important distinctions that should remain explicit in any future revision.

### 49.1 SerializedFile version versus Unity version

`23` is the SerializedFile format version reported by the header. `6000.5.2f1` is the Unity version reported by the metadata. They are not interchangeable.

### 49.2 `TypeTree Count` versus TypeTree Definitions

A reported type count does not prove that the complete property schemas are embedded. The relevant output for the dump limitation was `TypeTree Definitions: No`, followed by the explicit `dump` error stating that the file has no TypeTrees.

### 49.3 Object-list records versus script-type references

The visible object list contained many `MonoScript` records. The `scriptTypes` array contained 52 references, and the filter matched those 52 IDs to object-list rows. The long visible list of MonoScript objects is not the number of game classes.

### 49.4 Script type references versus source code

The 52 path IDs are references to serialized objects. They do not reveal the C# names, namespaces, source files, method bodies, or runtime behavior.

### 49.5 Metadata header versus encryption conclusion

The `GMW1` byte sequence is an observed header. The exact format remains unknown. The current evidence does not distinguish a container, compression, encryption, custom format, or unsupported variant. It is inaccurate to label the file encrypted as a confirmed fact.

### 49.6 Component names versus security guarantees

A class called `GillaIntegrity` is not proof that integrity checks work correctly. A class called `GillaNetGuard` is not proof that network validation is server-side. A class called `ModMenuAccess` is not proof that an ordinary user can access a privileged menu. Names are discovery clues only.

### 49.7 Capture APIs versus covert recording

The audio classes show microphone capture infrastructure and audio-processing callbacks. The destination, retention, and complete transmission path remain unresolved. The current evidence does not prove covert recording or unauthorized audio upload.

### 49.8 Dependency inventory versus deployed configuration

A library appearing in `ScriptingAssemblies.json` shows that it is part of the reported assembly inventory. It does not reveal every active feature, backend endpoint, runtime code path, or configured permission.

---

## 50. Change Log and Current State

### December 23, 2026 — SerializedFile addendum

Added the following evidence and explanations:

- Reassembled `globalgamemanagers.assets` from eight numbered fragments.
- Recorded the SerializedFile header: format version 23, Modern 64-bit, 8,121,032-byte file, 92,912-byte metadata, data offset 92,960, little-endian.
- Recorded the metadata summary: Unity `6000.5.2f1`, Android target platform value `13`, no embedded TypeTree definitions, TypeTree count 58, and RefType count 13.
- Documented the `dump` failure for object ID `117` caused by missing TypeTrees.
- Correlated the 52 `scriptTypes` references to 52 `MonoScript` object-list rows.
- Added the full ID/offset/size table for those 52 references.
- Added a reproducible PowerShell filter and CSV export procedure.
- Expanded the distinction between `MonoScript`, `MonoBehaviour`, metadata references, and managed source code.
- Added review questions for integrity, moderation, voice, networking, purchases, and backend trust boundaries.
- Added evidence quality standards, a prioritized review matrix, and safe collection commands.

### Current status after this addendum

| Area | Status |
|---|---|
| APK identity and package metadata | Observed in shared manifest/output |
| Android wrapper and selected Java classes | Partially reviewed |
| Unity/IL2CPP architecture | Identified |
| `global-metadata.dat` format | Unresolved; `GMW1` header observed |
| `globalgamemanagers.assets` header and metadata | Inspected |
| `globalgamemanagers.assets` object list | Inspected at structural level |
| `scriptTypes` references | 52 entries correlated to MonoScript object rows |
| Human-readable `dump` of object 117 | Blocked by missing TypeTrees |
| `globalgamemanagers`, `level0`, and `sharedassets0.assets` TypeTree status | Individually inspected; all reported `TypeTree Definitions: No` |
| GILLA C# method bodies | Not recovered in the shared evidence; initialization method names and phases are now better catalogued |
| Backend authorization and server validation | Not tested |
| Confirmed exploitable vulnerabilities | None |

**The conclusion remains unchanged:** this is a preliminary static technical review. The new SerializedFile correlation improves traceability and navigation, but it does not reveal the missing C# method bodies and does not demonstrate an exploitable vulnerability.

# Native Binary and Metadata-Handling Addendum — December 23, 2026

## 51. Latest Evidence Snapshot and Confidence Model

This addendum records the next stage of the review: examination of the ARM64 native libraries `libil2cpp.so` and `libgmw.so`, their ELF metadata, selected dynamic symbols, dependencies, compiler notes, memory-segment declarations, and printable strings. It also incorporates the latest per-file TypeTree checks and the focused runtime-initialization listing.

The central new observation is that `libil2cpp.so` declares a dependency on `libgmw.so`, while `libgmw.so` contains multiple strings explicitly referring to the path `assets/bin/Data/Managed/Metadata/global-metadata.dat`, wrapped metadata, metadata-header validation, and the serving of decrypted metadata. This is strong evidence that `libgmw.so` participates in a custom metadata-loading or metadata-delivery path associated with IL2CPP. It is not a recovered implementation, cryptographic specification, or proof that every logged path executes in the examined app session.

### 51.1 Evidence labels used in this addendum

| Label | Meaning | Example from this review |
|---|---|---|
| Direct observation | A value appears in command output or in bytes/strings extracted from the supplied artifact. | `libil2cpp.so` lists `libgmw.so` in `DT_NEEDED`. |
| Strong interpretation | Multiple observations support a likely role, but implementation-level confirmation is absent. | `libgmw.so` appears to participate in metadata loading/validation. |
| Hypothesis | A plausible explanation that still requires testing or code-level confirmation. | `GMW1` may identify a custom wrapper/container format. |
| Unknown | The supplied evidence does not answer the question. | The metadata transformation or cryptographic algorithm. |
| Confirmed vulnerability | A reproducible security failure with a demonstrated impact and evidence chain. | None established in this review. |

The terms **wrapped**, **served**, and **decrypted** are quoted from strings embedded in the native binary. They are not assertions about the successful runtime behavior of a particular launch. The appropriate conclusion is that the library contains code paths or diagnostics designed around those concepts.

### 51.2 Current high-level findings

1. `libil2cpp.so` is an ELF64 AArch64 shared object and declares `libgmw.so` as a needed dynamic library.
2. `libgmw.so` is also an ELF64 AArch64 shared object. Its dynamic dependencies include `liblog.so`, `libdl.so`, and `libc.so`.
3. `libgmw.so` contains diagnostic strings about locating `base.apk`, reading the APK metadata entry, validating a metadata header/wrapper, comparing a storage copy with the APK copy, and serving decrypted metadata.
4. `libgmw.so` contains the literal diagnostic string `libil2cpp GOT hook: %d slot(s) patched` and imports `mprotect`. This indicates that the binary includes a code path or diagnostic associated with GOT-slot patching and memory-permission changes; the string alone does not show which slots are patched or when.
5. Both libraries report NDK r27c / build number `12479018`, Clang 18.0.3, and LLD 18.0.3 in their available build metadata. Their Android API values in `.note.android.ident` differ: 29 for GMW and 25 for IL2CPP.
6. No exploitable vulnerability has been demonstrated. The findings are architectural and defensive-review observations.

## 52. Updated Runtime Initialization Register: Security-Relevant Components

The user supplied a focused filter of `RuntimeInitializeOnLoads.json` for selected GILLA security-, moderation-, voice-, and menu-related classes. The resulting subset contains **20 records**. Each row below is a registration entry, not proof that the method body is present in the JSON or that the component works as its name suggests.

### 52.1 Focused register

| Class | Method | `loadTypes` | Unity phase |
|---|---|---:|---|
| `GillaBanHammer` | `Boot` | `0` | `AfterSceneLoad` |
| `GillaBanHammer` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaBotReport` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaBotReport` | `Boot` | `0` | `AfterSceneLoad` |
| `GillaIntegrity` | `NoteStart` | `4` | `SubsystemRegistration` |
| `GillaItemCheat` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaItemProof` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaModeration` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaModeration` | `Boot` | `1` | `BeforeSceneLoad` |
| `GillaMoveCheck` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaMoveCheck` | `Boot` | `0` | `AfterSceneLoad` |
| `GillaNetGuard` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaSceneGuard` | `Install` | `4` | `SubsystemRegistration` |
| `GillaVoiceChecks` | `Forget` | `4` | `SubsystemRegistration` |
| `GillaVoiceChecks` | `Boot` | `1` | `BeforeSceneLoad` |
| `GillaVoiceReports` | `Forget` | `4` | `SubsystemRegistration` |
| `ModMenu` | `Boot` | `0` | `AfterSceneLoad` |
| `ModMenuAccess` | `Forget` | `4` | `SubsystemRegistration` |
| `ModMenuAccess` | `Report` | `0` | `AfterSceneLoad` |
| `GillaMenuStand` | `HookModerators` | `0` | `AfterSceneLoad` |

All entries in this focused subset were reported under `Assembly-CSharp`, with an empty namespace and `isUnityClass: false` in the source JSON excerpt.

### 52.2 Phase totals for the focused subset

| Unity phase | Number of records | Interpretation |
|---|---:|---|
| `SubsystemRegistration` (`4`) | 12 | Runtime-level initialization callbacks registered before the first scene is loaded. |
| `BeforeSceneLoad` (`1`) | 2 | Callbacks registered before `Awake` is called for objects in the first scene. |
| `AfterSceneLoad` (`0`) | 6 | Callbacks registered after first-scene objects are loaded and after `Awake` has run. |
| **Total** | **20** | Focused subset only, not the full runtime registry. |

Unity documents `SubsystemRegistration` as a callback during runtime startup before the first scene, `BeforeSceneLoad` as occurring before the first-scene `Awake` calls, and `AfterSceneLoad` as occurring after the first scene's objects are loaded and after `Awake`. See the [Unity `6000.5` `RuntimeInitializeLoadType` reference](https://docs.unity.com/en-us/engine/6000.5/script-reference/unityengine/runtimeinitializeloadtype).

### 52.3 What the names and phases do—and do not—show

The register is useful for prioritizing code review:

- `GillaIntegrity.NoteStart` is an integrity-related name registered during `SubsystemRegistration`.
- `GillaSceneGuard.Install` is a scene-guard-related name registered during `SubsystemRegistration`.
- `GillaMoveCheck.Boot` is registered after the first scene load; its matching `Forget` callback is registered during `SubsystemRegistration`.
- `GillaModeration.Boot` and `GillaVoiceChecks.Boot` are registered before first-scene `Awake`.
- `GillaNetGuard`, `GillaItemCheat`, and `GillaItemProof` have `Forget` callbacks in the supplied subset, but no corresponding `Boot` row was present in this focused filter.
- `ModMenu.Boot`, `ModMenuAccess.Report`, and `GillaMenuStand.HookModerators` are registered after first-scene load.

The method names `Boot`, `Forget`, `Install`, `Report`, and `HookModerators` are names only. Their exact effects, call graph, privilege checks, and failure handling remain unknown without method bodies or runtime traces. A `Forget` name may suggest resetting or clearing state, but this behavior must not be stated as fact without implementation evidence.

Unity documents the phase of each callback but does not provide a general guarantee that callbacks sharing the same phase will execute in the row order shown in a JSON export. The table is an inventory, not a total execution trace.

### 52.4 Suggested code-review questions

| Component family | Questions to answer from implementation evidence |
|---|---|
| Integrity (`GillaIntegrity`) | What state is recorded? Is it local-only, reported to a backend, or used to gate actions? What happens when the check fails? |
| Scene guard (`GillaSceneGuard`) | Which scene transitions or scene identifiers are checked? Is the check merely diagnostic or security-enforcing? |
| Movement (`GillaMoveCheck`) | Which movement variables are measured? Are thresholds adaptive? Is the server authoritative for positions and actions? |
| Network (`GillaNetGuard`) | Does it validate message shape, peer identity, rate, or sequence? Are authoritative decisions made server-side? |
| Moderation (`GillaModeration`, `GillaBanHammer`, `GillaBotReport`) | Which users can issue reports or sanctions? Are actions authenticated, auditable, and rate-limited? |
| Voice (`GillaVoiceChecks`, `GillaVoiceReports`) | What is checked, retained, transmitted, and visible to users? Are microphone permissions and report flows documented? |
| Item state (`GillaItemCheat`, `GillaItemProof`) | Are inventory and ownership decisions validated by a trusted backend rather than accepted from a client? |
| Menu authorization (`ModMenu`, `ModMenuAccess`, `GillaMenuStand`) | Which roles can use moderator functions? Is authorization enforced in the backend as well as the client UI? |

## 53. Consolidated SerializedFile and TypeTree Results

The user inspected four Unity SerializedFiles separately with `UnityDataTool sf metadata`. All four reported `TypeTree Definitions: No`.

### 53.1 Results across the inspected files

| File | Unity version | Target platform | TypeTree Definitions | TypeTree Count | RefType Count |
|---|---|---:|---|---:|---:|
| `globalgamemanagers` | `6000.5.2f1` | `13` | `No` | `20` | `0` |
| `globalgamemanagers.assets` | `6000.5.2f1` | `13` | `No` | `58` | `13` |
| `level0` | `6000.5.2f1` | `13` | `No` | `14` | `0` |
| `sharedassets0.assets` | `6000.5.2f1` | `13` | `No` | `7` | `0` |

A recursive search under the extracted `C:\Users\Admin\Desktop\gilla` directory for files named `*.typetreedata` returned no results. This means no matching external TypeTree file was found in that extracted directory. It does not prove that no such data exists elsewhere, in a separate tool cache, or in a distribution not included in the supplied extraction.

### 53.2 Interpretation of `TypeTree Count`

`TypeTree Count` must not be read as the number of complete embedded schemas available to the object dumper. The decisive field in each reported output is `TypeTree Definitions: No`. For `globalgamemanagers.assets`, `UnityDataTool dump` was attempted on object ID `117` and returned an explicit error that the file has no TypeTrees and that `dump` needs TypeTrees to interpret serialized object data.

The correct conclusion is therefore:

- Structural commands such as header, metadata, and object-list inspection can still provide useful information.
- The reported `dump` operation cannot interpret the serialized object fields for these files with the currently available TypeTree data.
- The external TypeTree file search did not identify a matching `*.typetreedata` file in the extracted folder.
- No class names or field values should be inferred from object IDs, offsets, or sizes alone.

### 53.3 The 52 `scriptTypes` references remain a separate concept

For `globalgamemanagers.assets`, the metadata JSON exposed 52 `scriptTypes` references. A PowerShell filter matched those 52 path IDs to 52 rows in the object-list JSON where `typeName` was `MonoScript`. These 52 references are not the total number of MonoScript objects in the file and are not a count of all C# types in the game.

The object list also contained many other `MonoScript` rows. A separate row whose ID happens to be in the object list is not automatically a reference in `scriptTypes`. Do not equate the large MonoScript object inventory with the 52 metadata references, or with the total number of game classes.

### 53.4 Limitations and next evidence needed

To interpret serialized fields, a matching TypeTree definition or an officially supported schema for the exact Unity build would be required. A similarly named file from another Unity build should not be substituted. The investigation should preserve the original SerializedFile and record hashes before any additional processing.

The absence of TypeTrees is a tooling/schema limitation in this review, not itself a security vulnerability and not proof that the application is intentionally hiding a particular gameplay feature.

## 54. Native ARM64 ELF Investigation: Scope and Artifact Identity

The review located the following native files in the extracted APK:

```text
lib/arm64-v8a/libil2cpp.so
lib/arm64-v8a/libgmw.so
```

The first is the Unity IL2CPP native runtime/game-code library identified in the earlier architecture review. The second was discovered because it appears in the dynamic dependency list of `libil2cpp.so`.

### 54.1 `libil2cpp.so` artifact identity

| Property | Observed value |
|---|---|
| Relative path | `lib/arm64-v8a/libil2cpp.so` |
| Reported size | `119,567,880` bytes |
| ELF class | ELF64 |
| Endianness | Little endian |
| ELF type | `DYN` (shared object) |
| Machine | AArch64 |
| Program header count | `10` |
| Section header count | `29` |
| Section-header offset | `119,566,024` |
| Entry point | `0x0` |
| GNU Build ID | `436ead01917239f863cea6462786c43ff4d92dce` |

The ELF header identifies a 64-bit AArch64 shared object. This is consistent with the APK's `arm64-v8a` native-library directory. The header does not identify the authors, source repository, or security quality of the code.

### 54.2 `libgmw.so` artifact identity

| Property | Observed value |
|---|---|
| Relative path | `lib/arm64-v8a/libgmw.so` |
| ELF class | ELF64 |
| Endianness | Little endian |
| ELF type | `DYN` (shared object) |
| Machine | AArch64 |
| Program header count | `10` |
| Section header count | `23` |
| Section-header offset | `23,528` |
| Entry point | `0x0` |
| GNU Build ID | No GNU Build ID was shown by the supplied `readelf -n` output |

The library's exact file size was not included in the shared terminal output and is intentionally not guessed here. The SHA-256 recorded in Section 60 identifies the reviewed copy.

### 54.3 Why both libraries matter

The dynamic section of `libil2cpp.so` contains:

```text
NEEDED Shared library: [libgmw.so]
```

This is direct evidence that the dynamic linker is expected to resolve `libgmw.so` as a dependency of `libil2cpp.so` in the observed build configuration. It does not, by itself, disclose the call graph between the two libraries or prove which GMW functions are reached during a particular launch.

## 55. `libil2cpp.so`: ELF Header, Imports, and Dynamic Symbols

### 55.1 ELF header summary

The supplied `readelf -h` output reported:

| Field | Value |
|---|---|
| Magic | `7f 45 4c 46` |
| Class | ELF64 |
| Data | 2's-complement, little endian |
| OS/ABI | UNIX - System V |
| Type | `DYN` |
| Machine | AArch64 |
| Program headers | 10 |
| Section headers | 29 |
| Section-header string table index | 27 |

The `DYN` type is expected for a shared library. The entry-point address of zero is not an error for this kind of artifact.

### 55.2 Dynamic dependencies

The supplied `readelf -d` output included:

| Dynamic tag | Library/value |
|---|---|
| `NEEDED` | `libgmw.so` |
| `NEEDED` | `libm.so` |
| `NEEDED` | `libdl.so` |
| `NEEDED` | `libc.so` |
| `SONAME` | `libil2cpp.so` |
| `FLAGS` | `BIND_NOW` |
| `FLAGS_1` | `NOW` |

`libm.so`, `libdl.so`, and `libc.so` are Android system-library dependencies. `libgmw.so` is the application-specific dependency that requires more investigation. The presence of a network-related import in a library does not identify a server, protocol, destination, or security property.

### 55.3 Selected dynamic symbols and imports

The `readelf --dyn-syms --wide --demangle` filter showed the following imported functions and defined symbols:

| Symbol | Table status in the output | Safe interpretation |
|---|---|---|
| `pthread_create` | Undefined/imported from `LIBC` | The library can use native thread creation through libc. |
| `pthread_mutex_lock` / `pthread_mutex_unlock` | Undefined/imported from `LIBC` | The library can use mutex synchronization. |
| `pthread_key_create` / `pthread_getspecific` / `pthread_setspecific` | Undefined/imported from `LIBC` | The library can use thread-local storage APIs. |
| `pthread_cond_wait` / `pthread_cond_signal` | Undefined/imported from `LIBC` | The library can use condition variables. |
| `socket` | Undefined/imported from `LIBC` | A socket API dependency is present. |
| `connect` | Undefined/imported from `LIBC` | A connection API dependency is present. |
| `dlopen` | Undefined/imported from `LIBC` | The library can request dynamic library loading. |
| `JNI_OnLoad` | Defined, global function | A JNI load entry point is exported. |
| `__start_il2cpp` | Defined, protected symbol | A boundary marker for an IL2CPP region is present. |
| `__stop_il2cpp` | Defined, protected symbol | A boundary marker for an IL2CPP region is present. |
| `SystemNative_GetNonCryptographicallySecureRandomBytes` | Defined, global function | A runtime helper with this name is present. |
| `CreateNLSocket` / `CloseNLSocket` | Defined, global functions | Native socket-related helper names are present. |

`socket` and `connect` imports are not proof that the game sends unencrypted traffic or that a remote service is exposed. They only establish a native dependency on those APIs. The `SystemNative_GetNonCryptographicallySecureRandomBytes` name explicitly describes a non-cryptographic random-byte helper; the supplied output does not show what data it is used for. Its presence is not by itself a weakness unless it is used for a security-sensitive purpose such as token generation, authentication secrets, or cryptographic keys. No such use was established.

### 55.4 ASCII and UTF-16 string searches

Two focused searches were performed against `libil2cpp.so`:

- An ASCII printable-string search found library and API names including `Fusion.Common.dll`, `Fusion.Log.dll`, `Fusion.Realtime.dll`, `Fusion.Runtime.dll`, `Fusion.Sockets.dll`, `Fusion.Unity.dll`, `Photon.Realtime.dll`, `PhotonClient.dll`, `PhotonVoice.API.dll`, `PhotonVoice.dll`, `PhotonVoice.Fusion.dll`, and `PlayFab.dll`.
- A focused UTF-16 search for names such as `GillaIntegrity`, `GillaSceneGuard`, `GillaMoveCheck`, `GillaModeration`, `GillaNetGuard`, `GillaVoiceChecks`, `GillaVoiceReports`, `GillaItemCheat`, `GillaItemProof`, and `ModMenu` returned zero matches.

These results are limited to the exact encodings and search expressions used. The absence of a printable name is not proof that the corresponding method or class does not exist. Names may be absent, transformed, stored in metadata, represented through addresses, or removed from the binary during compilation/stripping.

### 55.5 Dynamic symbol limits

The dynamic-symbol inspection is not a decompilation of the library and does not recover the C# source or the implementation of GILLA methods. A dynamic symbol table is primarily relevant to dynamic linking and exported/imported symbols. It should not be mistaken for a complete list of internal functions.

## 56. `libgmw.so`: ELF Structure, Dependencies, and Imported Functions

### 56.1 ELF header and section inventory

The supplied `readelf -h` output identified `libgmw.so` as ELF64, little-endian, AArch64, type `DYN`, with 10 program headers and 23 section headers.

The supplied `readelf -S --wide` output included:

| Section | Type | File offset | Size | Flags | Purpose at a structural level |
|---|---|---:|---:|---|---|
| `.note.android.ident` | `NOTE` | `0x000270` | `0x000098` | `A` | Android build identification note. |
| `.dynsym` | `DYNSYM` | `0x000308` | `0x0003d8` | `A` | Dynamic symbol table. |
| `.dynstr` | `STRTAB` | `0x000794` | `0x000174` | `A` | Strings used by dynamic symbols. |
| `.rodata` | `PROGBITS` | `0x000d30` | `0x001194` | `AMS` | Read-only constants and embedded strings. |
| `.text` | `PROGBITS` | `0x001fb0` | `0x0034b4` | `AX` | Executable code section. |

No `.symtab` or `.strtab` section appeared in the filtered section listing. This is consistent with a library that does not retain the conventional full static symbol table. The library still has `.dynsym` and `.dynstr`, which are used for dynamic linking.

### 56.2 Dynamic dependencies

The supplied `readelf -d` output reported:

| Tag | Value |
|---|---|
| `NEEDED` | `liblog.so` |
| `NEEDED` | `libdl.so` |
| `NEEDED` | `libc.so` |
| `SONAME` | `libgmw.so` |
| `FLAGS` | `BIND_NOW` |
| `FLAGS_1` | `NOW` |

This is a small Android system-library dependency set in the observed dynamic section. It does not imply that the library has no other runtime interactions: code can use system calls or services through its imports, and the APK process can load other libraries.

### 56.3 Imported functions of interest

The targeted dynamic-symbol output included these entries as `UND` imports from libc:

| Imported function | Why it is relevant to the review | What it does not prove |
|---|---|---|
| `read` | File-descriptor read path. | Does not identify the file or content read. |
| `fopen` | Opens a file stream. | Does not identify the path without data-flow evidence. |
| `pread` | Reads at a specified file offset. | Does not reveal which metadata field is read. |
| `fread` | Reads bytes through a file stream. | Does not prove successful metadata parsing. |
| `fdopen` | Wraps a file descriptor as a stream. | Does not establish a security boundary. |
| `mprotect` | Changes memory protection for a mapped region. | Does not prove executable memory is created or that a protection is bypassed. |

All listed names were imported/undefined in the dynamic symbol table output. Their presence identifies APIs the library may call; it does not reveal the arguments, control flow, return-value checks, or actual call sites.

### 56.4 Dynamic symbol table and stripped-symbol caveat

The command filtered the dynamic symbol output to remove lines containing ` UND `. The resulting display contained the dynamic-symbol table heading but no visible defined-symbol entries. The `.dynsym` section itself was reported as 41 entries in total. This means no defined dynamic symbols were shown by that filter in the supplied terminal output; it does not mean the `.text` section contains no internal functions.

The absence of `.symtab` and `.strtab`, along with the lack of readable defined names in the filtered output, limits name-based analysis. It is reasonable to describe the library as lacking a visible full static symbol table in this inspection. It is not appropriate to claim that the code cannot be analyzed at all or that every internal routine is hidden beyond recovery.

## 57. GMW Metadata-Handling Strings and Their Evidentiary Meaning

The most significant new evidence comes from printable strings extracted from the `.so` file. The following strings were returned by the user-supplied ASCII string filter.

### 57.1 Directly observed strings

```text
assets/bin/Data/Managed/Metadata/global-metadata.dat
couldn't open %s (%d): the metadata isn't served
couldn't read the APK's metadata entry: not served
libgmw.so
libil2cpp GOT hook: %d slot(s) patched
libil2cpp.so
mprotect
mprotect failed
no base.apk found: the metadata isn't served
served decrypted metadata from the APK (%zu bytes)
the APK's metadata entry can't be used (%d): the metadata isn't served
the APK's metadata entry is %llu bytes: not served
the APK's metadata header is wrong: not served
the APK's metadata isn't wrapped: not served
the metadata copy on storage isn't the APK's (%lld bytes, the APK's %zu): ignored
```

These strings are preserved as literal evidence. Their grammar may be terse because they are diagnostic messages intended for logs rather than user-facing text.

### 57.2 String-by-string interpretation

| String or phrase | Supported interpretation | Confidence boundary |
|---|---|---|
| `assets/bin/Data/Managed/Metadata/global-metadata.dat` | The library contains the expected relative path of Unity's IL2CPP metadata file. | Direct string observation; actual open call path not recovered. |
| `no base.apk found` | A code path checks for or expects a `base.apk` file/container. | Direct string observation; the APK discovery method is unknown. |
| `couldn't read the APK's metadata entry` | A code path attempts to read a metadata entry from the APK. | Direct string observation; success/failure behavior is not recovered. |
| `the APK's metadata entry is %llu bytes` | A code path reports the size of an APK metadata entry. | Direct string observation; accepted size range is unknown. |
| `the APK's metadata header is wrong` | A validation path checks an expected metadata header. | Direct string observation; expected bytes and validation logic are unknown. |
| `the APK's metadata isn't wrapped` | A validation path distinguishes a wrapped from an unwrapped metadata representation. | Direct string observation; wrapper format is unknown. |
| `the metadata copy on storage isn't the APK's ... ignored` | A comparison or consistency check exists for a metadata copy on storage versus an APK-sourced copy. | Direct string observation; comparison method and trust decision are unknown. |
| `served decrypted metadata from the APK` | A success diagnostic describes serving decrypted metadata from the APK. | Direct string observation; runtime execution of this path was not independently observed. |
| `the metadata isn't served` | Multiple failure diagnostics indicate that metadata may be unavailable to the consumer if a prerequisite fails. | Direct string observation; exact fallback behavior is unknown. |
| `libil2cpp GOT hook: %d slot(s) patched` | A diagnostic is associated with patching one or more Global Offset Table slots used by `libil2cpp`. | Direct string observation; target slots, timing, and result are unknown. |
| `mprotect failed` | A code path reports a memory-protection change failure. | Direct string observation; intended permission transition and response are unknown. |

### 57.3 Strong architectural interpretation

Considered together with the `DT_NEEDED` dependency from `libil2cpp.so` to `libgmw.so`, these strings strongly support the interpretation that GMW participates in a custom IL2CPP metadata-loading, metadata-validation, or metadata-delivery process. The library likely expects to locate metadata in the APK, validate an expected wrapper/header, and make a usable representation available to IL2CPP. The diagnostic about a storage copy being ignored suggests that the APK-sourced representation may be preferred over a separate storage copy in at least one code path.

This is a **strong interpretation**, not a complete implementation trace. No function body, call graph, metadata transformation, key material, or cryptographic routine was recovered from the supplied output. The strings do not establish whether the transformation uses encryption, compression, encoding, obfuscation, a custom container, or a combination. They also do not establish whether the wrapper is intended primarily for intellectual-property protection, integrity, compatibility, or another design goal.

### 57.4 Relationship to the `GMW1` metadata header

The first eight bytes of `global-metadata.dat` were previously recorded as:

```text
47 4D 57 31 01 00 00 00
```

The first four bytes decode as ASCII `GMW1`. This observation is now consistent with the GMW library's metadata-related strings and the `libil2cpp.so` dependency on `libgmw.so`.

The combined evidence makes a GMW-related metadata wrapper or custom format a plausible and strong working model. It still does not prove that `GMW1` is a published format signature, that the file is encrypted, or that the four bytes alone define the entire file format. The following remain unknown:

- The meaning of version-like bytes after `GMW1`.
- The wrapper's exact header layout and length.
- Whether the payload is encrypted, compressed, encoded, authenticated, or merely repackaged.
- Whether a checksum, signature, MAC, or other integrity check is used.
- Whether metadata is transformed in memory, in an APK entry, or in another staging layer.
- Whether the storage-copy comparison uses a cryptographic hash, byte-for-byte comparison, size check, or another method.
- The exact point at which the decrypted or otherwise transformed representation is handed to IL2CPP.

Do not change the header bytes or experiment on the only evidence copy. Such changes would corrupt the artifact and would not establish the format.

### 57.5 What the GOT-hook diagnostic means

The string `libil2cpp GOT hook: %d slot(s) patched` is a direct clue that GMW contains a diagnostic associated with patching GOT slots in `libil2cpp.so`. The Global Offset Table is part of ELF dynamic linking and holds addresses used to resolve certain external symbol references.

The literal string does not reveal:

- Which symbol slots are targeted.
- Whether the hook is always installed or only under certain conditions.
- Whether the operation is intended for metadata delivery, compatibility, instrumentation, or another internal purpose.
- Whether the patch succeeds in the examined runtime.
- Whether the operation changes executable code, data pointers, or both.

The defensible statement is **“GMW contains a GOT-hook diagnostic referring to one or more patched `libil2cpp` slots.”** Avoid stronger wording such as “GMW bypasses anti-cheat” or “GMW defeats security checks”; the evidence does not support those claims.

### 57.6 Instruction-level update

The earlier Section 57 tables were based on strings and explicitly marked the open-call path as unrecovered. Sections 65–71 supersede that limitation: subsequent disassembly identified the GMW initializer, its `libil2cpp.so` callback, the selected `open`/`openat`/`fopen` relocation targets, the GOT-slot update helper, and the `open` wrapper's special handling of read-only paths ending in `global-metadata.dat`. The exact metadata-serving helper and the other two wrappers remain unreviewed.

## 58. Native Memory and Linker-Security Observations

### 58.1 `libgmw.so` program headers

The supplied `readelf -l` output reported these loadable segments and security-related program headers:

| Segment | File offset | Virtual address | File size | Memory size | Flags |
|---|---:|---:|---:|---:|---|
| `LOAD` | `0x000000` | `0x0` | `0x001fb0` | `0x001fb0` | `R` |
| `LOAD` | `0x001fb0` | `0x2fb0` | `0x003760` | `0x003760` | `R E` |
| `LOAD` | `0x005710` | `0x7710` | `0x000328` | `0x0008f0` | `R W` |
| `LOAD` | `0x005a38` | `0x8a38` | `0x000000` | `0x000420` | `R W` |
| `GNU_RELRO` | `0x005710` | `0x7710` | `0x000328` | `0x0008f0` | `R` |
| `GNU_STACK` | `0x000000` | `0x0` | `0x000000` | `0x000000` | `R W` |

No `LOAD` segment in the supplied output had both write and execute flags. The `GNU_STACK` flags were `RW`, without an execute flag. This is consistent with a non-executable stack declaration for this library. It does not establish the memory permissions of every mapping at runtime or prove the absence of every possible memory-corruption issue.

### 58.2 RELRO and eager binding

The program headers include `GNU_RELRO`, and the dynamic section reports both `BIND_NOW` and `FLAGS_1: NOW`. This combination is consistent with a Full RELRO-style linker configuration: relocation-related data in the RELRO region can be made read-only after eager symbol resolution.

This is a positive hardening indicator for the observed ELF artifact. It should not be overstated: the result is limited to `libgmw.so`, and the exact runtime mapping and Android loader behavior were not independently captured. The dynamic section of `libil2cpp.so` also reported `BIND_NOW` and `NOW`, but its program headers were not included in the shared output for this addendum.

### 58.3 `mprotect` must be interpreted in context

`libgmw.so` imports `mprotect` and contains the strings `mprotect` and `mprotect failed`. `mprotect` is a general operating-system API for changing memory access permissions. It can be used by legitimate runtimes, dynamic loaders, JIT systems, instrumentation, and memory-management code.

Its presence does not prove a vulnerability or an executable-memory transition. The exact address range, old/new permissions, call-site checks, and error-handling path are unknown. The program-header view did not show a permanently writable-and-executable `LOAD` segment in GMW, but runtime permission changes would require separate authorized observation to assess.

### 58.4 Security-hardening summary

| Indicator | `libgmw.so` | `libil2cpp.so` | Interpretation |
|---|---|---|---|
| `BIND_NOW` | Observed | Observed | Eager dynamic binding is requested. |
| `FLAGS_1: NOW` | Observed | Observed | NOW flag is present in dynamic metadata. |
| `GNU_RELRO` program header | Observed | Not supplied in this inspection | RELRO region is declared for GMW. |
| `GNU_STACK` without execute flag | Observed (`RW`) | Not supplied in this inspection | GMW declares a non-executable stack. |
| No W+X `LOAD` in supplied program headers | Observed | Not assessed | No load segment shown for GMW combined write and execute permissions. |
| `mprotect` import | Observed | Not among the selected IL2CPP matches | Requires call-site context; not a vulnerability by itself. |

## 59. Compiler and Android Build-Note Comparison

The user ran `readelf -n` and `readelf -p .comment` against both native libraries.

### 59.1 Shared compiler and linker identifiers

Both libraries reported:

```text
Linker: LLD 18.0.3
Android ... clang version 18.0.3
based on r522817c
```

The strings also included a compiler build identifier and build-feature suffix:

```text
Android (12470979, +pgo, +bolt, +lto, +mlgo, based on r522817c)
```

The NDK release mapping maintained by the Android NDK project identifies `clang-r522817c` with NDK r27c. See the [Android NDK LLVM toolchain-version reference](https://android.googlesource.com/platform/ndk/+/mirror-goog-main-ndk/docs/LLVM.md) and the [NDK release history](https://github.com/android/ndk/releases).

### 59.2 `.note.android.ident` comparison

The Android identification note showed the following values in the first four description bytes:

| Library | Bytes | Decimal value | NDK revision string | NDK build number |
|---|---|---:|---|---|
| `libgmw.so` | `1d 00 00 00` | `29` | `r27c` | `12479018` |
| `libil2cpp.so` | `19 00 00 00` | `25` | `r27c` | `12479018` |

The command output included the same NDK build number in each note. The Android note is an ELF build-identification record; it should not be confused with the APK manifest's `minSdkVersion` or `targetSdkVersion`. The note value is recorded here as an artifact property, not as a replacement for the manifest's declared Android compatibility values.

The Android NDK's `parse_elfnote.py` source documents the `.note.android.ident` structure and notes that it is emitted into Android binaries. See [Android NDK `parse_elfnote.py`](https://android.googlesource.com/platform/ndk/+/refs/tags/ndk-r27/parse_elfnote.py).

### 59.3 Compiler build-feature suffix

The `.comment` section includes `+pgo`, `+bolt`, `+lto`, and `+mlgo`. These terms identify features associated with the shipped compiler/toolchain build. They do not independently prove that every such optimization was applied to the particular library or that a specific optimization changed the security properties of the final machine code.

The build strings also included the compiler revision `d8003a456d14a3deb8054cdaa529ffbf02d9b262` and the branch base `r522817c`.

### 59.4 GNU Build ID comparison

| Library | Result from `readelf -n` |
|---|---|
| `libgmw.so` | The supplied output showed `.note.android.ident`; no GNU Build ID was displayed. |
| `libil2cpp.so` | GNU Build ID `436ead01917239f863cea6462786c43ff4d92dce`. |

A Build ID is useful for identifying a particular linked ELF build and for symbol/debug-file matching when corresponding artifacts exist. Its absence from the supplied GMW note output does not identify the build's author or imply tampering. The SHA-256 values in Section 60 remain the primary byte-for-byte fingerprints recorded for this sample.

### 59.5 What the comparison supports

The shared NDK/Clang/LLD identifiers support the conclusion that the two libraries were produced with the same reported toolchain family and NDK build. The different Android API values show a difference in the Android identity note embedded in the artifacts. These facts do not establish that the libraries were built from the same source tree, by the same person, in the same build job, or from the same commit.

## 60. Updated SHA-256 Evidence Manifest

The following SHA-256 values were reported by PowerShell `Get-FileHash` for the extracted artifacts. They identify the exact files hashed during the inspection; they do not establish publisher identity or authenticity without comparison to a trusted reference distribution.

| Artifact | Relative path | Size reported | SHA-256 |
|---|---|---:|---|
| Original APK | `GILLA.apk` | `928,394,551` bytes | `176C4E75EDCECADB760935D9CEFE66551A58C0877C7EB596F509A88A4A961380` |
| GMW native library | `lib/arm64-v8a/libgmw.so` | Not recorded in the shared hash table | `732A9096BE1675A3B9A1F63721475F2D6A030C6F72FCEEE976E0ACD3596ABC9C` |
| IL2CPP native library | `lib/arm64-v8a/libil2cpp.so` | `119,567,880` bytes | `0ABA1E841E79D08B9B9D7095D591BBC72DF0E2FDEE023C45DFD5133257CD0BB3` |
| IL2CPP metadata | `assets/bin/Data/Managed/Metadata/global-metadata.dat` | `15,976,196` bytes | `3E89EC6B99C7E66F2DBF555F37D0FD46C7B023607B15F1B2E81671619F20A123` |

### 60.1 Hash interpretation

- A matching SHA-256 strongly indicates that two files are byte-for-byte identical, subject to the usual cryptographic collision assumptions.
- A different SHA-256 means the files differ; it does not by itself show whether the difference is expected, malicious, or caused by a different version/build.
- Hashes should always be stored with file size, relative path, extraction method, and the command/tool used.
- Do not publish local Windows usernames, home-directory paths, access tokens, or unrelated personal information in a public evidence manifest.

### 60.2 Reproduction command

```powershell
$files = @(
    '.\lib\arm64-v8a\libgmw.so',
    '.\lib\arm64-v8a\libil2cpp.so',
    '.\assets\bin\Data\Managed\Metadata\global-metadata.dat'
)

foreach ($file in $files) {
    Get-FileHash $file -Algorithm SHA256
    Get-Item $file | Select-Object FullName, Length
}
```

The relative paths above assume the command is run from the extracted APK root. If the working directory differs, update the paths accordingly.

## 61. Reproducible PowerShell Commands for the Native Review

This section collects the read-only commands that produced the current evidence. The user installed `llvm-readelf.exe` from the Android NDK and invoked it through a PowerShell variable named `$readelf`. The commands below assume `$readelf` points to a working `llvm-readelf.exe` binary.

### 61.1 Set artifact paths

```powershell
$root = 'C:\Users\Admin\Desktop\gilla'
$gmw = Join-Path $root 'lib\arm64-v8a\libgmw.so'
$il2cpp = Join-Path $root 'lib\arm64-v8a\libil2cpp.so'
$metadata = Join-Path $root 'assets\bin\Data\Managed\Metadata\global-metadata.dat'
```

For a public README, replace local absolute paths with repository-relative paths. The absolute paths are shown here only as a reproducibility example from the examined workstation.

### 61.2 Verify ELF headers

```powershell
& $readelf -h $gmw
& $readelf -h $il2cpp
```

### 61.3 Inspect dynamic dependencies and linker flags

```powershell
& $readelf -d $gmw | Select-String 'NEEDED|SONAME|RPATH|RUNPATH|BIND_NOW|FLAGS'
& $readelf -d $il2cpp | Select-String 'NEEDED|SONAME|RPATH|RUNPATH|BIND_NOW|FLAGS'
```

### 61.4 Inspect selected symbols

```powershell
& $readelf --dyn-syms --wide --demangle $il2cpp
& $readelf --dyn-syms --wide $gmw
```

A symbol with `UND` is an undefined/imported reference resolved by the dynamic linker. A defined dynamic symbol is not necessarily the complete set of internal functions in the file.

### 61.5 Inspect sections and program headers

```powershell
& $readelf -S --wide $gmw
& $readelf -l $gmw
```

Use the program-header output to review segment permissions. Do not infer runtime mappings solely from section names.

### 61.6 Inspect notes and compiler comments

```powershell
& $readelf -n $gmw
& $readelf -p .comment $gmw
& $readelf -n $il2cpp
& $readelf -p .comment $il2cpp
```

### 61.7 Extract printable strings for a targeted review

The following PowerShell example uses the .NET ASCII decoder. It is suitable for a quick search for readable ASCII strings, not a complete string extraction or a reverse-engineering substitute.

```powershell
$bytes = [IO.File]::ReadAllBytes($gmw)
$ascii = [Text.Encoding]::ASCII.GetString($bytes)
[regex]::Matches($ascii, '[\x20-\x7E]{5,}') |
    ForEach-Object { $_.Value } |
    Sort-Object -Unique |
    Set-Content '.\libgmw-ascii-strings.txt' -Encoding UTF8
```

A zero-result search for a class or method name means only that the exact text was not found by that decoding and pattern. It is not evidence that the code is absent.

### 61.8 Hash the reviewed artifacts

```powershell
Get-FileHash $gmw -Algorithm SHA256
Get-FileHash $il2cpp -Algorithm SHA256
Get-FileHash $metadata -Algorithm SHA256
```

### 61.9 Preserve tool versions and outputs

```powershell
& $readelf --version
Get-Date -Format o
```

Store the tool version alongside every output file. Keep an untouched copy of each original artifact and perform parsing against a working copy. Record any transformations, such as reassembling split asset fragments, as separate derived artifacts.

## 62. Revised Findings, Limitations, and Defensive Review Priorities

### 62.1 Updated observation ledger

| ID | Observation | Evidence source | Confidence | Security conclusion |
|---|---|---|---|---|
| N-001 | `libil2cpp.so` is ELF64 AArch64, type `DYN`. | `readelf -h` output | High | Architecture fact; no vulnerability. |
| N-002 | `libil2cpp.so` depends on `libgmw.so`. | `readelf -d` `NEEDED` entry | High | Direct dependency relationship. |
| N-003 | `libgmw.so` is ELF64 AArch64, type `DYN`. | `readelf -h` output | High | Architecture fact; no vulnerability. |
| N-004 | GMW imports file-reading functions and `mprotect`. | Dynamic symbol table | High | APIs are available; call behavior not recovered. |
| N-005 | GMW contains metadata path, wrapper/header validation, APK-reading, and decrypted-metadata diagnostic strings. | ASCII strings from `.so` | High for string presence; strong for architectural role | Strong evidence of a custom metadata-loading/validation role; algorithm unknown. |
| N-006 | GMW contains a GOT-hook diagnostic referring to patched IL2CPP slots. | ASCII string from `.so` | High for string presence | Exact targets and runtime execution are unknown. |
| N-007 | GMW has `.note.android.ident` API value 29, NDK r27c/build `12479018`, Clang 18.0.3, LLD 18.0.3. | `readelf -n` and `.comment` | High | Build provenance indicator; not source provenance. |
| N-008 | IL2CPP has `.note.android.ident` API value 25 and the same reported NDK/Clang/LLD family. | `readelf -n` and `.comment` | High | Distinct API note; not a manifest override. |
| N-009 | IL2CPP GNU Build ID is `436ead01917239f863cea6462786c43ff4d92dce`. | `readelf -n` | High | Artifact/build identifier. |
| N-010 | GMW segment output shows RX code, RW data, GNU_RELRO, and RW non-executable GNU_STACK. | `readelf -l` output | High for reported program headers | Positive hardening indicators; runtime mappings not captured. |
| N-011 | Both libraries report `BIND_NOW` and `NOW`. | `readelf -d` output | High | Eager binding indicator. |
| N-012 | Four inspected Unity SerializedFiles report no embedded TypeTree definitions. | `UnityDataTool sf metadata` output | High | Explains the observed generic dump limitation. |
| N-013 | No `*.typetreedata` file was found under the extracted GILLA directory. | Recursive file search | High for searched directory | No matching external file in that directory; not globally exhaustive. |
| N-014 | A focused runtime-registry filter produced 20 GILLA security/moderation/voice/menu records. | `RuntimeInitializeOnLoads.json` output | High | Initialization inventory; method bodies remain unknown. |
| N-015 | The selected GILLA class/method names were not found by the attempted ASCII/UTF-16 searches. | String-search outputs | High for exact searches | Absence of exact strings does not prove absence of code. |

### 62.2 Positive hardening indicators observed

The native review identified several configuration indicators that are generally considered useful hardening measures in ELF shared libraries:

- `BIND_NOW` / `NOW` in the dynamic section.
- `GNU_RELRO` in GMW's program headers.
- `GNU_STACK` declared `RW` without execute permission in GMW's program headers.
- No GMW `LOAD` segment shown with both write and execute flags.

These are observations about the supplied binary metadata. They do not prove that the entire application, all native libraries, the Unity runtime, or the device process has no memory-safety weakness.

### 62.3 High-priority defensive questions

1. **Metadata-loading trust:** How does GMW identify the APK entry, validate the wrapper/header, compare the storage copy, and handle malformed or truncated input?
2. **Failure handling:** What is the exact result when the APK cannot be found, the entry cannot be read, the header is wrong, or `mprotect` fails?
3. **Integrity semantics:** Is the storage-copy comparison cryptographic, bytewise, size-only, or another mechanism? Is any authenticity key embedded, derived, or supplied externally?
4. **GOT-hook scope:** Which `libil2cpp` slots are affected, and what legitimate purpose does the hook serve? Does the code verify target library identity and expected relocation state?
5. **Memory permissions:** What protection transitions are requested through `mprotect`, and are errors handled safely?
6. **Server authority:** Do server-side systems independently validate movement, inventory, permissions, moderation, and purchases?
7. **Privacy:** Do microphone and voice-report paths clearly communicate collection, processing, transmission, retention, and user controls?
8. **Moderator authorization:** Are moderator-only actions enforced by the backend rather than only by the client interface?

These questions are for source review, vendor clarification, or a controlled authorized test. They are not instructions to bypass the protection or manipulate live sessions.

### 62.4 What remains unproven

The available evidence does **not** prove:

- The exact GMW metadata wrapper format or its cryptographic algorithm.
- That `global-metadata.dat` is definitely encrypted rather than wrapped, compressed, encoded, obfuscated, or otherwise transformed.
- That the GMW decrypted-metadata path ran successfully during the examined app session.
- The exact GOT slots or functions modified by GMW.
- That `mprotect` is used to create writable-and-executable memory.
- That the `GillaIntegrity`, `GillaNetGuard`, `GillaModeration`, or `GillaMoveCheck` methods work correctly or incorrectly.
- That the game can be compromised, accounts can be accessed, or server-side controls can be bypassed.
- That any vulnerability is exploitable.

### 62.5 Recommended review order

| Priority | Review area | Reason | Safe next evidence |
|---|---|---|---|
| P1 | GMW metadata loader | New strong architectural evidence and critical runtime dependency | Authorized source review, vendor documentation, or controlled benign launch logs. |
| P1 | Integrity and scene/movement checks | High-impact class families are registered during startup | Method signatures and source bodies, with owner authorization. |
| P1 | Server-side authority | Client-side behavior cannot establish backend trust | Backend configuration or an authorized staging test. |
| P2 | Moderation and moderator controls | Access control and abuse-report pathways matter to player safety | Role model, server authorization checks, and audit records. |
| P2 | Voice and microphone handling | Audio data is privacy-sensitive | Data-flow documentation and privacy/retention review. |
| P2 | Inventory and item proofs | Client-side ownership claims should not be trusted by the server | Server transaction and item-ownership logic. |
| P3 | ELF hardening across all `.so` files | GMW and IL2CPP were reviewed, but not every native library | Repeat read-only ELF header/program-header checks for each library. |

## 63. Native Investigation Change Log and Updated Status Matrix

### December 23, 2026 — Native ELF and metadata-handling addendum

Added or updated the following evidence:

- Located `libgmw.so` in `lib/arm64-v8a` and identified it as ELF64 AArch64.
- Recorded the dependency from `libil2cpp.so` to `libgmw.so`.
- Recorded GMW dependencies on `liblog.so`, `libdl.so`, and `libc.so`.
- Recorded GMW imports of `read`, `fopen`, `pread`, `fread`, `fdopen`, and `mprotect`.
- Recorded diagnostic strings relating to `global-metadata.dat`, APK metadata entry lookup, wrapper/header validation, metadata-copy comparison, decrypted-metadata delivery, GMW failure states, and an IL2CPP GOT-hook diagnostic.
- Recorded the GMW ELF sections `.note.android.ident`, `.dynsym`, `.dynstr`, `.rodata`, and `.text`; no `.symtab` or `.strtab` appeared in the filtered section output.
- Recorded GMW program-header permissions, including RX code, RW data, GNU_RELRO, and an RW non-executable GNU_STACK declaration.
- Recorded `BIND_NOW` and `NOW` in the dynamic sections of both GMW and IL2CPP.
- Recorded NDK r27c, NDK build number `12479018`, Clang 18.0.3, and LLD 18.0.3 from the two libraries' build metadata.
- Recorded Android-note API values 29 for GMW and 25 for IL2CPP.
- Recorded IL2CPP GNU Build ID `436ead01917239f863cea6462786c43ff4d92dce`.
- Added the SHA-256 fingerprints of `libgmw.so` and `libil2cpp.so` to the existing metadata hash record.
- Expanded the focused initialization register to 20 GILLA security/moderation/voice/menu records.
- Updated the TypeTree status of `globalgamemanagers`, `level0`, and `sharedassets0.assets`; all four inspected SerializedFiles report `TypeTree Definitions: No`.
- Recorded that the recursive search for `*.typetreedata` returned no result within the extracted GILLA directory.
- Added a reproducible PowerShell command set for read-only ELF inspection and evidence hashing.

### Updated status matrix

| Area | Current status | Remaining limitation |
|---|---|---|
| APK identity and manifest | Reviewed from shared outputs | Independent re-download and signer comparison not performed here. |
| Android wrapper and selected Java classes | Partially reviewed | Full component and call-flow review remains incomplete. |
| Unity version | `6000.5.2f1` observed in SerializedFile metadata | Exact build-to-release provenance not established. |
| IL2CPP architecture | ELF64 AArch64 confirmed | Full method-level native analysis not performed. |
| `global-metadata.dat` | 15,976,196 bytes; `GMW1` header; SHA-256 recorded | Exact format and transformation remain unknown. |
| GMW native library | ELF, dependencies, strings, sections, program headers, notes, and hash inspected | Function bodies and metadata transformation implementation not recovered. |
| IL2CPP native library | ELF header, selected imports/symbols, dynamic dependencies, build notes, Build ID, and hash inspected | Full symbols, code paths, and data flow not recovered. |
| Metadata-loading architecture | Strong evidence that GMW participates in metadata loading/validation/delivery | Runtime path and algorithm not independently verified. |
| GOT-hook behavior | Diagnostic string found in GMW | Target slots and actual runtime execution unknown. |
| Native hardening | GMW shows RELRO, non-executable stack declaration, no W+X LOAD in supplied output; both libraries show NOW flags | Runtime mappings and every other native library not assessed. |
| TypeTrees | Four SerializedFiles individually inspected; all report `No` | No matching `*.typetreedata` found in extracted tree. |
| Script references | 52 `scriptTypes` entries matched to 52 MonoScript object rows | No names or field layouts decoded from those records. |
| GILLA runtime initialization | Focused subset of 20 registrations documented | Managed method bodies and exact execution paths unavailable. |
| Networking and backend | Photon/Fusion/PlayFab dependencies observed | Server-side authorization and deployed configuration not tested. |
| Voice and privacy | Android/Photon/FMOD capture components and voice-related classes identified | End-to-end data flow and retention not established. |
| Confirmed exploitable vulnerabilities | None | No authorized exploit validation or backend test performed. |

**Final assessment:** The new native evidence substantially improves the architectural understanding of GILLA. In particular, the dependency and embedded diagnostics strongly indicate that `libgmw.so` is involved in handling the custom IL2CPP metadata representation associated with the observed `GMW1` header. The exact wrapper format, runtime control flow, and protection algorithm remain unknown. No vulnerability has been confirmed, and the results should be treated as a preliminary static review rather than a complete security audit.

---

## References for the Native Addendum

- [Unity `6000.5` — `RuntimeInitializeLoadType`](https://docs.unity.com/en-us/engine/6000.5/script-reference/unityengine/runtimeinitializeloadtype)
- [Android NDK — `parse_elfnote.py` for `.note.android.ident`](https://android.googlesource.com/platform/ndk/+/refs/tags/ndk-r27/parse_elfnote.py)
- [Android NDK — LLVM toolchain version mapping](https://android.googlesource.com/platform/ndk/+/mirror-goog-main-ndk/docs/LLVM.md)
- [Android NDK releases](https://github.com/android/ndk/releases)
- [Unity Technologies — UnityDataTools](https://github.com/Unity-Technologies/UnityDataTools)

## 64. Public Developer Attribution and Corporate Record

### 64.1 Scope and identification standard

This section records who publicly stands behind the GILLA application inspected in this report. It separates four concepts that should not be conflated:

1. **Public studio / developer name:** the name presented to players and used by the official GILLA website.
2. **Legal entity:** the company named in the game's legal terms and copyright notices.
3. **Company members:** people listed in the relevant state corporate register as authorized members of that entity.
4. **Individual creative and technical contributors:** programmers, designers, artists, writers, audio contributors, producers, and other staff specifically credited with making the game.

The available official materials establish the first three categories to different degrees. They do **not** provide a complete individual development-credit list. Corporate membership must not be described as proof that a person personally wrote the code, designed the game, or founded the studio unless a separate reliable source establishes that role.

### 64.2 Official public-facing studio identity

The official GILLA website uses the name **Play Gilla** in its public presentation. Its footer states: “© 2026 Content Media LLC, operating as Play Gilla.” The site's Terms of Service, last updated December 11, 2026, state that the agreement is between the player and **Content Media LLC, operating as Play Gilla**. The Terms say they cover Gilla, its online services, the website, and the official GILLA Discord server.

The official website also links to the Meta Quest store listing for GILLA. The listing used in this investigation is Meta store application ID `1440338659156877`:

- Official website: https://gillavr.com/
- Official Terms of Service: https://gillavr.com/terms
- Meta Quest listing: https://www.meta.com/experiences/gilla/1440338659156877/

**Finding:** `Play Gilla` is the public-facing studio / developer identity, while `Content Media LLC` is the legal entity identified by the official GILLA site and terms. This is supported directly by the publisher's own materials.

### 64.3 Copyright and rights-holder statements

The official Fan Content & Assets policy states that GILLA's monsters, models, maps, art, animations, sounds, music, and code are protected by copyright held by Content Media LLC operating as Play Gilla for GILLA's makers. The official player-model license describes Content Media LLC as a Florida limited liability company operating as Play Gilla and says it holds the relevant rights on behalf of GILLA's owners.

These statements support identifying Content Media LLC as the entity publicly administering or holding the stated rights for GILLA. They do not identify every individual author or establish the contribution of each person involved in production.

Sources:

- Official Fan Content & Assets policy: https://gillavr.com/fan-content
- Official Player Model and license page: https://gillavr.com/player-model

### 64.4 Florida corporate-register record

A search of the Florida Department of State, Division of Corporations record for **CONTENT MEDIA LLC** returned the following company-level facts:

| Field | Official register result |
|---|---|
| Legal name | CONTENT MEDIA LLC |
| Entity type | Florida Limited Liability Company |
| Document number | `L24000514331` |
| Date filed | December 11, 2024 |
| Status shown in the accessed record | ACTIVE |
| Report history shown | 2025, April 20 2026, and amended annual report dated December 1, 2026 |

The accessed state record lists two persons under the title `AMBR`:

| Name as displayed by Florida | Register designation |
|---|---|
| Justin Windsor | AMBR |
| Chase Windsor | AMBR |

The Florida Department of State's own title-abbreviation page defines `AMBR` as **Authorized Member**. The Department's FAQ explains that, in an LLC, a member is the equivalent of an owner. Therefore, the corporate record supports describing Justin Windsor and Chase Windsor as **authorized members of Content Media LLC** in the record accessed for this audit.

Official sources:

- Florida Division of Corporations — Content Media LLC record: https://search.sunbiz.org/Inquiry/CorporationSearch/SearchResultDetail?aggregateId=flal-l24000514331-326e7314-584c-4f74-851e-b87ab3838159&directionType=CurrentList&inquirytype=EntityName&listNameOrder=CONTENTMANAGEMENT+F050000011170&searchNameOrder=CONTENTMEDIA+L240005143310&searchTerm=CONTENTIVITY+LLC
- Florida Department of State — Title abbreviations (`AMBR` = Authorized Member): https://dos.fl.gov/sunbiz/search/guides/corporation-records/title-abbreviations/
- Florida Department of State — Division FAQs, question on LLC members and managers: https://dos.fl.gov/sunbiz/about-us/faqs/

### 64.5 What can and cannot be concluded about the individual creators

**Supported by primary sources:**

- The public-facing studio identity is Play Gilla.
- The legal entity identified by GILLA's own Terms and copyright footer is Content Media LLC.
- Florida's corporate register lists Justin Windsor and Chase Windsor as `AMBR` (Authorized Member) of Content Media LLC in the accessed record.
- The official legal and rights pages associate Content Media LLC, operating as Play Gilla, with GILLA and its intellectual property.

**Not established by the sources reviewed:**

- Which of the listed members personally programmed the game.
- Who designed the game, characters, environments, monsters, music, or visual identity.
- Whether Justin Windsor or Chase Windsor are the original founders, lead developers, directors, or sole creators.
- The number of employees or contractors involved.
- The names or roles of any additional contributors.

Accordingly, this report does **not** label the two authorized members as confirmed individual game creators. The accurate wording is: **“GILLA is publicly presented by Play Gilla and legally associated with Content Media LLC; the Florida corporate record lists Justin Windsor and Chase Windsor as authorized members of that LLC. Individual game-development credits were not found in the official sources reviewed.”**

### 64.6 Identity and similarly named projects

The name “GILLA” is not unique across app stores, fan projects, or community-made versions. Attribution in this report is tied to the inspected Android package `com.playgilla.gilla` and the official GILLA website and Meta listing identified above. It must not be transferred to similarly named applications, unofficial modded builds, fan projects, or clone listings without independently matching their package identifiers, store IDs, publisher details, and legal notices.

### 64.7 Evidence confidence

| Claim | Evidence class | Confidence | Notes |
|---|---|---|---|
| Play Gilla is the public studio identity | Official website and official legal pages | High | First-party attribution. |
| Content Media LLC is the legal entity behind Play Gilla | Official Terms and copyright footer | High | Explicitly stated by the publisher. |
| Content Media LLC is registered in Florida | Florida Division of Corporations record | High | Primary government corporate record. |
| Justin Windsor and Chase Windsor are listed as AMBR | Florida Division of Corporations record | High | The record lists both names and the AMBR title. |
| AMBR means Authorized Member | Florida Department of State title guide | High | Official abbreviation guide. |
| The two members personally created or programmed GILLA | No direct evidence found | Not established | Requires explicit credits or a first-party statement. |
| Full development team and contributor list | No public first-party roster found | Not established | Do not infer a team from corporate filings. |

### 64.8 Change-log entry — public attribution research

Added a public-attribution review based on the official GILLA website, Terms of Service, Fan Content & Assets policy, Player Model license, and Florida Department of State corporate records. This update identifies Play Gilla as the public-facing studio name and Content Media LLC as the legal entity named by the official GILLA materials. It records Justin Windsor and Chase Windsor as authorized members (`AMBR`) listed in the accessed Florida corporate record, while explicitly avoiding an unsupported claim that they are individually credited developers or creators of the game.

**Attribution conclusion:** The company and public studio identity are identified. Individual creative and technical authorship remains undisclosed in the official sources reviewed.
### Public attribution sources (Section 64)

- [GILLA official website](https://gillavr.com/) — public studio identity and copyright footer.
- [GILLA Terms of Service](https://gillavr.com/terms) — identifies Content Media LLC operating as Play Gilla; last-updated date stated on the page.
- [GILLA Fan Content & Assets](https://gillavr.com/fan-content) — copyright-holder statement.
- [GILLA Player Model and license](https://gillavr.com/player-model) — rights-holder statement.
- [Meta Quest GILLA listing, app ID 1440338659156877](https://www.meta.com/experiences/gilla/1440338659156877/) — store identity reference.
- [Florida Division of Corporations — Content Media LLC](https://search.sunbiz.org/Inquiry/CorporationSearch/SearchResultDetail?aggregateId=flal-l24000514331-326e7314-584c-4f74-851e-b87ab3838159&directionType=CurrentList&inquirytype=EntityName&listNameOrder=CONTENTMANAGEMENT+F050000011170&searchNameOrder=CONTENTMEDIA+L240005143310&searchTerm=CONTENTIVITY+LLC) — entity status and authorized-member entries.
- [Florida Department of State — title abbreviations](https://dos.fl.gov/sunbiz/search/guides/corporation-records/title-abbreviations/) — defines AMBR as Authorized Member.
- [Florida Department of State — Division FAQs](https://dos.fl.gov/sunbiz/about-us/faqs/) — explains LLC member/owner distinction.

# GillaMetaWrap Instruction-Level Addendum — December 23, 2026

This addendum records instruction-level observations obtained after the initial string, section, and relocation review of `libgmw.so`. It supersedes earlier statements in Sections 57 and 63 that said the actual metadata-file open path and GOT update sequence had not yet been recovered. The earlier statements were accurate at the time they were written; the new disassembly now provides additional static evidence.

The scope remains strictly static and read-only. The analysis below documents the observed implementation structure and defensive-review questions. It does not provide a procedure for disabling, replacing, or bypassing the protection, and it does not establish that every code path executes in a live GILLA session.

## 65. GillaMetaWrap Instruction-Level Analysis: Initializer and Module Discovery

### 65.1 Artifact identity and analysis basis

The library examined in this stage is:

```text
lib/arm64-v8a/libgmw.so
Size: 25,000 bytes
ELF class: ELF64
ELF data: little-endian
Machine: AArch64
Type: DYN (shared object)
Section count: 23
SHA-256: 732A9096BE1675A3B9A1F63721475F2D6A030C6F72FCEEE976E0ACD3596ABC9C
```

The section table contains `.dynsym` (41 entries), `.dynstr`, `.rela.dyn`, `.rela.plt`, `.rodata`, `.text`, `.plt`, `.data.rel.ro`, `.fini_array`, `.init_array`, `.dynamic`, `.got.plt`, `.relro_padding`, and `.bss`. No `.symtab` or `.strtab` section was shown in the supplied section listing. This limits ordinary name-based navigation but does not prevent instruction-level review of known virtual addresses.

The disassembly was produced using LLVM `llvm-objdump` from Android NDK r30 tools. The target itself reports Android NDK r27c / build `12479018`, Clang 18.0.3, and LLD 18.0.3 in its build notes; the analyst's disassembler version is not the target compiler version.

### 65.2 Automatic initialization at `0x4eb8`

The ELF dynamic section reports an `.init_array` with a size of 8 bytes. The corresponding relocation data identifies the initializer target as virtual address `0x4eb8`. The function at that address performs three dynamic symbol lookups using `dlsym` with a first argument of `-1`, which is the conventional `RTLD_NEXT` handle on the Android/Linux dynamic-linker interface.

The three requested symbol-name pointers resolve to strings in `.rodata`:

- `open` at virtual address `0x0de8` (the string's location relative to the `.rodata` section is `0xb8`).
- `openat` at virtual address `0x0ed8` (section-relative offset `0x1a8`).
- `fopen` at virtual address `0x100c` (section-relative offset `0x2dc`).

The addresses returned by `dlsym` are stored in GMW global slots at offsets associated with `0x8e38`, `0x8e40`, and `0x8e48`. Later code uses the first saved pointer when it delegates an ordinary `open` request. The existence of the saved `openat` and `fopen` pointers is visible in the initializer; the corresponding wrappers require their own review before their exact behavior can be described.

After preparing these pointers, the initializer calls `dl_iterate_phdr` and supplies an internal callback at `0x4f3c`.

### 65.3 Callback at `0x4f3c`: module discovery

The callback receives the data supplied by the dynamic loader for each loaded ELF object. The disassembly shows a call to `strstr` against the object's name and a string identifying `libil2cpp.so`. The callback therefore searches the loaded-module list for the IL2CPP library by name substring.

When a matching module is found, the callback:

1. Retains the module name/path in GMW-owned storage when the path is absolute and within the local buffer limit used by the code.
2. Walks the object's program-header entries and looks for a `PT_LOAD` segment to establish the module's load-bias/base relationship.
3. Reads the dynamic segment and processes dynamic-linking metadata.
4. Passes relevant dynamic-symbol and relocation information to a helper that checks selected symbol names.
5. Emits a log message containing the number of slots reported as patched.

The callback returns a non-zero result on the matching-module path, which is consistent with stopping `dl_iterate_phdr` after the desired object is processed. A nonmatching object follows the zero-return path so enumeration can continue.

**Confidence:** High that the callback deliberately selects `libil2cpp.so` and parses its ELF dynamic metadata. The precise validation of all pointer ranges and malformed-header cases has not been established from the excerpt alone.

## 66. Dynamic Relocation Scan and Selected IL2CPP GOT Entries

### 66.1 Relocation-processing helper at `0x516c`

The callback transfers relocation-related information to a helper beginning at `0x516c`. The disassembly shows a loop over relocation entries, extraction of the symbol index from relocation information, calculation of the corresponding symbol-table entry, and a string comparison against the relevant dynamic symbol name.

The helper uses a dynamic-symbol entry stride of 24 bytes, consistent with an ELF64 `Elf64_Sym` record. It compares candidate symbol names against the three strings already resolved by the initializer: `open`, `openat`, and `fopen`.

For a matching symbol/relocation pair, the code passes:

- the address of the relocation slot in the target module;
- the replacement-function address in GMW;
- a GMW-owned location where the original pointer may be retained;
- associated relocation/symbol information used by the helper.

The destinations visible in the earlier callback disassembly are:

| Symbol selected in IL2CPP | GMW replacement address | Original-pointer storage reference |
|---|---:|---:|
| `open` | `0x5438` | global storage referenced around `0x8e38` |
| `openat` | `0x55f4` | global storage referenced around `0x8e40` |
| `fopen` | `0x57c0` | global storage referenced around `0x8e48` |

These are virtual addresses within the inspected `libgmw.so`, not file offsets and not addresses in a running process. Runtime addresses depend on the loader's mapping and load bias.

### 66.2 What this establishes

Taken together, the initializer, callback, relocation loop, helper calls, and diagnostic string provide strong instruction-level evidence of a GOT-slot interception mechanism targeting selected file-opening functions imported by `libil2cpp.so`.

This is stronger than the earlier string-only observation. The implementation path shows that GMW searches the target's dynamic relocation metadata for the three names and routes the corresponding slot/update information to its patch helper.

It still does not establish that every target slot is found or modified at runtime, that the operation succeeds on every device/build, or that the purpose is malicious or exploit-related. The observed behavior is consistent with a custom metadata-loading/virtualization mechanism for the IL2CPP metadata file.

### 66.3 Relocation terminology

A GOT or PLT relocation is part of ELF dynamic linking. GMW is handling data pointers associated with external symbols; the observed operation should not be described as rewriting the body of the `open` implementation or injecting arbitrary executable code. The replacement routines are code already present in `libgmw.so`.

## 67. GMW GOT-Slot Update Helper and Memory-Permission Handling

### 67.1 Helper interface inferred from the call site

The helper beginning at `0x5288` receives a target slot address, a replacement pointer, and an optional output pointer for the original value. The first part of the function checks whether the optional output pointer is non-null and whether its current value is zero; if so, the current slot value is copied there before the update attempt proceeds.

This is consistent with preserving the original function pointer so a wrapper can delegate ordinary requests to the platform/IL2CPP implementation. The `open` wrapper later loads a saved function pointer from GMW global storage and calls it for requests that do not enter the special metadata path.

### 67.2 Mapping lookup through `/proc/self/maps`

The helper calls `sysconf` with selector `39`, then opens `/proc/self/maps` using `fopen`. It reads lines into a 512-byte local buffer and parses each line with a format equivalent to:

```text
%lx-%lx %4s
```

It compares the target slot address with the start/end range from each mapping entry. For the matching range, the permission characters are translated into protection bits corresponding to read, write, and execute.

This is direct evidence that the helper attempts to determine the current mapping permissions before updating the slot. It also confirms that `/proc/self/maps` is a runtime input to the permission-management path.

### 67.3 Temporary write permission

If the discovered mapping is already writable, the code can write the new pointer without a permission transition. If the mapping is not writable, the helper computes a page-aligned address using the page size obtained from `sysconf`, then calls `mprotect` with the discovered protection bits plus the write bit.

If that initial permission change fails, the helper logs a `mprotect failed` diagnostic and exits the update path without performing the slot write. If it succeeds, the code stores the replacement pointer and makes a second `mprotect` call using the previously derived permission bits, attempting to restore the mapping's original permissions.

The second `mprotect` return value is not checked in the displayed instruction sequence. This is a legitimate robustness-review question: the implementation does not visibly log or branch on a failure of the restoration call in this excerpt. It is **not** enough by itself to establish a practical vulnerability; impact would depend on the actual mapping, platform behavior, and whether restoration can fail in the target environment.

### 67.4 Fallback when mapping information is unavailable

The code has fallback behavior when `/proc/self/maps` cannot be opened or a usable mapping line is not obtained. In the displayed path, the fallback protection value is set to read-only, and the helper proceeds with a write-enable attempt before trying to restore that fallback value.

This deserves a focused defensive review because the fallback is an assumption rather than a permission value read from the matching mapping. The impact is not established: the target GOT slot is expected to reside in relocation-related data, and the final runtime mapping may in fact be read-only after RELRO. The correct assessment requires a benign runtime observation of the mapping and the return values, not a guess based on the static fallback.

### 67.5 Scope of the memory operation

The helper aligns the target address to a page boundary and applies the permission change to one page. The permission mask is formed by preserving the observed read/execute bits and adding write; the code does not visibly add execute permission. Therefore, this fragment does not demonstrate a writable-and-executable (`W+X`) permission transition.

The code writes a function pointer into a relocation slot. It does not show a write into the `.text` instruction bytes of `libil2cpp.so`.

## 68. The `open` Wrapper and Metadata-Path Recognition

### 68.1 Wrapper address and preserved call state

The replacement function for `open` begins at `0x5438`. Its prologue preserves the general-purpose argument registers and vector argument registers before processing the request. This is consistent with a wrapper that must preserve the calling convention, including the variadic arguments used by `open` when creation flags require a mode argument.

The wrapper also retrieves the optional mode argument for relevant flag combinations and preserves it when delegating to the saved original `open` function.

### 68.2 Filename suffix check

The disassembly contains three constant comparisons that reconstruct the ASCII suffix:

```text
global-metadata.dat
```

The code first checks that the supplied path is long enough, then compares the final 19 bytes of the path with that exact filename. The check is a suffix comparison rather than a full canonical-path comparison in the displayed code. It therefore recognizes a path ending in that filename; the complete path identity and the APK-entry decision are handled elsewhere in GMW.

The exact filename is also present as part of a longer relative path in `.rodata`:

```text
assets/bin/Data/Managed/Metadata/global-metadata.dat
```

### 68.3 Read-only request condition

The wrapper checks the access-mode portion of the flags (`flags & O_ACCMODE`). The special metadata branch is taken when the suffix matches and the access mode is `O_RDONLY` (zero). Requests that do not meet the special condition are delegated through the saved original `open` pointer.

For the special read-only request, the wrapper calls an internal helper at `0x58ac`. If the helper returns a negative result, the wrapper sets `errno` to `13` (`EACCES`) and returns `-1`. A nonnegative result is returned through the wrapper's normal path.

This establishes the presence of a dedicated metadata-serving branch for a read-only open of a path ending in `global-metadata.dat`. The internal implementation of `0x58ac` has not been reconstructed in this addendum, and no claim is made about its precise transformation, cryptographic operation, or data format.

### 68.4 Scope and caveats

Only the `open` replacement at `0x5438` was disassembled in this stage. The callback identifies replacement addresses for `openat` (`0x55f4`) and `fopen` (`0x57c0`), but their function bodies have not yet been independently reviewed. It would be incorrect to assume that those wrappers implement exactly the same path/flag logic as `open` until their instructions are examined.

The `open` wrapper's suffix check is a review item, not a demonstrated path-confusion vulnerability. Whether it can cause an unintended match depends on how the helper validates the APK entry, verifies the expected metadata wrapper, compares storage copies, and handles failures.

## 69. ARM64 Cache-Coherency Helper at `0x63d0`

The helper at `0x63d0` contains architecture-specific cache maintenance operations:

- `mrs ..., CTR_EL0` reads the ARM cache-type register.
- `dc cvau` cleans data-cache lines by virtual address to the point of unification when required by the reported cache properties.
- `dsb ish` waits for relevant memory operations to complete within the inner-shareable domain.
- `ic ivau` invalidates instruction-cache lines by virtual address when required.
- `isb` synchronizes the instruction stream after the cache operations.

The call site in the GOT-update helper passes the slot address as the start and the slot address plus eight bytes as the end. Eight bytes is the width of an AArch64 pointer. The helper therefore performs cache-maintenance operations over the pointer-sized range after the GOT-slot update.

This routine resembles a generic instruction/data cache synchronization helper. Its presence does not prove that GMW modifies executable instructions: the observed caller has just updated a data pointer in a GOT slot. A general cache helper may be used even where instruction-cache invalidation is not strictly necessary for the particular data-only update.

## 70. Consolidated GillaMetaWrap Control-Flow Model and Security Review

### 70.1 High-level model based on static evidence

The observations now support the following model:

1. The ELF loader processes `libgmw.so` and its initializer at `0x4eb8` runs.
2. The initializer resolves the original `open`, `openat`, and `fopen` symbols using `dlsym(RTLD_NEXT, ...)` and stores their pointers.
3. The initializer calls `dl_iterate_phdr` with the callback at `0x4f3c`.
4. The callback searches loaded modules for `libil2cpp.so`.
5. The callback examines the target's dynamic metadata and sends the matching `open`, `openat`, and `fopen` relocation slots to GMW's patch helper.
6. The patch helper records the original slot pointer when requested, inspects `/proc/self/maps`, manages page permissions with `mprotect`, writes a replacement pointer, and invokes cache maintenance.
7. The `open` replacement at `0x5438` recognizes a read-only request for a path ending in `global-metadata.dat` and routes that request to an internal helper at `0x58ac`. Other requests delegate to the saved original `open` pointer.

This is a static control-flow reconstruction from the supplied instruction excerpts. It does not prove that the code executed during a particular launch, that all three slots were patched successfully, or that the metadata-serving helper always succeeds.

### 70.2 Evidence versus interpretation

| Statement | Evidence class | Assessment |
|---|---|---|
| GMW resolves `open`, `openat`, and `fopen` through `dlsym` using `RTLD_NEXT`. | Direct instruction evidence | High confidence. |
| GMW enumerates loaded ELF objects and selects a name containing `libil2cpp.so`. | Direct instruction evidence | High confidence. |
| GMW examines ELF dynamic/relocation metadata and compares symbol names. | Direct instruction evidence | High confidence. |
| GMW passes the three matching slots to a pointer-update helper. | Direct instruction evidence and replacement addresses | High confidence. |
| The pointer-update helper consults `/proc/self/maps` and uses `mprotect`. | Direct instruction evidence | High confidence. |
| The helper attempts to restore original permissions after writing. | Direct instruction evidence | High confidence; successful restoration not verified. |
| The `open` replacement special-cases read-only paths ending in `global-metadata.dat`. | Direct instruction evidence | High confidence. |
| The special branch obtains metadata through an APK wrapper/validation path. | Combined strings and call to `0x58ac` | Strong interpretation; helper body remains unreviewed. |
| The transformation uses a specific cryptographic algorithm. | Not established | Unknown. |
| The implementation has an exploitable vulnerability. | No proof | Not established. |

### 70.3 Defensive review questions raised by the code

The following questions are appropriate for source review, vendor disclosure, or a controlled test with the owner's permission:

- Does the dynamic relocation scanner validate dynamic-table pointers, symbol indexes, relocation counts, and string-table bounds before dereferencing them?
- Does it verify that the selected `libil2cpp.so` is the expected object rather than relying solely on a name substring?
- Are relocation types restricted to the expected AArch64 relocation class before the slot is updated?
- Is the previous pointer recorded atomically or protected against concurrent calls while the GOT slot is being changed?
- Is a failed permission-restoration call detected and reported?
- Is the fallback permission assumption safe for every mapping that can reach the helper?
- Does the metadata helper validate the full APK entry identity, wrapper header, lengths, and any certificate binding before supplying data?
- Are malformed, truncated, oversized, or duplicate metadata entries rejected safely?
- Are the `openat` and `fopen` wrappers consistent with the `open` wrapper and with the intended metadata path?
- Are errors returned to IL2CPP in a way that fails closed without corrupting runtime state?

These are review questions, not findings. A vulnerability requires a reproducible failure, a realistic attacker-controlled input or precondition, and a demonstrated security impact.

### 70.4 Current vulnerability conclusion

No vulnerability has been confirmed. The code shows a deliberate file-opening interception and metadata-delivery design. GOT modification, `mprotect`, and metadata wrapping are not vulnerabilities by themselves. Potential robustness concerns—particularly fallback permission handling and unchecked restoration status—remain unproven and should not be reported as exploitable issues without runtime evidence and impact analysis.

## 71. Latest Reproducible Commands, Evidence Ledger, and Change Log

### 71.1 Read-only commands used for the latest static review

The following commands inspect the extracted library. They do not modify the APK or its native libraries.

```powershell
$gmw = 'C:\Users\Admin\Desktop\gilla\lib\arm64-v8a\libgmw.so'
$readelf = "$env:LOCALAPPDATA\Android\Sdk\ndk\r30\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-readelf.exe"
$objdump = Join-Path (Split-Path $readelf -Parent) 'llvm-objdump.exe'

# Verify artifact identity and sections
Get-Item $gmw | Select-Object FullName,Length
Get-FileHash $gmw -Algorithm SHA256
& $readelf -h $gmw
& $readelf -S --wide $gmw

# Review dynamic metadata, relocations, and program headers
& $readelf -d $gmw
& $readelf -rW $gmw
& $readelf -l $gmw

# Review the GMW initializer, callback, and pointer-update helper
& $objdump -d --start-address=0x4eb8 --stop-address=0x4f3c $gmw
& $objdump -d --start-address=0x4f3c --stop-address=0x516c $gmw
& $objdump -d --start-address=0x516c --stop-address=0x5438 $gmw

# Review the open wrapper and cache helper
& $objdump -d --start-address=0x5438 --stop-address=0x55f4 $gmw
& $objdump -d --start-address=0x63d0 --stop-address=0x6470 $gmw

# Review printable constants
& $readelf -p .rodata $gmw
```

The local NDK directory can differ from the example. Use the exact path returned by `Get-ChildItem` if the NDK was extracted to a different location. The virtual addresses shown above are specific to the examined `libgmw.so` hash and must not be reused for another build without verification.

### 71.2 Latest evidence ledger

| ID | Observation | Source | Confidence | Limitation |
|---|---|---|---|---|
| GMW-INS-01 | `.init_array` is 8 bytes and its relocated target is `0x4eb8`. | `readelf -d`, `.rela.dyn`, disassembly | High | Static initialization entry; runtime execution not observed. |
| GMW-INS-02 | Initializer resolves `open`, `openat`, and `fopen` with `dlsym(RTLD_NEXT, ...)`. | Instructions at `0x4eb8`–`0x4f24`; `.rodata` strings | High | Returned pointers were not observed in a live process. |
| GMW-INS-03 | Initializer calls `dl_iterate_phdr` with callback `0x4f3c`. | Instructions at `0x4f2c`–`0x4f38` | High | Runtime callback invocation not captured. |
| GMW-INS-04 | Callback searches for `libil2cpp.so`. | Instructions at `0x4f78`–`0x4f8c` and `.rodata` | High | Search uses a name substring; full identity validation is unknown. |
| GMW-INS-05 | Callback parses ELF program/dynamic/relocation data. | Instructions at `0x4fc0` onward and helper `0x516c` | High | Malformed-input bounds validation not fully assessed. |
| GMW-INS-06 | Relocation helper selects `open`, `openat`, and `fopen`. | String comparisons and calls in `0x516c`–`0x5268` | High | Other relocation candidates and all edge cases not exhaustively tested. |
| GMW-INS-07 | Replacement addresses are `0x5438`, `0x55f4`, and `0x57c0`. | Callback call arguments | High | Only the `open` replacement was disassembled in this stage. |
| GMW-INS-08 | Update helper captures an original slot value when an output pointer is supplied and empty. | Instructions at `0x52b8`–`0x52c8` | High | Concurrency and atomicity not assessed. |
| GMW-INS-09 | Helper reads `/proc/self/maps` and parses region boundaries/permissions. | Instructions at `0x52d8`–`0x5398`; `.rodata` | High | Runtime map content not captured. |
| GMW-INS-10 | Helper requests temporary write permission with `mprotect` when needed. | Instructions at `0x53b4`–`0x53f8` | High | Actual call results not observed in a running process. |
| GMW-INS-11 | Permission restoration is attempted after the pointer write. | Second `mprotect` call at `0x53f8` | High | Return value is not checked in the shown excerpt. |
| GMW-INS-12 | `open` wrapper checks for a path suffix `global-metadata.dat`. | Instructions at `0x5518`–`0x5578` | High | It is a suffix check; helper validation remains unknown. |
| GMW-INS-13 | Special `open` path applies to `O_RDONLY` access mode. | Instructions at `0x5590`–`0x5598` | High | Other flags and varargs paths require complete regression review. |
| GMW-INS-14 | Special request is sent to helper `0x58ac`; negative result maps to `EACCES`. | Instructions at `0x55d4`–`0x55ec` | High | Helper `0x58ac` not reviewed here. |
| GMW-INS-15 | Cache helper uses `CTR_EL0`, `DC CVAU`, `IC IVAU`, `DSB`, and `ISB`. | Instructions at `0x63d0`–`0x6460` | High | Generic helper; exact necessity for a GOT data pointer is not established. |

### 71.3 Change log — December 23, 2026

This update adds the following instruction-level findings:

- Reconstructed the GMW initializer at `0x4eb8` and identified its three `RTLD_NEXT` symbol lookups.
- Identified the `dl_iterate_phdr` callback at `0x4f3c` and its `libil2cpp.so` module-name filter.
- Reconstructed the relocation scan that selects `open`, `openat`, and `fopen` and passes the corresponding slots to the update helper.
- Identified the update helper at `0x5288`, its optional preservation of the original pointer, `/proc/self/maps` parsing, `mprotect` permission handling, and pointer write.
- Recorded that the helper attempts to restore prior permissions but does not visibly check the restoration call's return value in the inspected excerpt.
- Reconstructed the `open` wrapper at `0x5438`, including its suffix comparison for `global-metadata.dat`, read-only access-mode condition, special helper call, and `EACCES` error mapping.
- Identified the cache-maintenance routine at `0x63d0` and its ARM64 cache-coherency instructions.
- Updated the earlier string-only GOT-hook assessment with instruction-level evidence, while preserving the distinction between static code presence and runtime execution.

### 71.4 Updated overall conclusion

The new disassembly materially improves confidence in the architectural interpretation of `libgmw.so`: it is not merely a library containing metadata-related log strings. It includes an initializer that resolves selected file-opening functions, enumerates loaded ELF objects, searches for `libil2cpp.so`, scans its dynamic relocation data for selected symbols, and routes those relocation slots through a memory-permission-aware pointer-update helper. The `open` replacement has a specific read-only path for filenames ending in `global-metadata.dat` and forwards that request to a dedicated internal helper.

The exact implementation of the metadata-serving helper at `0x58ac`, the corresponding `openat` and `fopen` wrappers, the wrapper/certificate format, and the cryptographic transformation remain unknown. No exploitability or compromise has been demonstrated. This remains a preliminary static review, not a complete security audit.

## 72. GillaMetaWrap Metadata Pipeline: Wrappers, APK Resolution, Container Validation, and Cryptography

**Update date:** December 23, 2026 (Montevideo local date)  
**Artifact:** `lib/arm64-v8a/libgmw.so`  
**SHA-256:** `732A9096BE1675A3B9A1F63721475F2D6A030C6F72FCEEE976E0ACD3596ABC9C`  
**Evidence type:** Static ARM64 disassembly, ELF data, and strings supplied during this review. Runtime execution was not instrumented.

> **Supersession note.** This section extends and updates Sections 65–71. In particular, the earlier statements that the `openat`/`fopen` wrappers and metadata helper were still unreviewed, and that the cryptographic construction was unknown, are historical snapshots and are superseded by the evidence below. They should not be read as the current assessment.

### 72.1 Updated high-level control-flow model

The reviewed code supports the following static control-flow model:

```text
libgmw.so initializer (0x4eb8)
    ├── resolves original open / openat / fopen with dlsym(RTLD_NEXT, ...)
    └── enumerates loaded ELF objects with dl_iterate_phdr
          └── selects libil2cpp.so and scans dynamic relocations
                └── routes matching GOT slots to GMW replacements

IL2CPP file request
    ├── open   replacement (0x5438)
    ├── openat replacement (0x55f4)
    └── fopen  replacement (0x57c0)
          └── special-case read-only global-metadata.dat request
                └── APK metadata helper (0x58ac)
                      ├── resolves/locates base.apk
                      ├── reads the embedded metadata ZIP entry
                      ├── validates GMW1 container structure
                      ├── derives processing material
                      ├── authenticates and decrypts data blocks
                      └── writes the resulting bytes to a memfd
                            └── returns a seeked descriptor to the caller
```

This is a static model of the observed call graph. It does not prove that every branch succeeds on a live headset or that all calls occur in every application session.

### 72.2 File-opening replacements

The three replacements are present at the following virtual addresses in this exact `libgmw.so` build:

| Function | Address | Observed special-case behavior | Ordinary path |
|---|---:|---|---|
| `open` | `0x5438` | Recognizes a path suffix of `global-metadata.dat` together with read-only access; routes the special request to the metadata helper. A negative helper result is translated to `EACCES`. | Delegates through the saved original `open` pointer. |
| `openat` | `0x55f4` | Performs a corresponding metadata-path/read-only check and invokes the metadata helper for the special case. | Delegates through the saved original `openat` pointer. |
| `fopen` | `0x57c0` | Checks the metadata suffix and whether the mode begins with `r`; obtains the special descriptor from the helper and wraps it with `fdopen(..., "rb")`. | Delegates through the saved original `fopen` pointer. |

For the `fopen` special path, the reviewed instructions close the descriptor if `fdopen` fails and set an access-denied error. The use of `fdopen` with mode `rb` is directly visible; the complete behavioral implications for every possible mode string have not been tested.

The `openat` special branch should be described only as observed argument handling and delegation. No conclusion about a path-traversal flaw, directory-descriptor confusion, or exploitable `dirfd` behavior is justified without a focused proof of the full call contract and a reproducible impact.

**Assessment:** all three wrapper bodies have now been reviewed at a static level. The ordinary pass-through behavior and special metadata branch are distinguishable in the disassembly. This does not establish that GOT interception succeeds in a running process; that remains a runtime question.

### 72.3 APK path resolution

The resolver used by the metadata-loading path combines multiple candidate sources rather than relying on a single hard-coded installation directory.

Observed behavior in the reviewed resolver/caller sequence includes:

- A module-path candidate obtained through loader/module information (`dladdr` in the surrounding path-resolution flow).
- Handling for path layouts containing the APK-internal separator `.apk!/` and layouts containing `/lib/`.
- A cached candidate path, when available.
- A fallback that reads `/proc/self/cmdline`, derives a process-related marker, and scans `/proc/self/maps` for a matching mapping whose pathname ends in `/base.apk`.
- `stat` checks that require the selected candidate to be a regular file (`st_mode & 0xf000 == 0x8000`).
- Bounded copying into a caller-provided destination buffer; invalid or unavailable candidates return an error.

The helper at `0x4ae4` performs path-shape recognition and bounded prefix/candidate handling. The surrounding resolver at `0x4c0c` coordinates candidate discovery and fallback. The evidence supports a strategy for finding the installed `base.apk`; it does not prove the authenticity of the APK. A pathname and a successful `stat` establish location and file type, not signer identity or content integrity.

### 72.4 Embedded ZIP-entry reader

The metadata helper reads the metadata entry from the APK itself. The ZIP parser at `0x4628` contains checks for the conventional ZIP structures:

| Structure | Signature | Purpose in the parser |
|---|---|---|
| End of Central Directory (EOCD) | `PK\x05\x06` | Locates the central-directory metadata. |
| Central Directory File Header | `PK\x01\x02` | Searches entries and obtains the target entry's metadata. |
| Local File Header | `PK\x03\x04` | Locates and validates the entry data region. |

The target path is `assets/bin/Data/Managed/Metadata/global-metadata.dat`. The parser checks the expected entry name and verifies offsets/lengths before the content is read. The reader callback at `0x5cb8` uses `pread` in a loop, retries on `EINTR`, and treats short reads/end-of-file or other read errors as failure.

The parser appears intentionally narrow. The supplied disassembly is not enough to claim comprehensive support for every ZIP feature, compression method, ZIP64 layout, or encrypted-entry form. Those cases remain untested and should be listed as compatibility questions rather than vulnerabilities.

### 72.5 `GMW1` container validation

The function at `0x4238` validates the wrapped metadata buffer before passing blocks to the processing routine.

Observed checks include:

1. Minimum input length of `0x44` bytes.
2. Magic value `GMW1` (`0x31574d47` when interpreted as a little-endian 32-bit integer).
3. Version field equal to `1`.
4. Header fields describing the data and block layout.
5. A block-count calculation consistent with ceiling division, `(N + B - 1) / B`.
6. An exact overall-size relation of the form `0x44 + N + 16*C`, where `N` is the encrypted-data length and `C` is the expected block count.
7. Per-block processing that includes a 16-byte authentication tag.

The function returns distinct nonzero status codes for several invalid-header, invalid-length, and processing cases. The presence of structured validation is confirmed; the full external format specification and all producer-side field meanings are not available.

### 72.6 Cryptographic primitives and construction

The instruction-level evidence now identifies several primitives with materially higher confidence than the earlier string-only review.

| Routine / address | Assessment | Evidence and limits |
|---|---|---|
| `0x3010` | SHA-256 | Contains the standard SHA-256 initial state, round constants/word operations, block processing, padding, big-endian bit-length encoding, and 32-byte digest output. |
| `0x35e4` | HMAC-SHA256-style routine | Uses the `0x36` and `0x5c` inner/outer pad pattern and calls the SHA-256 implementation. This is strong evidence for HMAC-SHA256. |
| `0x3528` | HKDF-style SHA-256 expansion pattern | Uses the HMAC-like routine, a 32-byte output, the context label `GillaMetaWrap v1`, and a trailing `0x01` consistent with a single-block expand step. The complete Extract/salt/input relationship has not been fully traced, so full HKDF conformance is not claimed. |
| `0x3f50` | ChaCha20 block function | Initializes the state with the `expand 32-byte k` constants and performs the 20-round (10 double-round) quarter-round sequence before serializing the block. |
| `0x44c8` and callers | Poly1305 | Uses the five 26-bit-limb representation, clamped `r` handling, multiply-accumulate operations, modular reduction, and 16-byte tag finalization. |
| `0x3750` | ChaCha20-Poly1305-compatible authenticated-decryption flow | Uses a ChaCha block with counter zero to derive the one-time Poly1305 key, processes subsequent stream blocks beginning at counter one, authenticates two segments with padding/length encoding, checks a 16-byte tag, and decrypts only after a successful tag check. Exact RFC 8439 byte-for-byte conformance has not been independently tested. |

The code therefore supports a strong conclusion that GMW uses a ChaCha20-Poly1305-compatible AEAD construction for the metadata blocks, combined with SHA-256-based key-derivation logic. The precise derivation inputs and exact format-level binding remain partially unresolved.

The observed tag comparison processes the 16-byte result as a whole before taking the success/failure branch. This is not enough by itself to certify a constant-time implementation across all compiler/runtime conditions. No timing test was performed.

The two labels have distinct, executable uses. At `0x5f90`, the context-preparation routine passes `GillaMetaWrap cert-bind v1` (26 bytes) to `0x3528`. Separately, the GMW1 block-processing path at `0x4334` passes `GillaMetaWrap v1` (16 bytes) to the same derivation helper. The former is now confirmed to participate in a derivation whose HMAC key is the SHA-256 digest written by the APK signing-block inspection path. This establishes binding to selected APK signing-block data; it does not, by itself, establish conventional X.509 certificate pinning or complete APK signature verification.

### 72.7 Metadata output and on-disk comparison

The helper at `0x58ac` obtains the embedded ZIP entry, validates/decodes the wrapped content, and places the processed result into an anonymous memory-backed file descriptor using the `memfd_create` syscall path.

Observed output sequence:

1. Create a memory-backed descriptor.
2. Write the processed metadata, handling partial writes in a loop.
3. Treat failed/non-progressing writes as an error.
4. Release the input buffer after processing.
5. Verify that the number of bytes written matches the expected output length.
6. Seek the descriptor back to offset zero.
7. Return the descriptor for the wrapper to provide to the caller (or convert it to a `FILE *` in the `fopen` path).

The helper also checks the size of an on-disk `global-metadata.dat` copy against the embedded APK entry size. The reviewed comparison is a size comparison; it is **not** a content hash or byte-for-byte integrity check. A size mismatch is logged and the disk copy is ignored, while the metadata path continues to use the embedded APK entry. Equal sizes must not be described as proof that the two files contain identical bytes.

### 72.8 APK signing-block inspection: what is and is not established

The path involving `0x5fd8` examines the APK signing-block area. The disassembly includes recognition of the `APK Sig Block 42` magic and identifiers corresponding to APK Signature Scheme v2 (`0x7109871a`) and v3 (`0xf05368c0`). It also uses the SHA-256 routine on data associated with the block.

This establishes that the code inspects APK signing-block structure and computes a digest over selected data. It does **not**, from the reviewed excerpts alone, establish all of the following:

- successful verification of the complete APK v2/v3 signature chain;
- validation of the signer certificate against a trusted certificate or pin;
- validation that the signing certificate is the expected GILLA certificate;
- binding of the certificate digest into the metadata key derivation;
- correct handling of multiple signers, rotation, stripping, or malformed signing blocks.

The relationship between the signing-block digest and `GillaMetaWrap cert-bind v1` is now established by the call sequence: `0x5fd8` writes a 32-byte SHA-256 digest into the local buffer supplied by `0x6360`; `0x5d50` then passes that digest, a separate 32-byte interpreter-generated context, and the 26-byte `GillaMetaWrap cert-bind v1` label to `0x3528`. The helper performs the corresponding two HMAC-SHA256 operations. This proves that selected signing-block data influences the derived 32-byte context. It still does not prove that the implementation verifies the complete APK v2/v3 signature or pins a particular X.509 certificate identity.

### 72.9 Updated evidence ledger and confidence

| ID | Current statement | Evidence class | Confidence / limitation |
|---|---|---|---|
| GMW-PIPE-01 | `open`, `openat`, and `fopen` replacements are present and contain a metadata-specific branch. | Direct disassembly | High for static code presence; runtime execution not observed. |
| GMW-PIPE-02 | Each special branch recognizes `global-metadata.dat` with a read-oriented access condition. | Direct disassembly | High; the three APIs use different argument conventions. |
| GMW-PIPE-03 | The metadata helper locates `base.apk` through module/path candidates and a `/proc` fallback. | Call graph and disassembly | High for the resolver strategy; runtime path success not observed. |
| GMW-PIPE-04 | The APK ZIP parser searches for the expected metadata entry and bounds-checks its structural offsets/lengths. | Direct disassembly | High for observed checks; ZIP feature coverage is incomplete. |
| GMW-PIPE-05 | The reader uses `pread`, retries `EINTR`, and rejects failed/short reads. | Direct disassembly | High. |
| GMW-PIPE-06 | The wrapper header is `GMW1`, version 1, with a `0x44`-byte base header and 16-byte per-block tags. | Direct disassembly | High for these structural checks; external format specification unavailable. |
| GMW-PIPE-07 | SHA-256 is implemented. | Instruction-level implementation evidence | High. |
| GMW-PIPE-08 | HMAC-SHA256 is strongly indicated by the inner/outer pad construction. | Instruction-level implementation evidence | High. |
| GMW-PIPE-09 | The key expansion follows an HKDF-style HMAC-SHA256 pattern. | Instruction-level implementation evidence | Strong; full Extract/salt/input semantics not fully traced. |
| GMW-PIPE-10 | ChaCha20 and Poly1305 primitives are implemented. | Instruction-level implementation evidence | High. |
| GMW-PIPE-11 | The block processor follows a ChaCha20-Poly1305-compatible authenticate-then-decrypt flow. | Caller/callee instruction evidence | High for compatibility; exact RFC 8439 conformance not independently verified. |
| GMW-PIPE-12 | The processed output is delivered through a `memfd` descriptor. | Syscall and write/seek flow | High for static code presence; runtime success not observed. |
| GMW-PIPE-13 | The on-disk metadata comparison checks file size, not file content. | Direct disassembly | High for the reviewed comparison. |
| GMW-PIPE-14 | The APK signing-block parser recognizes v2/v3 identifiers and hashes selected data. | Direct disassembly and constants | High for inspection/hash behavior; certificate verification/pinning not established. |
| GMW-PIPE-15 | `GillaMetaWrap cert-bind v1` is passed by executable code to `0x3528`; the signing-block SHA-256 digest and a separate 32-byte interpreter-generated context feed the HMAC-based derivation. | Direct call-site and callee disassembly | High for data flow and label use; complete APK signature verification and X.509 pinning are not established. |
| GMW-PIPE-16 | An exploitable vulnerability exists in GMW. | No reproducible evidence | Not established. |
| GMW-PIPE-17 | `0x5d50` interprets a bytecode-like instruction stream using operation/type tables, a six-entry pool of 32-byte constants, and two 256-byte lookup tables. | Direct disassembly and `.rodata` layout | High for indirect lookup machinery and table dimensions; full bytecode semantics and runtime-selected entries are not fully decoded. |
| GMW-PIPE-18 | The 32-byte entry at `0x11e4` is reachable through a signed-relative-offset lookup table at `0x12a4`. | Direct disassembly of `0x5f28–0x5f34` and `.rodata` bytes | High for indirect address calculation; this is not evidence that the constant is a standalone encryption key. |

### 72.10 Updated open questions

The earlier wrapper/helper review items and the principal `cert-bind` data flow are now substantially answered at the static-code level. The remaining questions are narrower:

1. Which exact signing-block pair/value byte range is hashed in each accepted v2/v3 layout, and how are multiple signer records handled?
2. Does the signing-block digest correspond to a certificate identity, a broader signer-record structure, or another signed payload? The current evidence establishes selected signing-block data, not a specific X.509 fingerprint.
3. Does the implementation verify the complete APK v2/v3 signature and signer certificate, or does it only parse and hash selected signing-block data?
4. What is the complete instruction grammar and semantic meaning of the bytecode-like stream interpreted by `0x5d50`, including which constant-pool entries are selected for this artifact?
5. Does the implementation exactly conform to RFC 8439 ChaCha20-Poly1305, including all nonce, counter, padding, and length conventions?
6. What compressed/uncompressed ZIP entry forms and APK variants are accepted by the parser?
7. Do the resolver, GOT updates, permission transitions, and memory-backed output behave as expected on each supported Quest/Android build?
8. Are cryptographic or parser failures consistently fail-closed, and are all allocated resources released on every error path?

These questions are not vulnerability findings. They define the remaining evidence required to make stronger compatibility, integrity, or robustness claims.

### 72.11 Updated defensive assessment

The updated static evidence supports the following architectural description:

- GMW intercepts selected IL2CPP file-opening imports through dynamic relocation/GOT handling.
- The replacements special-case read-only access to `global-metadata.dat`.
- The helper locates the installed APK, reads the embedded metadata ZIP entry, validates a custom `GMW1` container, and processes authenticated blocks.
- The cryptographic implementation contains SHA-256, HMAC-SHA256-style key processing, ChaCha20, and Poly1305 components.
- The processed metadata is exposed through a memory-backed file descriptor rather than by simply returning the on-disk metadata copy.
- The APK signing-block inspection computes a SHA-256 digest over selected signing-block data and that digest feeds the `GillaMetaWrap cert-bind v1` HMAC/HKDF-style derivation. Complete APK signature verification and pinning of a specific X.509 certificate identity have not been demonstrated from the reviewed code.

**Current security conclusion:** no exploitable vulnerability has been confirmed. File-opening interception, custom metadata wrapping, authenticated decryption, APK-signing-block parsing, and `memfd` delivery are implementation features, not vulnerabilities by themselves. A defensible vulnerability report would still require a reproducible defect, a realistic attacker-controlled precondition, and a demonstrated security impact.

### 72.12 Reproducible read-only disassembly commands

The following commands reproduce the principal address ranges discussed in this addendum. They assume the same `libgmw.so` build identified by the SHA-256 above.

```powershell
$gmw = 'C:\Users\Admin\Desktop\gilla\lib\arm64-v8a\libgmw.so'
$objdump = 'C:\Android\ndk\android-ndk-r30\toolchains\llvm\prebuilt\windows-x86_64\bin\llvm-objdump.exe'

# File-opening replacements
& $objdump -d --start-address=0x5438 --stop-address=0x55f4 $gmw  # open
& $objdump -d --start-address=0x55f4 --stop-address=0x57c0 $gmw  # openat
& $objdump -d --start-address=0x57c0 --stop-address=0x58ac $gmw  # fopen

# APK path resolution and embedded ZIP reader
& $objdump -d --start-address=0x4ae4 --stop-address=0x4c0c $gmw
& $objdump -d --start-address=0x4c0c --stop-address=0x4eb8 $gmw
& $objdump -d --start-address=0x4628 --stop-address=0x4ae4 $gmw
& $objdump -d --start-address=0x5cb8 --stop-address=0x5d50 $gmw

# Metadata transformation, validation, and processing
& $objdump -d --start-address=0x3010 --stop-address=0x3528 $gmw
& $objdump -d --start-address=0x3528 --stop-address=0x3750 $gmw
& $objdump -d --start-address=0x3750 --stop-address=0x4238 $gmw
& $objdump -d --start-address=0x4238 --stop-address=0x4628 $gmw
& $objdump -d --start-address=0x5d50 --stop-address=0x6360 $gmw

# APK signing-block inspection and metadata helper
& $objdump -d --start-address=0x5fd8 --stop-address=0x63d0 $gmw
& $objdump -d --start-address=0x58ac --stop-address=0x5cb8 $gmw
```

The addresses are virtual addresses in this specific artifact, not portable offsets. Confirm the library hash before reusing them against another APK/build. These commands only disassemble the local file; they do not modify it or the APK.

### 72.13 Change log — December 23, 2026

- Completed static review of the `openat` replacement at `0x55f4` and `fopen` replacement at `0x57c0` in addition to the previously reviewed `open` replacement.
- Reconstructed the APK path-resolution strategy, including module-path patterns, cached candidates, `/proc/self/cmdline`, `/proc/self/maps`, and regular-file checks.
- Reviewed the embedded ZIP-entry parser and the `pread` reader's error/short-read behavior.
- Reconstructed the main `GMW1` header, version, length, block-count, and per-block tag checks.
- Identified SHA-256, HMAC-SHA256-style processing, an HKDF-style SHA-256 expansion pattern, ChaCha20, Poly1305, and an authenticate-before-decrypt block flow.
- Documented `memfd`-based output and clarified that the on-disk copy comparison checks file size rather than content equality.
- Reviewed APK signing-block inspection and distinguished recognition/hash behavior from proven certificate verification or certificate pinning.
- Replaced the previous “cryptographic algorithm unknown” status with qualified, instruction-level findings.
- Kept the overall security conclusion unchanged: no exploitable vulnerability has been demonstrated.

## 73. GillaMetaWrap Context Interpreter, Constant Pool, and APK Signing-Block Binding

**Update date:** December 23, 2026 (Montevideo local date)  
**Artifact:** `lib/arm64-v8a/libgmw.so`  
**SHA-256:** `732A9096BE1675A3B9A1F63721475F2D6A030C6F72FCEEE976E0ACD3596ABC9C`  
**Evidence type:** Additional ARM64 disassembly and `.rodata` output supplied during the static review. No runtime instrumentation was performed.

> **Supersession note.** This section refines Section 72. In particular, it supersedes the earlier uncertainty about whether `GillaMetaWrap cert-bind v1` is referenced by executable code and whether the APK signing-block digest reaches the derivation routine. Both relationships are visible in the reviewed call sequence. It does not upgrade the evidence to proof of full APK signature verification or conventional X.509 certificate pinning.

### 73.1 `0x5d50`: table-driven context interpreter

The routine at `0x5d50` is not a simple copy operation. Its disassembly shows a loop over a compact, four-byte-record instruction stream and dispatches operations using several tables in `.rodata`.

The routine establishes pointers to the following data regions:

| Address | Role supported by the instructions | Evidence / limitation |
|---|---|---|
| `0x13bc` | Base of the instruction/data stream interpreted by the loop | The routine loads this address into `x9` and reads records at `x9 + offset`; the offset advances by four bytes. |
| `0x0d40` | Small lookup table used while decoding record fields | Indexed byte loads occur at `0x5de8` and related instructions. |
| `0x12bc` | Operation/type classification table | Indexed at `0x5e14`; the returned value controls dispatch among operation families. |
| `0x12a4` | Signed-relative-offset table for constant-pool selection | The operation path at `0x5f28–0x5f34` uses a signed 32-bit entry and a byte index. |
| `0x1cc4` | 256-byte lookup table | Byte-indexed lookup at `0x5eb4`. |
| `0x1dc4` | Second 256-byte lookup table | Byte-indexed lookup at `0x5f00`. |

The loop advances its record offset by four bytes (`0x5dcc`) and has a bound check around `0x905` (`0x5dd0–0x5dd4`). The code dispatches among operations that include bytewise XOR, bit rotations, indexed lookup, and copying values between working buffers. This is sufficient to describe it as a table-driven, bytecode-like interpreter. The complete instruction grammar and the meaning of every record have not yet been decoded; no more specific virtual-machine or cryptographic-algorithm label is assigned.

### 73.2 Six-entry pool of 32-byte constants

The `.rodata` region from `0x11e4` through `0x12a3` is 192 bytes long and is organized as six consecutive 32-byte entries:

| Entry index | Address | Length |
|---:|---:|---:|
| 0 | `0x11e4` | 32 bytes |
| 1 | `0x1204` | 32 bytes |
| 2 | `0x1224` | 32 bytes |
| 3 | `0x1244` | 32 bytes |
| 4 | `0x1264` | 32 bytes |
| 5 | `0x1284` | 32 bytes |

The six signed 32-bit relative offsets at `0x12a4` are:

```text
-0xC0, -0xA0, -0x80, -0x60, -0x40, -0x20
```

They are resolved relative to the table base `0x12a4`, giving the six addresses above. The indirect lookup is visible in these instructions:

```asm
5f28: ldrsw x1, [x13, w1, uxtw #2]
5f30: add   x1, x13, x1
5f34: ldrb  w1, [x1, x2]
```

Here `x13` points to `0x12a4`; the signed table entry selects a 32-byte region, and the subsequent byte index selects a byte within that region. Consequently, the entry at `0x11e4` is reachable through executable lookup logic even though a simple search for a literal `ADR` reference to `0x11e4` finds no direct reference.

**Interpretation limit:** the constant pool is demonstrably part of the interpreter's indirect data-access mechanism. The current evidence does not justify calling any one 32-byte entry a standalone encryption key, certificate fingerprint, or hash. Which entries are selected by the embedded instruction stream, and how each selected value contributes to the final context, remain subjects for further static decoding.

### 73.3 Two 256-byte lookup tables

The regions beginning at `0x1cc4` and `0x1dc4` are each 256 bytes in the supplied `.rodata` layout. The interpreter accesses them with byte-sized indices:

```asm
5eb0: ldrb w1, [x14, w1, uxtw]
5eb4: ldrb w1, [x15, x1]
...
5efc: ldrb w1, [x14, w1, uxtw]
5f00: ldrb w1, [x16, x1]
```

This supports describing them as byte lookup/substitution tables used by different interpreter operations. Their exact mathematical properties (for example, whether either is a permutation, inverse pair, or cryptographic S-box) have not been established and should not be inferred from their size or use alone.

### 73.4 Confirmed `cert-bind` derivation data flow

The previous section left open whether the string `GillaMetaWrap cert-bind v1` was used by executable code. The newly reviewed call site resolves that question.

The relevant sequence in `0x5d50` is:

```asm
5f74: mov  x0, sp
5f78: bl   0x6360
...
5f90: adr  x4, 0x11c9
5f94: add  x0, sp, #0x20
5f98: add  x2, sp, #0x0
5f9c: mov  w1, #0x20
5fa0: mov  w3, #0x20
5fa4: mov  w5, #0x1a
5fa8: mov  x6, x19
5fac: bl   0x3528
```

The address `0x11c9` points to the beginning of `GillaMetaWrap cert-bind v1`; the supplied length `0x1a` is 26 bytes. Before this call, `0x6360` resolves the APK path and calls `0x5fd8`. The latter calculates a SHA-256 digest over selected data in the APK signing-block structure and writes the 32-byte digest into the buffer supplied by `0x6360` (the local buffer at `sp` in this caller).

The arguments to `0x3528` therefore include:

- a 32-byte interpreter-generated working value at `sp + 0x20`;
- the 32-byte digest written by the signing-block inspection path at `sp`;
- the 26-byte label `GillaMetaWrap cert-bind v1`;
- a caller-provided 32-byte output destination (`x6`).

The implementation at `0x3528` invokes the HMAC-SHA256-style primitive twice. The call/argument flow is consistent with:

1. **Extract-like step:** HMAC-SHA256 with the signing-block digest as the HMAC key (salt) and the interpreter-generated 32-byte value as the message (input key material), producing a 32-byte intermediate value.
2. **Expand-like step:** HMAC-SHA256 keyed by that intermediate value over the 26-byte label followed by the single byte `0x01`, producing a 32-byte output.

This is a concrete HKDF-SHA256 single-block Extract/Expand pattern. It establishes that selected APK signing-block data influences the derived 32-byte context. The evidence is stronger and more specific than the prior string-only observation.

A separate call in the GMW1 block-processing function at `0x4334` passes the label `GillaMetaWrap v1` (16 bytes) to `0x3528`. The two labels therefore serve distinct contexts in the observed code paths; they should not be conflated.

### 73.5 What the signing-block binding does—and does not—prove

**Established by the reviewed instructions:**

- `0x5fd8` parses the APK signing-block area, recognizes the `APK Sig Block 42` magic, and looks for v2/v3 scheme identifiers.
- The function hashes selected data associated with a signing-block entry using the SHA-256 routine at `0x3010`.
- The resulting 32-byte digest is passed into the `GillaMetaWrap cert-bind v1` derivation path.
- That derivation produces a 32-byte context used by the subsequent metadata-processing path.

**Not established by these excerpts:**

- verification of the complete APK v2/v3 signature and all signed content;
- verification of the signer certificate chain or certificate identity against an independently trusted value;
- that the digest is specifically the SHA-256 fingerprint of an X.509 certificate (the code hashes selected signing-block data; the exact semantic content and byte range require further tracing);
- handling of every multiple-signer, certificate-rotation, stripping, malformed-block, or alternate-APK case;
- conventional certificate pinning in the usual sense.

The most accurate current description is **cryptographic derivation bound to selected APK signing-block data**, not “confirmed certificate pinning.”

### 73.6 Updated findings and confidence

| ID | Updated statement | Evidence class | Confidence / limitation |
|---|---|---|---|
| GMW-CTX-01 | `0x5d50` interprets a four-byte-record bytecode-like stream using operation/type tables. | Direct disassembly | High for interpreter structure; complete instruction grammar not decoded. |
| GMW-CTX-02 | The interpreter has indexed access to six consecutive 32-byte constants at `0x11e4–0x12a3`. | `.rodata` plus indirect load instructions | High for pool layout and access path; per-entry runtime use is not fully traced. |
| GMW-CTX-03 | The interpreter uses byte-indexed lookup tables at `0x1cc4` and `0x1dc4`. | Direct disassembly and `.rodata` boundaries | High for lookup use and dimensions; mathematical properties unknown. |
| GMW-CTX-04 | The SHA-256 digest produced by the APK signing-block inspection is passed into the `cert-bind` HMAC-based derivation. | Cross-function call/argument tracing | High. The exact semantic identity of the hashed signing-block bytes remains open. |
| GMW-CTX-05 | `GillaMetaWrap cert-bind v1` is an executable derivation label, not merely an unused string. | Direct reference at `0x5f90` | High. This does not establish conventional X.509 pinning. |
| GMW-CTX-06 | The derivation follows HKDF-SHA256 Extract plus one-block Expand structure. | `0x3528` and `0x35e4` argument/data-flow evidence | High for the observed construction; no independent test vectors or RFC test suite were run. |
| GMW-CTX-07 | A second derivation call uses `GillaMetaWrap v1` in the GMW1 processing path. | Direct call site at `0x4334` | High for label use; complete semantics of all second-stage inputs remain documented in Section 72. |

### 73.7 Corrected open questions

The following earlier questions are now resolved at the static data-flow level:

- Whether `GillaMetaWrap cert-bind v1` is referenced by executable code: **yes**, at `0x5f90`.
- Whether the signing-block digest reaches that derivation: **yes**, through the buffer produced by `0x5fd8` and passed by `0x5d50` to `0x3528`.
- Whether the six 32-byte constant entries are reachable through the interpreter: **yes**, by signed-relative-offset lookup through `0x12a4`.

Remaining questions:

1. Which exact signing-block bytes and pair values are hashed for every supported APK v2/v3 layout?
2. Does the hashed value represent a signer record, certificate-related data, or a wider signing-block payload? The current evidence does not identify it as a certificate fingerprint.
3. Does another part of the binary independently verify the complete APK signature and trusted signer identity?
4. What is the full instruction grammar and which of the six constant-pool entries are actually selected by the embedded program?
5. Do the two 256-byte lookup tables have defined algebraic properties or are they general obfuscation/transform tables?
6. Does the implementation pass official RFC 5869 HKDF-SHA256 and RFC 8439 ChaCha20-Poly1305 test vectors? No independent test-vector validation has been run.
7. How does behavior vary across APK signing variants and supported Quest/Android versions?

These are open research questions, not confirmed vulnerabilities.

### 73.8 Reproducible read-only commands

```powershell
# Context interpreter and its call into the signing-block digest / derivation path
& $objdump -d --print-imm-hex --start-address=0x5d50 --stop-address=0x5f78 $gmw

# APK signing-block parser and SHA-256 output path
& $objdump -d --print-imm-hex --start-address=0x5fd8 --stop-address=0x6360 $gmw

# HMAC-SHA256 / HKDF-style helper
& $objdump -d --print-imm-hex --start-address=0x3528 --stop-address=0x3750 $gmw

# Read-only .rodata dump containing the labels, pool, offsets, and lookup tables
& $objdump -s --section=.rodata $gmw
```

These commands only inspect the local ELF file. The virtual addresses are specific to the artifact identified by the SHA-256 above and should not be reused against a different build without verifying its identity.

### 73.9 Change log — December 23, 2026

- Identified `0x5d50` as a table-driven, bytecode-like context interpreter.
- Mapped the six 32-byte constant-pool entries at `0x11e4`, `0x1204`, `0x1224`, `0x1244`, `0x1264`, and `0x1284` through the signed-relative-offset table at `0x12a4`.
- Confirmed indirect access to the constant pool through `0x5f28–0x5f34`, explaining why a simple literal-address search did not find references to `0x11e4`.
- Identified two 256-byte lookup tables at `0x1cc4` and `0x1dc4` used by byte-indexed interpreter operations.
- Confirmed that `GillaMetaWrap cert-bind v1` is passed by executable code at `0x5f90` to `0x3528`.
- Traced the 32-byte SHA-256 digest produced by the APK signing-block inspection path into the HMAC-SHA256 / HKDF-style `cert-bind` derivation.
- Clarified that the proven property is derivation bound to selected signing-block data; full APK signature verification and conventional X.509 certificate pinning remain unproven.
- Kept the overall security conclusion unchanged: no exploitable vulnerability has been demonstrated.
---

## 74. Player movement / VR locomotion — string-scan findings (December 23, 2026)

### 74.1 Scope and method

This section records the results pasted from read-only PowerShell string searches against the local GILLA Unity build. The searches inspected strings in `libil2cpp.so`, `globalgamemanagers`, `level0`, and `sharedassets0.assets`. They did not execute the game, inspect live memory, decode protected metadata, or establish runtime call paths. A Unity API name in `libil2cpp.so` proves that the engine build contains that binding; by itself it does **not** prove that GILLA's player controller calls it.

### 74.2 Relevant Unity movement and physics bindings found in `libil2cpp.so`

The string scan returned the following Unity bindings:

- `UnityEngine.CharacterController::Move_Injected(System.IntPtr,UnityEngine.Vector3&)`
- `UnityEngine.CharacterController::get_velocity_Injected(System.IntPtr,UnityEngine.Vector3&)`
- `UnityEngine.CharacterController::get_isGrounded_Injected(System.IntPtr)`
- CharacterController property bindings for `height`, `radius`, `center`, `stepOffset`, `slopeLimit`, `skinWidth`, and `collisionFlags`.
- `UnityEngine.Rigidbody::AddForce_Injected(...)`
- `UnityEngine.Rigidbody::MovePosition_Injected(...)`
- Rigidbody getters/setters for `position`, `linearVelocity`, `angularVelocity`, `useGravity`, `isKinematic`, `mass`, and collision/constraint settings.
- `UnityEngine.Physics::get_gravity_Injected(UnityEngine.Vector3&)` and `set_gravity_Injected(...)`.
- Several generic 2D Rigidbody bindings as well.

**Interpretation:** the binary includes Unity's CharacterController, Rigidbody, and physics APIs. This is compatible with several possible movement implementations, but does not establish which component GILLA uses for its player, what values it sets, or how it calculates displacement. In particular, the presence of both CharacterController and Rigidbody methods is not evidence that the player uses both.

### 74.3 XR input and tracking bindings found

The scan also returned these Unity XR bindings:

- `UnityEngine.XR.InputDevices::GetDevices_Internal_Injected(...)`
- `UnityEngine.XR.InputDevices::GetDeviceName_Injected(...)`
- `UnityEngine.XR.InputDevices::GetDeviceCharacteristics(...)`
- `UnityEngine.XR.InputDevices::IsDeviceValid(...)`
- `UnityEngine.XR.InputDevices::TryGetFeatureValue_Vector2f_Injected(...)`
- `UnityEngine.XR.InputDevices::TryGetFeatureValue_Vector3f_Injected(...)`
- `UnityEngine.XR.InputDevices::TryGetFeatureValue_Quaternionf_Injected(...)`
- `UnityEngine.XR.InputDevices::TryGetFeatureValue_float_Injected(...)`
- `UnityEngine.XR.InputDevices::TryGetFeatureValue_bool_Injected(...)`
- `UnityEngine.XR.InputDevices::SendHapticImpulse(...)`
- `UnityEngine.XR.InputTracking::GetDeviceIdAtXRNode(...)`

These bindings provide engine-level access to XR device features, including 2D vectors, 3D vectors, rotations, scalar values, Boolean values, device identifiers, and haptic impulses. The generic binding names do not identify which specific controls GILLA reads. The scan did not return conclusive project-specific references to `primary2DAxis`, `secondary2DAxis`, `CommonUsages`, `OVRInput`, `leftHand`, `rightHand`, or a hand-driven locomotion implementation.

### 74.4 Asset string results

The scan of `globalgamemanagers` returned:

- `PlayerRig`
- `Jump` (multiple occurrences)
- `Walkable`
- `Not Walkable`
- `Gilla`

The scan of `sharedassets0.assets` returned GILLA loading/terms assets and the in-game terms text. The terms identify GILLA as a multiplayer VR horror game. These strings are useful asset/name clues, but they do not disclose the movement algorithm, controller type, speed, jump impulse, gravity scale, or collision implementation.

### 74.5 Current movement conclusions

| Question | Current result | Evidence status |
|---|---|---|
| Does the Unity build contain CharacterController movement support? | Yes; `CharacterController.Move_Injected` and related bindings are present. | Confirmed engine binding; player usage unconfirmed. |
| Does the build contain Rigidbody movement/force support? | Yes; `AddForce`, `MovePosition`, and velocity bindings are present. | Confirmed engine binding; player usage unconfirmed. |
| Does the build contain XR controller/device input support? | Yes; XR device feature-value and tracking bindings are present. | Confirmed engine binding; exact GILLA input mapping unconfirmed. |
| Is there a `PlayerRig` asset/name? | Yes, found in `globalgamemanagers`. | Confirmed string; object hierarchy and behavior not inspected. |
| Is there a `Jump` asset/name? | Yes, found multiple times. | Confirmed string; could be an input/action, animation, state, or other asset reference. |
| Are there `Walkable` and `Not Walkable` names? | Yes. | Confirmed strings; exact use is unknown. |
| Does GILLA use arm-based locomotion? | Yes. The developer's public website describes the player's arms as their legs: push off the floor, shove off walls, and swing harder to move faster. | Confirmed as the intended gameplay mechanic by the official website; the exact native/managed implementation is not established by the string scans. |
| Does GILLA use thumbstick walking? | No, according to the developer's public website, which explicitly says there is no walking with a stick. | Official gameplay description; this does not identify every possible use of controller sticks for menus or other actions. |
| What are the player's movement speed, acceleration, gravity, or jump strength? | Unknown. | No player-specific values identified. |

### 74.6 Important limitations and terms reference

The extracted text in `sharedassets0.assets` includes GILLA's terms of service. The returned text explicitly says users may not “decompile, reverse engineer, crack or repackage Gilla, or bypass its security or update checks.” This document records that text as part of the observed APK contents; it is not a legal interpretation. Further investigation should respect the game's terms and applicable law. The findings in this section are limited to the already-observed string output and do not recommend bypassing protections or modifying the game.

### 74.7 Reproducibility — commands used

```powershell
# Unity movement/physics and XR API string names
& $strings -a $lib | Select-String -Pattern '(?i)move|locomotion|charactercontroller|rigidbody|velocity|gravity|jump|sprint|walk|run|teleport|thumbstick|GillaMoveCheck'

# XR device and input API names
& $strings -a $lib | Select-String -Pattern '(?i)Gorilla|Gilla|Player|Locomotion|XRNode|InputDevice|OVRInput|CommonUsages|TrackedPose|leftHand|rightHand|handTransform|headCollider|bodyCollider|velocityHistory|jumpMultiplier|armLength|thumbstick|grip|trigger'

# Candidate asset names from the data directory
Get-ChildItem -File | Where-Object { $_.Name -match '^(globalgamemanagers|resources\.assets|sharedassets.*\.assets|level\d+)$' } | ForEach-Object { Write-Host "`n--- $($_.Name) ---"; & $strings -a $_.FullName | Select-String -Pattern '(?i)player|locomotion|hand|body|move|walk|jump|teleport|gilla|gorilla' | Select-Object -First 40 }
```

The commands are read-only string enumeration. Matches can include generic Unity engine bindings, library/runtime names, unrelated text, and false positives; they are not a substitute for a verified runtime call path.

### 74.8 Change log — December 23, 2026

- Recorded the `CharacterController.Move`, `CharacterController.velocity`, `isGrounded`, Rigidbody, and Physics gravity bindings found in `libil2cpp.so`.
- Recorded Unity XR `InputDevices` and `InputTracking` bindings for reading device features and tracking state.
- Added the `PlayerRig`, `Jump`, `Walkable`, and `Not Walkable` asset strings found in `globalgamemanagers`.
- Added an explicit distinction between generic Unity capabilities and confirmed GILLA player-controller behavior.
- Initially left arm-swing versus thumbstick locomotion unresolved because the binary string scans alone could not establish the control scheme. The official developer website subsequently confirmed arm-based locomotion and no thumbstick walking; see Section 75.
- Player-specific movement values and the actual jump/gravity implementation remain unresolved.
- Documented the terms-of-service restriction present in the APK text and limited this section to the previously collected read-only observations.

## 75. Officially documented player locomotion — arm-based movement (December 24, 2026)

### 75.1 Primary source

The developer's official GILLA website describes the movement system in its “How you move” section:

- “Your arms are your legs.”
- The player moves by pushing off the floor and shoving off walls.
- Swinging harder makes the player go faster.
- The website explicitly says there is no walking with a stick in GILLA.
- The listed play setup is Touch controllers, standing or room-scale; the listed comfort rating is “Intense.”

Source: [GILLA — official website, “How you move”](https://gillavr.com/) (accessed December 24, 2026). The page is published by Content Media LLC, operating as Play Gilla, and identifies GILLA as a Meta Quest Early Access game.

### 75.2 Confirmed gameplay model

The player locomotion is arm-based rather than ordinary thumbstick walking. In the control concept described by the developer, the player's hands interact with the virtual floor and walls to generate movement; stronger arm swings produce greater movement speed. This is a description of the intended gameplay behavior, not a reconstruction of the underlying physics code.

| Mechanic | What is officially documented | What remains unknown |
|---|---|---|
| Floor propulsion | Push off the floor with the arms to move. | Exact contact detection, impulse calculation, friction, and acceleration curve. |
| Wall propulsion | Shove off walls to change or gain movement. | Exact collision response, surface filtering, and momentum transfer. |
| Speed | Swinging harder makes the player move faster. | Maximum speed, acceleration limits, damping, and speed caps. |
| Thumbstick walking | The developer says there is no walking with a stick. | Whether sticks have any non-locomotion use, such as menus or other interactions. |
| Hardware / play posture | Touch controllers; standing or room-scale play. | Exact tracking update rate, controller feature mapping, and comfort-setting implementation. |
| Jump | The APK string scan found the text `Jump` in `globalgamemanagers`. | The public movement description does not specify a separate jump button or jump algorithm; the string alone does not prove one. |

### 75.3 Reconciliation with Section 74

The earlier scans found generic Unity APIs for `CharacterController`, `Rigidbody`, physics, and XR input, plus the asset strings `PlayerRig`, `Jump`, `Walkable`, and `Not Walkable`. Those results remain valid as observations of names and engine bindings, but they do not identify GILLA's runtime movement implementation.

The official website now resolves the high-level gameplay question: GILLA is designed around arm-based propulsion and does not use thumbstick walking. It does **not** reveal whether the implementation uses `CharacterController`, `Rigidbody`, custom transform updates, or a combination. Therefore, do not treat any generic Unity API string as proof of the specific player controller.

The legacy `Horizontal`, `Vertical`, and `Jump` entries found in `globalgamemanagers` are Unity Input Manager configuration strings. They do not override the developer's public statement that there is no thumbstick walking, and they do not establish a VR button map.

### 75.4 Evidence status

- **Confirmed by the developer's public website:** arm-based locomotion; pushing off the floor and walls; stronger swings produce faster movement; no thumbstick walking; Touch controllers; standing or room-scale play.
- **Confirmed only as strings/bindings in the inspected build:** `PlayerRig`, `Jump`, `Walkable`, `Not Walkable`, Unity CharacterController/Rigidbody APIs, and generic XR input APIs.
- **Not established:** movement speed values, acceleration and damping, gravity, jump force, hand-collider geometry, contact solver, network reconciliation, or the exact class/method responsible for locomotion.

### 75.5 Change log — December 24, 2026

- Added the official developer description of GILLA's arm-based locomotion.
- Corrected the earlier “unknown” status for the high-level movement style: arm propulsion is officially documented, and thumbstick walking is explicitly ruled out by the developer.
- Kept the low-level implementation questions open because the public description and generic Unity string scans do not reveal the player controller's algorithm or parameters.
- Clarified that the `Jump` and `Horizontal`/`Vertical` strings are not proof of a VR jump binding or thumbstick locomotion.

## 76. GILLA script registry, XR metadata, and network prefab catalogue (December 24, 2026)

### 76.1 Scope and evidence sources

This section records the read-only outputs supplied from PowerShell while inspecting the local Unity data directory. The observations include `gilla-objects.json`, `gilla-metadata.json`, `RuntimeInitializeOnLoads.json`, string listings from `globalgamemanagers.assets`, and the bundle-like file named `c9c6013d1c79ae94e943677de3fa64a2`. They establish serialized names, object-record locations, and embedded asset-path strings. They do **not** reveal the managed method bodies or prove that every referenced prefab/component is loaded or active during a match.

### 76.2 `gilla-objects.json` inventory

The JSON array contains 3,728 object records. The grouping reported by PowerShell was:

| `typeName` | Count |
|---|---:|
| `MonoScript` | 3,577 |
| `MonoBehaviour` | 60 |
| `Texture2D` | 47 |
| `Shader` | 40 |
| `ComputeShader` | 2 |
| `PreloadData` | 1 |
| `Material` | 1 |
| **Total** | **3,728** |

Each object record exposed `id`, `typeId`, `typeName`, `offset`, and `size`. The first example inspected was object ID 1 (`PreloadData`, type ID 150, offset 534128, size 373). This is a structural inventory, not a decoded scene hierarchy.

### 76.3 Important correction: the 52 `scriptTypes` entries

The metadata contains 58 `typeTrees` and 13 `serializedReferenceTypeTrees`. The 52 entries whose `persistentTypeID` is 114 had `scriptTypeIndex` values from 0 through 51 and were correlated to `scriptTypes` `pathID` values. That correlation resolved to `MonoScript` records whose names were predominantly Unity/XR/rendering package types, including:

- `InputActionAsset`
- `XRManagerSettings`, `XRGeneralSettings`, and `OpenXRLoader`
- `OpenXRSettings`, `MetaQuestFeature`, `OculusQuestFeature`, and `SpaceWarpFeature`
- `OculusTouchControllerProfile`, `MetaQuestTouchPlusControllerProfile`, and `MetaQuestTouchProControllerProfile`
- `HandInteractionProfile`, `HandCommonPosesInteraction`, `PalmPoseInteraction`, and `MicrosoftHandInteraction`
- Universal Render Pipeline and post-processing types such as `Bloom`, `MotionBlur`, `Vignette`, `ColorAdjustments`, and `Tonemapping`

**Correction to preserve:** these 52 mappings are not a list of 52 GILLA gameplay scripts. The names decoded from that particular table point to Unity package, XR, Meta Quest, and rendering assets. Their presence confirms configured/serialized package types, not that every feature is used during gameplay.

The 13 `serializedReferenceTypeTrees` inspected had `persistentTypeID = -1`, blank class/namespace/assembly names, zeroed script IDs/hashes, and zero serialized TypeTree size. They did not expose useful class names in the displayed records.

### 76.4 GILLA-specific `MonoScript` records located by string-offset correlation

The following class-name strings were found in `globalgamemanagers.assets`. Their string offsets were matched against the object ranges in `gilla-objects.json`, yielding the listed candidate `MonoScript` records. The offset column is the beginning of the serialized object record; it is normally four bytes before the UTF-8 class-name string because the record begins with a four-byte string length.

| Class-name string | Object ID | Record offset (hex) | Record offset (decimal) | Size (bytes) |
|---|---:|---:|---:|---:|
| `GillaMoveCheck` | 432 | `0x20E60` | 134752 | 84 |
| `GillaPull` | 2152 | `0x54B60` | 346976 | 76 |
| `GillaSticks` | 3197 | `0x74350` | 475984 | 76 |
| `GillaOneArm` | 3264 | `0x763E0` | 484320 | 76 |
| `GillaBrokenArm` | 1306 | `0x3B610` | 243216 | 84 |
| `FallRespawn` | 815 | `0x2C840` | 182336 | 76 |
| `GillaOutOfMap` | 3153 | `0x72DD0` | 470480 | 84 |
| `GillaPullFace` | 3459 | `0x7C160` | 508256 | 84 |
| `GillaPlayerPunching` | 1384 | `0x3DA50` | 252496 | 92 |
| `NetworkApe` | 1759 | `0x48F10` | 298768 | 76 |
| `GillaSplashLobby` | 529 | `0x23F40` | 147264 | 84 |
| `GillaBackroomsSwitch` | 632 | `0x26F80` | 159616 | 92 |
| `GillaPoseSmoothing` | 541 | `0x244D0` | 148688 | 92 |
| `GillaPoseCodec` | 639 | `0x27310` | 160528 | 84 |
| `GillaLimp` | 724 | `0x29D20` | 171296 | 76 |
| `GillaOwnBounds` | 947 | `0x307D0` | 198608 | 84 |
| `GillaHands` | 1828 | `0x4B060` | 307296 | 76 |
| `GillaSurface` | 2731 | `0x66390` | 418704 | 76 |
| `GillaPoseBuffer` | 3024 | `0x6EFE0` | 454624 | 84 |
| `GillaTeleport` | 3621 | `0x81030` | 528432 | 84 |
| `GillaNetStats` | 640 | `0x27370` | 160624 | 84 |
| `GillaSpawnWatch` | 1182 | `0x37830` | 227376 | 84 |
| `GillaPhotonVersion` | 3041 | `0x6F7E0` | 456672 | 92 |
| `NetworkBootstrap` | 3127 | `0x720B0` | 467120 | 84 |
| `GillaNetworkScenes` | 3639 | `0x81880` | 530560 | 92 |

Raw record bytes were also read for a subset of these entries. The displayed bytes confirmed the class-name string and `Assembly-CSharp` assembly string for `GillaMoveCheck`, `GillaPull`, `GillaSticks`, `GillaOneArm`, `GillaBrokenArm`, `FallRespawn`, `GillaOutOfMap`, `GillaPullFace`, `GillaPlayerPunching`, `NetworkApe`, `GillaSplashLobby`, `GillaBackroomsSwitch`, `GillaPoseCodec`, `GillaPoseBuffer`, and `GillaPoseSmoothing`. For the remaining entries, the current evidence is the string-offset-to-`MonoScript` object-range correlation; their complete raw records were not all separately dumped in this conversation.

These names suggest areas to document—movement checks, pulling, hands/poses, bounds, teleportation, respawn, lobby, and networking—but the names alone do **not** prove method behavior. `MonoScript` records identify script assets; they do not contain the implementation of the managed methods.

### 76.5 Runtime-initialization registry observations

The supplied `RuntimeInitializeOnLoads.json` query returned these GILLA-owned entries:

| Class | Method name | `loadTypes` value |
|---|---|---:|
| `FallRespawn` | `Boot` | 0 |
| `GillaMoveCheck` | `Boot` | 0 |
| `GillaMoveCheck` | `Forget` | 4 |
| `GillaNetStats` | `Boot` | 0 |
| `GillaNetStats` | `Forget` | 4 |
| `GillaNetworkScenes` | `Forget` | 4 |
| `GillaPhotonVersion` | `Apply` | 1 |
| `GillaSpawnWatch` | `Forget` | 4 |
| `NetworkApe` | `ForgetBudgets` | 4 |
| `NetworkApe` | `ForgetProofs` | 4 |
| `NetworkBootstrap` | `ForgetWhy` | 4 |

The same registry also listed Fusion/Photon initialization entries such as `Fusion.NetworkRunner.ResetAllSimulationStatics`, `Fusion.Unity.FusionBootstrap.ResetStaticFields`, `Fusion.Unity.NetworkSceneManagerDefault.ClearStatics`, and `Photon.Realtime.ConnectionHandler.StaticReset`.

`GillaSplashLobby` and `GillaBackroomsSwitch` returned no rows in the specific query against this registry. That only means no matching runtime-initialization attribute record was shown for those class names; it does not mean the scripts are unused. The numeric `loadTypes` values are preserved as observed. Do not infer their meaning without checking the matching Unity version's enum/serialization definition.

### 76.6 Network prefab catalogue in `c9c6013d1c79ae94e943677de3fa64a2`

String searches of the file named `c9c6013d1c79ae94e943677de3fa64a2` returned an embedded catalogue of 67 prefab paths, with the following category breakdown:

| Category | Count | Examples |
|---|---:|---|
| Player | 1 | `assets/bludape/networkape.prefab` |
| GILLA items and sandbox objects | 47 | `gilla_item_backpack`, `gilla_item_dynamite`, `gilla_item_tablet`, `gilla_sandboxcrate`, and others |
| GILLA network gameplay prefabs | 3 | `gilla_moderound`, `gilla_orefield`, `gilla_splashgame` |
| Monster prefabs | 16 | `gilla_splashmonster`, `monster_angel`, `monster_grapple`, `monster_mako`, `monster_robot`, and others |
| **Total** | **67** | Embedded path strings; not proof all are loaded in one session |

The catalogue entries were accompanied by strings such as `NetworkPrefabSourceAssetBundle`, `Fusion.Unity`, and `content.bundle`. This is consistent with Fusion's asset-bundle prefab source mechanism, but a string listing alone does not demonstrate which prefab is instantiated in a particular scene or session.

The file also contained assembly-qualified component names for:

- `Fusion.HitboxRoot`
- `Fusion.NetworkTransform`
- `Fusion.NetworkMecanimAnimator`

The assembly-qualified names identified `Fusion.Runtime` version `2.1.3.0`. `PhotonVoice.Fusion` was also present. These are confirmed bundle strings. The current output does **not** establish that each of the three Fusion components is attached specifically to `assets/bludape/networkape.prefab`; the strings and prefab catalogue occur in the same bundle, but component-to-prefab ownership was not decoded.

A broader search over terms such as `pose`, `hand`, `finger`, `head`, `transform`, `animator`, `hitbox`, `input`, `state`, `tick`, `interpol`, `authority`, `player`, and `voice` returned the Fusion component references and prefab catalogue entries, but no additional clear GILLA-specific pose/hand component names in the shown output. This is a negative string-search result only, not evidence that such functionality is absent.

### 76.7 Cross-file search results and limits

- The selected GILLA class-name searches returned no matches in `sharedassets0.assets`, `sharedassets0.assets.split0`, `sharedassets0.assets.split1`, or `sharedassets0.resource`.
- The same class-name strings were found in `globalgamemanagers.assets` and also appeared in output for `globalgamemanagers.assets.split0`. The repeated output should not be counted as extra independent class registrations.
- The broad prefab list in the bundle includes player, items, network gameplay, and monster paths. It is an embedded catalogue, not a runtime trace.
- The presence of `Fusion.NetworkTransform` does not by itself establish the player's local locomotion algorithm, authority mode, interpolation settings, or exact synchronized fields.
- The presence of `Fusion.NetworkMecanimAnimator` does not identify which Animator parameters or states are synchronized.
- The presence of `Fusion.HitboxRoot` does not establish hitbox dimensions, hit registration policy, or server authority.

### 76.8 Evidence status and questions still open

| Question | Current evidence | Status |
|---|---|---|
| Are GILLA-specific script-name strings present in `globalgamemanagers.assets`? | Yes; 25 names were matched to `MonoScript` object records by offset range. | Confirmed at metadata/string-record level. |
| Do the displayed raw `MonoScript` records identify `Assembly-CSharp`? | Yes, for the 15 records whose bytes were shown. | Confirmed for that subset. |
| Do the 52 `persistentTypeID = 114` script references list GILLA gameplay scripts? | The decoded names were Unity/XR/Meta/rendering types. | No; they should not be described as the GILLA gameplay-script list. |
| Does the bundle contain a player prefab path? | `assets/bludape/networkape.prefab` appears. | Confirmed path string. |
| Does the bundle catalogue contain 67 prefab paths? | The path listing groups to 1 player, 47 items/sandbox objects, 3 GILLA network gameplay prefabs, and 16 monsters. | Confirmed embedded path-string inventory. |
| Are Fusion networking/animation/hitbox type names present? | `Fusion.HitboxRoot`, `Fusion.NetworkTransform`, `Fusion.NetworkMecanimAnimator`; Fusion.Runtime version 2.1.3.0. | Confirmed bundle strings. |
| Are those Fusion components proven to be attached to `networkape.prefab`? | No component-to-prefab mapping was decoded. | Not established. |
| What are the movement/pose classes' method bodies and field values? | Not available from these `MonoScript` records. | Not established. |
| What is the actual Fusion authority mode or tick configuration? | No decoded settings or runtime trace was supplied. | Not established. |

### 76.9 Change log — December 24, 2026

- Added the 3,728-object type inventory from `gilla-objects.json`.
- Corrected the interpretation of the 52 `scriptTypes` mappings: their resolved names were XR, Meta Quest, Unity rendering, and related package scripts, not a list of GILLA gameplay scripts.
- Added 25 GILLA-specific class-name-to-`MonoScript` record correlations with object IDs, offsets, and sizes.
- Recorded the subset of raw records whose bytes confirmed the class name and `Assembly-CSharp` string.
- Added the observed GILLA rows from `RuntimeInitializeOnLoads.json`, preserving raw `loadTypes` values without guessing their enum meaning.
- Added the 67-path prefab catalogue from `c9c6013d1c79ae94e943677de3fa64a2` and its category counts.
- Added the Fusion component strings `HitboxRoot`, `NetworkTransform`, and `NetworkMecanimAnimator`, along with the observed Fusion.Runtime version `2.1.3.0` and `PhotonVoice.Fusion` reference.
- Explicitly stated that the bundle strings do not prove component ownership by `networkape.prefab`, live usage, player authority mode, or the movement implementation.

---

## 77. Android Permissions, Photon Voice, OpenXR Feature Flags, and Input Actions (December 24, 2026)

### 77.1 Scope and evidence sources

This update records read-only results supplied from PowerShell while examining the binary Android manifest, `global-metadata.dat`, `libil2cpp.so`, `globalgamemanagers.assets`, `gilla-objects.json`, `gilla-metadata.json`, and the Unity object/reference inventories. The conclusions below distinguish formal manifest declarations, serialized Unity configuration, linked/native string evidence, and behavior that remains unverified at runtime.

### 77.2 Android permissions confirmed in binary AXML

The `AndroidManifest.xml` is Android Binary XML (AXML), not ordinary UTF-8 XML. A PowerShell String Pool decoder and a subsequent start-element/attribute scan enumerated permission names from `uses-permission` / `uses-permission-sdk-23` elements. The seven unique names returned were:

| Manifest permission name | What the declaration supports |
|---|---|
| `android.permission.INTERNET` | The manifest requests network access. |
| `android.permission.ACCESS_NETWORK_STATE` | The manifest requests access to network connectivity state. |
| `android.permission.RECORD_AUDIO` | The manifest declares microphone/audio-record permission. |
| `android.permission.MODIFY_AUDIO_SETTINGS` | The manifest requests permission to modify audio settings. |
| `org.khronos.openxr.permission.OPENXR` | OpenXR-related permission declaration. |
| `org.khronos.openxr.permission.OPENXR_SYSTEM` | OpenXR system permission declaration. |
| `com.playgilla.gilla.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | Application-defined permission associated with non-exported dynamic receiver protection. |

The PowerShell output printed the same set twice. This report de-duplicates the names; it does not interpret duplicate console output as two separate grants. The inspected list did not include `android.permission.CAMERA` or a `BLUETOOTH_*` permission. This is limited to the permission elements returned from the inspected manifest; it is not a claim about permissions supplied by the OS at runtime or by another package.

**Interpretation:** `RECORD_AUDIO` and `MODIFY_AUDIO_SETTINGS` are formally declared in the manifest. A declaration alone does not prove the user granted a runtime permission, that Android currently allows capture, that the app is recording continuously, or that samples are transmitted. Those are separate runtime/data-flow questions.

### 77.3 Photon Voice, Fusion, and microphone capture evidence

String inspection of `libil2cpp.so` returned these assembly names (offsets are hexadecimal file offsets):

| Offset | String |
|---:|---|
| `0x117CF7A` | `PhotonClient.dll` |
| `0x117F942` | `Fusion.Unity.dll` |
| `0x11848D1` | `Photon.Realtime.dll` |
| `0x1186D93` | `PhotonVoice.dll` |
| `0x11A04D3` | `Fusion.Common.dll` |
| `0x11A4E7C` | `PhotonVoice.API.dll` |
| `0x11AB76A` | `Fusion.Log.dll` |
| `0x11AD582` | `Fusion.Realtime.dll` |
| `0x11BA847` | `PhotonVoice.Fusion.dll` |
| `0x11BEE7E` | `Fusion.Runtime.dll` |
| `0x11BEE91` | `Fusion.Sockets.dll` |

The same library contains the strings `microphone_capture_new`, `microphone_capture_start`, `microphone_capture_get_audio`, `microphone_capture_stop`, and `microphone_capture_free`, as well as Unity microphone methods including `UnityEngine.Microphone::StartRecord_Injected`, `EndRecord`, `IsRecording`, `get_devices`, and `GetRecordPosition`. Other Unity microphone capability/device methods were also present.

These observations corroborate the earlier GILLA script names `GillaVoiceChat`, `GillaVoiceClient`, `GillaPushToTalk`, `GillaVoiceChecks`, `GillaVoiceReports`, `GillaVoiceVolume`, `GillaMic`, and `MicLevel`, as well as Photon Voice component names observed in the Unity data. The combined static evidence supports the conclusion that this build includes a Photon/Fusion voice integration and microphone-capture infrastructure. It does not identify a live room, the remote recipients, the exact voice routing, or whether capture/transmission occurs during a particular session.

### 77.4 Serialized OpenXR manager and loader references

The following object-reference relationships were observed in `globalgamemanagers.assets`:

| Source object | Field/position observed | Referenced object |
|---|---:|---|
| `XRGeneralSettings` (3709) | byte position 52 | `XRManagerSettings` (3671) |
| `XRManagerSettings` (3671) | byte position 72 | `OpenXRLoader` (3699) |

`OpenXRSettings` (object 3712) also references the set of serialized Android feature/profile components. This supports the presence of an Android XR management configuration connected to an OpenXR loader. It does not prove successful runtime startup or device compatibility for every feature.

### 77.5 OpenXR feature flag snapshot

The 22 inspected components had these serialized `m_enabled` values:

| Feature | Value |
|---|---:|
| `MetaQuestFeature` | 1 |
| `FoveatedRenderingFeature` | 1 |
| `OculusTouchControllerProfile` | 1 |
| `AndroidMouseInteractionProfile` | 0 |
| `ApiLayersFeature` | 0 |
| `SpaceWarpFeature` | 0 |
| `AutomaticDynamicResolutionFeature` | 0 |
| `ConformanceAutomationFeature` | 0 |
| `DebugUtilsFeature` | 0 |
| `DPadInteraction` | 0 |
| `EyeGazeInteraction` | 0 |
| `HandCommonPosesInteraction` | 0 |
| `HandInteractionProfile` | 0 |
| `KHRSimpleControllerProfile` | 0 |
| `MetaQuestTouchPlusControllerProfile` | 0 |
| `MetaQuestTouchProControllerProfile` | 0 |
| `MicrosoftHandInteraction` | 0 |
| `MockRuntime` | 0 |
| `OculusQuestFeature` | 0 |
| `PalmPoseInteraction` | 0 |
| `RuntimeDebuggerOpenXRFeature` | 0 |
| `XrPerformanceSettingsFeature` | 0 |

In this serialized Android configuration, three of 22 inspected components have `m_enabled = 1`: Meta Quest support, Foveated Rendering, and the Oculus Touch controller profile. The other 19 are set to `0`. These are serialized configuration values, not a runtime trace. A feature marked `1` may still fail to initialize or be unavailable on a particular runtime/device.

The `HandTracking`-related string offset previously inspected (`0x7B932C`) falls within object 3686, which resolves to `MicrosoftHandInteraction`, not `AndroidMouseInteractionProfile` (object 3679). Its strings include `com.unity.openxr.feature.input.handtracking` and `XR_MSFT_hand_interaction`. This corrects the earlier provisional mapping. The Microsoft hand interaction component itself has `m_enabled = 0`.

Searches of the examined files did not return `UnityEngine.XR.Hands`, `XRHandSubsystem`, `com.unity.xr.hands`, or `XR_EXT_hand_tracking`. This is a bounded negative string search; it does not rule out custom tracking code, alternate extension names, or code in files not searched.

### 77.6 Input System asset and XR controller bindings

Object 3690 is an `InputActionAsset` named `InputSystem_Actions`. Its `Player` map contains actions such as `Move` (`Vector2`), `Look`, `Attack`, `Interact`, `Hold`, `Crouch`, `Jump`, `Previous`, `Next`, and `Sprint`. UI actions include `Navigate`, `Submit`, `Cancel`, `Point`, `Click`, `RightClick`, `MiddleClick`, `ScrollWheel`, `TrackedDevicePosition`, and `TrackedDeviceOrientation`.

The asset contains generic XR paths:

- `<XRController>/{Primary2DAxis}`
- `<XRController>/{PrimaryAction}`
- `<XRController>/trigger`
- `<XRController>/secondaryButton`
- `<XRController>/devicePosition`
- `<XRController>/deviceRotation`

It also contains Keyboard/Mouse, Gamepad, Touch, and Joystick bindings. A direct-reference scan of the inspected `globalgamemanagers.assets` found no other object pointing to `InputActionAsset` object 3690; the only byte-pattern match was inside object 3690 itself. The MonoBehaviour script inventory showed the asset object but no separate serialized `PlayerInput`, `PlayerInputManager`, or `InputActionReference` consumer in that file. Editor class names such as `PlayerInputEditor` and `PlayerInputManagerEditor` are not runtime evidence. Therefore, XR bindings are present in the asset, but the consuming game component and the complete runtime wiring remain unidentified.

### 77.7 Evidence summary and open runtime checks

| Question | Static evidence | Status / remaining check |
|---|---|---|
| Does the manifest formally declare microphone permission? | `android.permission.RECORD_AUDIO` found as a `uses-permission` / `uses-permission-sdk-23` name. | Confirmed declaration; runtime grant not checked. |
| Does the build include microphone-capture infrastructure? | Native capture strings, Unity microphone methods, Photon Voice/Fusion assemblies, and GILLA voice class names. | Strong static evidence of included capability; live capture/transmission not observed. |
| Is voice integrated with Photon Fusion? | `PhotonVoice.Fusion.dll` plus `PhotonVoice.dll`, Fusion assemblies, and prior `FusionVoiceClient` component-name evidence. | Integration present in build; room/session wiring not traced. |
| Is OpenXR connected in Android configuration? | `XRGeneralSettings` → `XRManagerSettings` → `OpenXRLoader` serialized references. | Configuration linkage confirmed; runtime loader success not tested. |
| Which OpenXR features are enabled in serialized settings? | Three of 22 inspected feature/profile objects have `m_enabled = 1`. | Configuration snapshot confirmed; runtime availability not tested. |
| Are Quest controller bindings in the Input System asset? | `InputSystem_Actions` includes generic XRController paths and UI tracked-device actions. | Asset contents confirmed; consuming component not identified in the inspected file. |
| Is full XR Hands tracking established? | No Unity XR Hands package/subsystem strings found in the examined search scope; listed hand interaction profiles are disabled. | Not established; custom or differently packaged implementation remains possible. |

### 77.8 Change log — December 24, 2026

- Decoded the binary Android manifest String Pool and enumerated the names attached to permission elements; confirmed the unique declarations for Internet, network state, microphone capture, audio settings, OpenXR, and the app-defined dynamic receiver permission.
- Added native `libil2cpp.so` string evidence for Photon Voice, Photon Fusion, Unity microphone methods, and native microphone capture entry points.
- Correlated this evidence with the previously identified GILLA voice script names and Photon Voice component names, while preserving the distinction between included capability and observed runtime behavior.
- Recorded the serialized `XRGeneralSettings` → `XRManagerSettings` → `OpenXRLoader` references.
- Added the 22-component Android OpenXR `m_enabled` snapshot and corrected the offset association for `MicrosoftHandInteraction` (object 3686).
- Documented `InputSystem_Actions`, its `Player` map, generic XR controller bindings, and the absence of a direct external reference to that asset in the inspected `globalgamemanagers.assets`.
- Explicitly recorded that runtime permission grants, active microphone transmission, successful OpenXR startup, and actual use of the XR input bindings remain unverified.
---

## 78. Native Microphone, Opus/WebRTC, LIV/LCK Recording, Echo Buffer, and RTMP Interfaces (December 24, 2026)

### 78.1 Scope and evidence standard

This section consolidates read-only inspection of the ARM64 libraries under `lib/arm64-v8a`, the managed assembly inventory, `RuntimeInitializeOnLoads.json`, and selected strings/symbols/ELF dependencies. The evidence consists of native string tables, exported dynamic symbols, imported dependencies, and dynamic-relocation scans. No live microphone session, recording, stream, network destination, or runtime feature toggle was observed in this static review.

The main libraries reviewed for this update were:

- `libnative_microphone.so` — Android microphone capture plugin.
- `libopus_egpv.so` — Opus encoder/decoder implementation.
- `libwebrtc-audio.so` — WebRTC audio-processing implementation.
- `liblck_core.so` — LCK core/authentication and configuration interfaces.
- `liblck_rs.so` — LCK encoder, audio/video frame submission, muxer, and Echo Buffer interfaces.
- `liblck_streaming_rs.so` — LCK streaming and RTMP interfaces.
- `libngfx_rs.so` and `libminirtmp.so` — graphics-resource and RTMP support components referenced by LCK libraries.

### 78.2 Managed assembly and GILLA initialization evidence

The `ScriptingAssemblies.json` inventory contains 155 entries in `names` and 155 corresponding entries in `types`. The names include:

| Assembly | Static inventory significance |
|---|---|
| `LIV.LCK.dll` | Managed LCK integration. |
| `LIV.LCK.Streaming.dll` | Managed LCK streaming integration. |
| `LIV.LCKCore.dll` | Managed LCK core integration. |
| `LIV.LCKCore.ThirdParty.MessagePack.dll` | MessagePack dependency associated with LCK Core. |
| `LIV.NativeAudioBridge.dll` | Managed/native audio-bridge assembly name. |
| `PhotonVoice.API.dll` | Photon Voice API assembly. |
| `PhotonVoice.dll` | Photon Voice assembly. |
| `PhotonVoice.Fusion.dll` | Photon Voice/Fusion integration assembly. |
| `Fusion.Unity.dll`, `Fusion.Runtime.dll`, `Fusion.Realtime.dll`, `Fusion.Common.dll`, `Fusion.Sockets.dll`, `Fusion.Log.dll` | Fusion runtime and supporting assemblies. |

The `types` array contained 80 entries with value `2` and 75 entries with value `16`. The semantic meaning of these values was not established in the inspected JSON and is intentionally not inferred here.

`RuntimeInitializeOnLoads.json` contains 220 entries in its `root` array. The voice/LIV-related GILLA entries supplied in the focused query were:

| GILLA class | Method | Raw `loadTypes` value | Unity `RuntimeInitializeLoadType` label |
|---|---|---:|---|
| `GillaAudioVolume` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaCheapLogs` | `QuietVoice` | 1 | `BeforeSceneLoad` |
| `GillaLivCamera` | `Fresh` | 4 | `SubsystemRegistration` |
| `GillaLivCameraRemote` | `Fresh` | 4 | `SubsystemRegistration` |
| `GillaMic` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaMicIcon` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaPushToTalk` | `Forget` / `Boot` | 4 / 0 | `SubsystemRegistration` / `AfterSceneLoad` |
| `GillaVoiceChat` | `Forget` / `Boot` | 4 / 0 | `SubsystemRegistration` / `AfterSceneLoad` |
| `GillaVoiceChecks` | `Forget` / `Boot` | 4 / 1 | `SubsystemRegistration` / `BeforeSceneLoad` |
| `GillaVoiceRecall` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaVoiceReports` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaVoiceVolume` | `Forget` | 4 | `SubsystemRegistration` |

The numeric values are retained alongside the Unity enum labels. A registration row establishes that Unity initialization metadata names a method and load phase; it does not show the method body, prove that the callback completes, or prove that a corresponding feature is active throughout a session. In particular, `Forget` is a method name and should not be interpreted as a privacy or data-deletion guarantee without its implementation.

### 78.3 `libnative_microphone.so`: Android AAudio capture plugin

The library's `DT_NEEDED` dependencies are:

- `libaaudio.so`
- `libc.so`
- `libdl.so`
- `liblog.so`

Its exported functions include `JNI_OnLoad`, `UnityPluginLoad`, `UnityPluginUnload`, `set_max_log_level`, and the following capture API:

| Export | Name-derived interface purpose |
|---|---|
| `microphone_capture_new` | Create a capture object. |
| `microphone_capture_start` | Start input capture. |
| `microphone_capture_get_audio` | Retrieve captured audio data. |
| `microphone_capture_stop` | Stop input capture. |
| `microphone_capture_free` | Release the capture object. |

String inspection found AAudio builder/stream functions such as `AAudio_createStreamBuilder`, `AAudioStreamBuilder_setDirection`, `setFormat`, `setSampleRate`, `setChannelCount`, `setDataCallback`, `openStream`, `AAudioStream_requestStart`, `AAudioStream_getTimestamp`, and `AAudioStream_close`. The library also contains Rust/CPAL source-path strings identifying `cpal-0.16.0` and `native_microphone` modules.

Additional strings describe selection of an input device/configuration, a target output sample rate and channel count, resampling, and an explicit limit that input with more than two channels is unsupported (mono or stereo only). These strings and exported APIs support the presence of an Android native microphone-capture implementation. They do not show whether Android granted `RECORD_AUDIO`, which device was selected in a live session, or whether samples were delivered to a remote service.

### 78.4 `libopus_egpv.so` and `libwebrtc-audio.so`

`libopus_egpv.so` imports `libm.so`, `liblog.so`, `libc.so`, and `libdl.so`. Its exported symbol table includes Opus encoder/decoder functions such as:

- `opus_encoder_create`, `opus_encoder_init`, `opus_encoder_ctl`, `opus_encoder_get_size`, `opus_encode`, and `opus_encode_float`;
- `opus_decoder_create`, `opus_decoder_init`, `opus_decoder_ctl`, `opus_decoder_get_size`, `opus_decode`, and `opus_decode_float`;
- packet parsing, sample-count, repacketization, and multistream functions.

The strings and symbols also include SILK and CELT implementation routines. This confirms that Opus codec functionality is present in the library; it does not establish a selected bitrate, sample rate, channel count, frame duration, or active runtime configuration.

The inspected `libwebrtc-audio.so` strings/symbols include audio-processing components and configuration names associated with Acoustic Echo Cancellation 3 (AEC3), residual-echo detection, gain control (including AGC/AGC2), noise suppression, voice activity detection (including RNN VAD), transient suppression, delay estimation, and audio-processing stream methods. This is evidence of bundled WebRTC audio-processing capabilities, not proof that every processor is enabled or used by GILLA.

`libil2cpp.so` contains strings naming `microphone_capture_*` and Opus APIs. However, the requested ELF relocation scan did not return a direct `microphone_capture_*` or `opus_*` relocation from `libil2cpp.so`. A scan across the ARM64 `.so` files returned the shown Opus `R_AARCH64_JUMP_SLOT` relocations inside `libopus_egpv.so` itself. This does not exclude dynamic symbol lookup, managed/native bridge calls, or another indirection; it means the inspected relocation output did not prove an external direct call chain from IL2CPP to these exports.

Consequently, the schematic `microphone → WebRTC → Opus → Photon Voice` remains a plausible conceptual layout, not a call graph established by the evidence collected here. Photon Voice/Fusion assemblies and GILLA voice class names are present, but exact runtime wiring, room/session routing, recipients, and transmission state remain unverified.

### 78.5 `liblck_rs.so`: Android encoder and muxer

The exported interface includes the following function families:

| Family | Representative exports |
|---|---|
| Encoder lifecycle | `CreateEncoder`, `StartEncoder`, `StopEncoder`, `DestroyEncoder` |
| Frame submission | `AllocateFrameSubmission`, `GetAudioTrackFrameSize` |
| Encoder callbacks | `AddEncoderPacketCallback`, `RemoveEncoderPacketCallback`, `SetCaptureErrorCallback` |
| Encoder configuration | `SetAllowBFrames`, `SetEncoderLogLevel` |
| Muxer lifecycle | `CreateMuxer`, `StartMuxer`, `StopMuxer`, `DestroyMuxer` |
| Muxer callback/logging | `GetMuxerCallbackFunction`, `SetMuxerLogLevel` |
| Echo Buffer | `CreateEchoMemoryBuffer`, `CreateEchoDiskBuffer`, `SetEchoBufferEnabled`, `TriggerEchoSave`, and related functions described below |

Dynamic imports include Android `AMediaCodec` and `AMediaMuxer` APIs. Strings include `AMediaCodec_createEncoderByType`, codec input/output buffer operations, `AMediaMuxer_new`, `AMediaMuxer_addTrack`, `AMediaMuxer_start`, `AMediaMuxer_writeSampleData`, `AMediaMuxer_stop`, and `AMediaMuxer_delete`.

The encoder strings include the MIME value `audio/mp4a-latm`, along with `pcm-encoding`, `bitrate`, and audio-format configuration messages. `audio/mp4a-latm` is the Android MIME identifier associated with AAC audio. Video-format strings include width/height, frame rate, bitrate, and SPS/PPS data; muxer diagnostics refer to audio, video, and metadata tracks. The static evidence therefore supports an Android MediaCodec/MediaMuxer pipeline with audio and video track support. It does not prove which codec profile, bitrate, or track configuration is selected at runtime.

`liblck_rs.so` also contains EGL/OpenGL ES and Vulkan-related texture/resource messages and imports `libngfx_rs.so`. These strings describe the video-frame path and GPU-resource interoperability. They do not establish that every graphics path is exercised on every headset.

### 78.6 Echo Buffer: in-memory/disk packet buffering and triggered save

The LCK RS exports include:

- `CreateEchoMemoryBuffer` and `CreateEchoDiskBuffer`;
- `DestroyEchoBuffer` and `ClearEchoBuffer`;
- `SetEchoBufferEnabled` and `IsEchoBufferEnabled`;
- `GetEchoBufferDataSizeBytes`, `GetEchoBufferDurationUs`, and `GetEchoBufferMaxDuration`;
- `SetEchoMuxerConfig`, `SetEchoCompletionCallback`, `GetEchoCallbackFunction`, and `TriggerEchoSave`.

Strings include `lck-rs/src/echo_buffer.rs`, disk-backed and in-memory `EchoBufferContext` creation, a fallback from disk-backed creation to in-memory storage when the path is invalid or disk creation fails, duration/target-duration messages, keyframe-alignment handling, `no video keyframe in buffer`, `saving packets to echo-save`, and save-completion/failure messages.

This is strong static evidence of a packet buffer that can retain media temporarily and later trigger a save through a configured muxer. It is consistent with a replay/rolling-buffer style feature. The actual configured retention window, trigger source, output path, codec settings, authorization context, and runtime enablement were not observed. The existence of `EchoBuffer` does not by itself prove that recording is enabled during gameplay or that it continuously writes to disk.

### 78.7 `liblck_streaming_rs.so` and MiniRTMP

The managed assembly inventory includes `LIV.LCK.Streaming.dll`. Native exports in `liblck_streaming_rs.so` include `CreateStreamer`, `DestroyStreamer`, `StartStreamer`, `StopStreamer`, `GetStreamerCallbackFunction`, `SetStreamerUrlOverride`, `SetGlobalUrlOverride`, and `SetPacketInterleaverEnabled`.

The library depends on `libngfx_rs.so` and `libminirtmp.so` (in addition to system libraries). Its strings include RTMP connection initialization/closure, streamer start/stop state, audio/video header handling, RTMP metadata, AVC/AVCC video configuration (including SPS/PPS), packet sending, and optional packet interleaving. `libminirtmp.so` contains MiniRTMP/RTMP-related functions and protocol strings.

LCK Core strings and exports include `key_exchange`, `get_action_authorisation`, `has_user_configured_streaming`, login-attempt state, and errors such as `User is not authorized to stream` and `not authorized to record`. These are evidence of authentication/authorization interfaces and status handling. They do not identify a server endpoint, prove that a stream was started, or establish the backend's authorization policy.

### 78.8 Dynamic-loader imports: capability is not proof of a particular load

The dynamic-symbol tables showed imports of `dlopen`, `dlsym`, and/or `dlclose` in several libraries, including `libgame.so`, `libil2cpp.so`, `libmain.so`, `libunity.so`, `liblck_rs.so`, `liblck_streaming_rs.so`, `libngfx_rs.so`, `libopenxr_loader.so`, and `libUnityOpenXR.so`. `libgmw.so` and `liblck_core.so` import `dlsym` in the inspected output.

These imports show access to Android dynamic-loader mechanisms. The string scan of selected libraries did not reveal a complete load-time call trace connecting IL2CPP to `libnative_microphone.so` or `libopus_egpv.so`. A generic `dlopen`/`dlsym` import must not be treated as proof that a specific plugin is loaded or that a particular symbol is resolved at runtime.

### 78.9 Evidence summary and outstanding questions

| Question | Static evidence | Status |
|---|---|---|
| Does the build contain Android microphone capture code? | `libnative_microphone.so`, AAudio dependencies, exported `microphone_capture_*` functions, CPAL/AAudio strings. | Confirmed capability in the artifact; live capture not observed. |
| Is Opus included? | `libopus_egpv.so` with encoder, decoder, packet, SILK, and CELT symbols. | Confirmed library capability; runtime selection/configuration unknown. |
| Is WebRTC audio processing included? | AEC3, gain-control, noise-suppression, VAD, transient-suppression, and processing strings/symbols. | Confirmed bundled code; enabled processors unknown. |
| Does LCK include audio/video encoding and muxing? | MediaCodec/MediaMuxer imports, encoder/muxer exports, audio/video track strings. | Strong static evidence of capability; runtime use unobserved. |
| Is an Echo Buffer implementation included? | Memory/disk buffer APIs, duration queries, save trigger, keyframe-alignment and save messages. | Strong static evidence of packet buffering and triggered save capability; settings/use unknown. |
| Is RTMP streaming code included? | LCK Streaming exports, MiniRTMP dependency, RTMP/audio/video packet strings. | Confirmed native streaming capability; actual stream and destination not observed. |
| Is the exact voice call chain proven? | Libraries, names, and managed assemblies coexist, but no external direct relocation chain was found in the inspected output. | Not established. |
| Is Echo Buffer or streaming active by default? | No runtime configuration/session trace supplied. | Not established. |

---

## 79. GILLA Serialized Object Inventory, Script References, and Bundle Observations (December 24, 2026)

### 79.1 `gilla-objects.json` inventory

The inspected `assets/bin/Data/gilla-objects.json` contains 3,728 object records. Its fields include `id`, `typeId`, `typeName`, `offset`, and `size`. The observed type counts were:

| `typeName` | Count |
|---|---:|
| `MonoScript` | 3,577 |
| `MonoBehaviour` | 60 |
| `Texture2D` | 47 |
| `Shader` | 40 |
| `ComputeShader` | 2 |
| `PreloadData` | 1 |
| `Material` | 1 |
| **Total** | **3,728** |

These are records in the inspected object inventory. A `MonoScript` object is a serialized script/type association, not the C# source code or a count of distinct gameplay classes. A `MonoBehaviour` object is a serialized component instance; multiple instances may refer to the same script type.

### 79.2 `gilla-metadata.json` TypeTree and script-reference relationships

The inspected `assets/bin/Data/gilla-metadata.json` reports:

- 58 `typeTrees`;
- 13 `serializedReferenceTypeTrees`;
- 52 `scriptTypes` references.

The observed `persistentTypeID` values in `typeTrees` include `115` (`MonoScript`), `150` (`PreloadData`), `21` (`Material`), `28` (`Texture2D`), `48` (`Shader`), `72` (`ComputeShader`), and `114` (`MonoBehaviour`). The 52 entries with `persistentTypeID = 114` have `scriptTypeIndex` values covering 0 through 51. The corresponding `scriptTypes` entries use `fileID = 0` and carry `pathID` values.

A direct join of those 52 `pathID` values against `gilla-objects.json` matched all 52 to object rows whose `typeName` is `MonoScript` and `typeId` is `115`. The matched IDs were:

```text
117, 163, 179, 255, 313, 565, 669, 672, 693, 732, 878, 940,
1061, 1185, 1237, 1253, 1280, 1498, 1561, 1639, 1817, 1856,
1979, 2108, 2171, 2233, 2279, 2280, 2418, 2528, 2558, 2583,
2735, 2748, 2814, 2822, 2926, 2942, 3011, 3027, 3102, 3198,
3224, 3413, 3433, 3490, 3514, 3516, 3523, 3551, 3584, 3643
```

This establishes a complete ID-level correlation for the 52 references in the supplied JSON. It does not identify their class names: the displayed `typeTrees` entries have empty `className`, `namespaceName`, and `assemblyName`, zero `typeTreeSerializedSize`, and `inlineTypeTree = false`. The first 10 of the 13 `serializedReferenceTypeTrees` entries printed in the inspection had blank names, zero serialized size, and `persistentTypeID = -1`; the remaining three were not included in that displayed sample.

The 52 script references must not be confused with the 60 serialized `MonoBehaviour` instances, the 3,577 total `MonoScript` object records, or the separate GILLA-specific class-name string correlations documented in section 76.

### 79.3 `ScriptingAssemblies.json` and initialization registry update

The inspected `ScriptingAssemblies.json` contains 155 assembly names and 155 values in its parallel `types` array. The array values were distributed as 80 entries of `2` and 75 entries of `16`; no semantic interpretation of these numeric values was established.

The relevant assembly names include `LIV.LCK.dll`, `LIV.LCK.Streaming.dll`, `LIV.LCKCore.dll`, `LIV.LCKCore.ThirdParty.MessagePack.dll`, `LIV.NativeAudioBridge.dll`, `PhotonVoice.API.dll`, `PhotonVoice.dll`, `PhotonVoice.Fusion.dll`, `Photon.Realtime.dll`, `PhotonClient.dll`, and the Fusion assembly family. The presence of these names establishes assembly inventory, not runtime feature activation.

`RuntimeInitializeOnLoads.json` has 220 entries in `root`. The voice/audio/LIV registrations and raw `loadTypes` values are listed in section 78.2. The values observed there include `0`, `1`, and `4`; their enum labels are provided for reference, but registration does not prove callback execution or successful feature startup.

### 79.4 `assets/gilla` bundle directory

The inspected `assets/gilla` directory contained only the following two files:

| File | Size in bytes |
|---|---:|
| `content.bundle` | 208,848,218 |
| `main.bundle` | 638,998,462 |

The first 16 bytes observed were:

| File | First 16 bytes (hex) |
|---|---|
| `content.bundle` | `F2 6D 70 2D CF F4 54 A2 99 F9 15 1E A9 C8 12 00` |
| `main.bundle` | `80 86 1B 51 F1 D8 6E DA 34 C3 DD C1 3B 44 F9 0E` |

Earlier scans did not find the standard `UnityFS`, `UnityWeb`, or `UnityRaw` signature strings in either file. A case-sensitive search for longer identifiers including `EchoBuffer`, `TriggerEchoSave`, `CreateEchoDiskBuffer`, `LIV.LCK`, `PhotonVoice`, `Recording`, `Streamer`, `RTMP`, and `Microphone` returned no matches. Short, case-insensitive fragments such as `lck` and `liv` produced incidental-looking matches in binary data and are not reliable evidence of module references.

The observed headers and lack of readable matches are compatible with an opaque, compressed, encrypted, or custom-transformed container, but the current evidence does not distinguish those possibilities or establish the file format. No sidecar index/catalog/manifest was found inside `assets/gilla`; the two bundles were the only immediate directory entries. Other Unity metadata JSON files exist under `assets/bin/Data`, but their presence does not by itself describe the internal bundle format.

### 79.5 Corrections and interpretation limits

- A `persistentTypeID` of `114` in this metadata identifies the `MonoBehaviour` type tree; its `scriptTypeIndex` points to an entry in `scriptTypes`.
- Each of the 52 corresponding `scriptTypes.pathID` values matched an object ID whose object-list row is a `MonoScript` (`typeId = 115`). The two object types therefore appear at different levels of the serialization relationship; the matching does not mean the `MonoBehaviour` instances themselves are `MonoScript` objects.
- The object inventory's 60 `MonoBehaviour` rows are component instances. The 52 `MonoScript` IDs are references from the metadata relationship. They are not expected to be numerically equal.
- Empty TypeTree class/namespace/assembly names mean these JSON exports do not identify the 52 scripts' C# names. Do not infer those names from the `pathID` values alone.
- A negative string search inside an opaque bundle is not proof that a feature or resource is absent.
- The presence of LIV/LCK, Photon Voice, Opus, WebRTC, MediaCodec, Echo Buffer, or RTMP code does not prove that the relevant functionality is enabled, used, or transmitting data in a particular session.

### 79.6 Change log — December 24, 2026

- Added the 3,728-object inventory and type counts from `gilla-objects.json`.
- Added the complete ID-level join between the 52 `scriptTypes.pathID` references and 52 `MonoScript` object rows (`typeId = 115`).
- Recorded the 58 TypeTrees, 13 serialized-reference TypeTrees, 52 script references, and the observed built-in persistent type IDs.
- Recorded the `ScriptingAssemblies.json` count and the LIV Native Audio Bridge, LIV/LCK, Photon Voice, and Fusion assembly names.
- Added the voice/audio/LIV-related GILLA initialization registrations and retained raw `loadTypes` values alongside their Unity enum labels.
- Documented the native AAudio microphone plugin, Opus exports, WebRTC processing capabilities, LCK encoder/muxer, Echo Buffer, RTMP streaming interfaces, and their evidence limitations.
- Recorded the two bundle sizes, initial header bytes, negative long-string scan, and absence of sidecar files in `assets/gilla`, without claiming that the bundle format or transformation is known.
- Reiterated that all findings are static artifact observations; runtime use, permissions granted, recording activation, stream destinations, and actual audio call chains remain unverified.

## 80. GILLA Anticheat, Meta Device Application Integrity, and Native Telemetry Findings (December 24, 2026)

This addendum records the focused anticheat/integrity review performed against the extracted Unity data and ARM64 native libraries. It distinguishes class-name and symbol presence from runtime invocation. No protection was modified, disabled, bypassed, or tested against a live service.

### 80.1 GILLA integrity, movement, network, item, and moderation registrations

The focused filter of `RuntimeInitializeOnLoads.json` returned the following security- and abuse-prevention-related registrations from `Assembly-CSharp`:

| Class | Method | Raw `loadTypes` | Unity phase |
|---|---|---:|---|
| `GillaIntegrity` | `NoteStart` | 4 | `SubsystemRegistration` |
| `GillaSceneGuard` | `Install` | 4 | `SubsystemRegistration` |
| `GillaNetGuard` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaMoveCheck` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaMoveCheck` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaItemCheat` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaItemProof` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaKeysAtRest` | `WatchProbes` | 4 | `SubsystemRegistration` |
| `GillaModeration` | `Boot` | 1 | `BeforeSceneLoad` |
| `GillaModeration` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaBanHammer` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaBanHammer` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaBotReport` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaBotReport` | `Forget` | 4 | `SubsystemRegistration` |
| `ModMenuAccess` | `Report` | 0 | `AfterSceneLoad` |
| `ModMenuAccess` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaNetStats` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaNetWatch` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaNetworkScenes` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaOfflineReport` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaOfflineReport` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaOutOfMap` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaOutOfMap` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaOwnerWatch` | `Boot` | 0 | `AfterSceneLoad` |
| `GillaOwnerWatch` | `Fresh` | 4 | `SubsystemRegistration` |
| `GillaPickWatch` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaRoundCheck` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaSpawnWatch` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaVoiceChecks` | `Boot` | 1 | `BeforeSceneLoad` |
| `GillaVoiceChecks` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaVoiceReports` | `Forget` | 4 | `SubsystemRegistration` |
| `GillaMenuStand` | `HookModerators` | 0 | `AfterSceneLoad` |
| `NetworkApe` | `ForgetBudgets` | 4 | `SubsystemRegistration` |
| `NetworkApe` | `ForgetProofs` | 4 | `SubsystemRegistration` |
| `NetworkBootstrap` | `ForgetWhy` | 4 | `SubsystemRegistration` |
| `MonsterNet` | `ForgetSpawned` | 4 | `SubsystemRegistration` |
| `NameTitles` | `WatchForVip` | 0 | `AfterSceneLoad` |

The raw `loadTypes` mapping used in this review is: `0 = AfterSceneLoad`, `1 = BeforeSceneLoad`, `2 = AfterAssembliesLoaded`, `3 = BeforeSplashScreen`, and `4 = SubsystemRegistration`. The registry is generated metadata: a registration does not independently prove that the callback ran successfully, that a recurring check is active, or that the method name accurately describes its implementation.

Names such as `GillaBanHammer`, `GillaBotReport`, `GillaOutOfMap`, `GillaOwnerWatch`, `GillaItemProof`, and `GillaKeysAtRest` identify review areas, not verified detection or sanction behavior. In particular, `Forget`, `Fresh`, `WatchProbes`, `Boot`, `Install`, and `Report` must not be assigned semantics based only on their names.

### 80.2 Meta Device Application Integrity SDK/API evidence

The following static observations were obtained:

1. `globalgamemanagers.assets` contains the strings `DeviceApplicationIntegrityClient` and `DeviceApplicationIntegrity` at offsets `0x4e4f4` and `0x4e52c`. Nearby strings include `Oculus.Platform`, `ConsentClient`, and `Consent`.
2. `ScriptingAssemblies.json` contains 155 assembly names and includes `Oculus.Platform.dll`, `UnityEngine.UnityConsentModule.dll`, and Meta/Oculus Quest OpenXR feature assemblies.
3. `libovrplatformloader.so` exposes these dynamic symbols:

   | Symbol | ELF value | Size | ELF symbol type/binding |
   |---|---:|---:|---|
   | `ovr_DeviceApplicationIntegrity_GetAttestationToken` | `0x420d4` | 12 bytes | `FUNC GLOBAL DEFAULT` |
   | `ovr_DeviceApplicationIntegrity_GetIntegrityToken` | `0x420e0` | 12 bytes | `FUNC GLOBAL DEFAULT` |

These findings confirm that the extracted build includes Meta/Oculus Device Application Integrity class-name references and that the native loader exports the two named token functions. They do **not** prove that GILLA calls either function, obtains a token, sends a token to a backend, validates an attestation result, or blocks/sanctions a player based on such a result.

### 80.3 Cross-library reference checks and limits

A dynamic-symbol scan across the inspected `lib/arm64-v8a/*.so` files showed the two named Device Application Integrity symbols in `libovrplatformloader.so`; no direct import of either symbol was found in another inspected `.so` dynamic-symbol table. A targeted printable-string search of `libil2cpp.so` also returned no matches for `DeviceApplicationIntegrity`, `GetIntegrityToken`, `GetAttestationToken`, or `challenge_nonce`.

The focused `RuntimeInitializeOnLoads.json` filter for `Oculus`, `Meta`, `Integrity`, and `Attestation` returned only `Assembly-CSharp` / `GillaIntegrity.NoteStart` (`loadTypes = 4`). No Oculus/Meta-specific runtime initializer or explicitly named attestation initializer appeared in that filter.

These are bounded negative results for the exact symbol/string/registry searches performed. They do not exclude indirect calls, function-pointer use, runtime symbol lookup, or calls through managed wrappers. Some inspected native libraries import dynamic-loader functions such as `dlopen`/`dlsym`, but no specific lookup of the two Meta functions was demonstrated. The implementation of `GillaIntegrity.NoteStart` remains unavailable in the inspected material.

### 80.4 LIV/LCK error and telemetry endpoint strings

Two URL strings were identified in `liblck_core.so`:

| File offset | String | Nearby static context | Interpretation limit |
|---:|---|---|---|
| `0x190a0` | `https://ingest.twitch.tv/ingestsevent` | Immediately followed by `src\telemetry\client.rs:97` | Strong string-level indication of a Twitch telemetry client destination; active transmission was not observed. |
| `0x6edd5` | `https://hending.liv.tv/ingest/v1/Error` | Nearby strings include `SPKI pin mismatch`, `WebPkiServerVerifier`, `PublicKeyPins`, `PinnedVerifier`, `x-liv-version`, `x-liv-uid`, and `sending request` | Consistent with an LIV error-ingestion endpoint and nearby certificate-pinning-related code; the string window alone does not map every item to one function. |

The same library contains Sentry-related strings and Rust dependency/source identifiers including `sentry-0.46.0`, `sentry-tracing`, `sentry-backtrace`, `sentry-types`, and an HTTP transport implementation. It also contains messages for production/staging backend selection and login/token state. These observations fit an LIV/LCK backend, error-reporting, and telemetry surface. They are not evidence that either endpoint is a GILLA anticheat endpoint or receives cheat reports, ban decisions, or player sanctions.

String presence does not prove DNS resolution, connection establishment, successful request delivery, what payloads are sent in a particular session, or whether a feature is enabled.

### 80.5 APK signature-tool availability

The original APK was present in the local extracted-work directory and had a reported size of `928,394,551` bytes. A search did not find `apksigner.bat` under `C:\Android` or in the other common Android SDK/Android Studio locations checked, and `where.exe apksigner` returned no path. This is a tooling-availability observation only. The APK signature was not verified by `apksigner` in this review; no conclusion about signature validity or signer authenticity is made here.

### 80.6 Evidence and confidence matrix

| Question | Evidence | Status |
|---|---|---|
| Are GILLA integrity/movement/network/item/moderation class registrations present? | Entries in `RuntimeInitializeOnLoads.json`. | Confirmed registration metadata; implementation and execution unknown. |
| Are Meta Device Application Integrity class-name references present? | Strings in `globalgamemanagers.assets`; Oculus platform assembly in `ScriptingAssemblies.json`. | Confirmed artifact presence. |
| Does the native Oculus loader export the named token functions? | Two `FUNC GLOBAL DEFAULT` entries in `libovrplatformloader.so` dynamic symbols. | Confirmed exports. |
| Does another inspected `.so` directly import those functions? | Cross-library dynamic-symbol scan. | No direct import found in the inspected set. |
| Does `GillaIntegrity` call the Meta functions? | No method body or call site was established. | Not established. |
| Does GILLA submit or validate integrity tokens server-side? | No request/response trace or backend source/configuration was supplied. | Not established. |
| Are LIV/Twitch telemetry endpoint strings embedded? | Exact URL strings and nearby context in `liblck_core.so`. | Confirmed strings; live use and payloads unknown. |
| Does either telemetry endpoint implement GILLA anticheat? | No such relationship was established. | Not established. |
| Are exploitable anticheat vulnerabilities confirmed? | No validated exploit or server-side test. | None confirmed. |

### 80.7 Change log — December 24, 2026

- Added the focused GILLA integrity, movement, network, item, moderation, voice-report, and moderator-related runtime registration results, retaining raw `loadTypes` values and Unity phase labels.
- Recorded `DeviceApplicationIntegrityClient` and `DeviceApplicationIntegrity` strings in `globalgamemanagers.assets` and the `Oculus.Platform.dll` assembly entry.
- Recorded the two exported Meta Device Application Integrity token functions from `libovrplatformloader.so`, including ELF values and symbol sizes.
- Recorded the negative cross-library import scan, targeted `libil2cpp.so` string scan, and focused runtime-initializer filter, with explicit limits on what these negative results establish.
- Added the Twitch telemetry and LIV error-ingestion URL strings from `liblck_core.so`, along with their nearby telemetry, Sentry, and certificate-pinning-related context.
- Recorded that `apksigner` was not found in the locations checked and that APK signature verification therefore remains outstanding.
- Reaffirmed that SDK/API presence, exported symbols, class names, and telemetry URLs do not demonstrate runtime invocation, backend enforcement, anticheat effectiveness, or an exploitable vulnerability.

---

## 81. AssetRipper MonoScript Validation and Expanded GILLA Component Inventory (December 25, 2026)

This addendum records the follow-up inspection performed with AssetRipper after an earlier build rejected the Unity SerializedFile generation with `Unsupported file generation 23`. A Windows x64 Nightly build was obtained from the official `AssetRipper/AssetRipper` GitHub Actions artifact (`AssetRipper_win_x64`, artifact ID `17614938826`, created December 23, 2026). The artifact ZIP SHA-256 reported by GitHub was `1a04f9f9938a3ba751ca2567eddbdd8526608d35c7a140add7d466d9abd57a6b`. The user subsequently loaded the extracted GILLA data in the GUI and retrieved serialized object details.

The ability to load and display these records confirms that AssetRipper could parse the specific resources accessed during this follow-up. It does not prove that every bundle or protected metadata file was fully decoded.

### 81.1 Unity `MonoScript` records inspected

The following records were opened in AssetRipper and their `m_ClassName` / `m_AssemblyName` fields were checked. Unless separately noted, the returned records identify `MonoScript` objects (Unity class ID `115`) in `Assembly-CSharp`, with an empty namespace and `m_ExecutionOrder = 0`. This is a script-asset inventory, not recovered C# source code.

| Group for review | `m_ClassName` values observed |
|---|---|
| Integrity, movement, scene, and item-related | `GillaIntegrity`, `GillaMoveCheck`, `GillaNetGuard`, `GillaSceneGuard`, `GillaItemProof`, `GillaItemCheat`, `GillaKeysAtRest` |
| Moderation, reporting, and menu-related | `GillaModeration`, `GillaBanHammer`, `GillaBotReport`, `GillaOfflineReport`, `GillaVoiceChecks`, `GillaVoiceReports`, `GillaMenuStand`, `ModMenuAccess`, `ModMenu` |
| Network, ownership, spawn, pickup, and round-related | `GillaOwnerWatch`, `GillaNetWatch`, `GillaSpawnWatch`, `GillaOutOfMap`, `GillaPickWatch`, `GillaNetStats`, `GillaNetworkScenes`, `NetworkApe`, `NetworkBootstrap`, `GillaRoundCheck` |

This yields 26 individually inspected GILLA `MonoScript` records in the set above. The grouping is a review convenience based on the names and registry context; it does not assert that every class implements anticheat logic. In particular, names such as `GillaOutOfMap`, `GillaOwnerWatch`, `GillaPickWatch`, `GillaVoiceChecks`, or `NetworkApe` are not substitutes for method-body evidence.

### 81.2 `MonoScript` path IDs directly observed

| `m_ClassName` | Path ID | Class ID | Unity type |
|---|---:|---:|---|
| `GillaIntegrity` | `2860` | `115` | `MonoScript` |
| `GillaMoveCheck` | `432` | `115` | `MonoScript` |

These are the only path IDs explicitly recorded from the AssetRipper search-result tables during this pass. Path IDs for the other opened class records were not captured and are intentionally omitted.

For both `GillaIntegrity` and `GillaMoveCheck`, the AssetRipper search-result table returned a matching `MonoScript` row. That is evidence of the script asset. It is not a complete reverse-reference search for every serialized `MonoBehaviour` whose `m_Script` field may point to it. Some `MonoBehaviour` objects have an empty serialized `m_Name`, so filtering by object name alone may not reveal all instances.

### 81.3 Meta/Oculus Device Application Integrity script record

AssetRipper also displayed this distinct script record:

| Field | Observed value |
|---|---|
| `m_Name` | `DeviceApplicationIntegrityClient` |
| `m_ClassName` | `DeviceApplicationIntegrity` |
| `m_AssemblyName` | `Oculus.Platform` |
| `m_Namespace` | `Oculus.Platform` |
| Unity type | `MonoScript` (class ID `115`) |
| `m_ExecutionOrder` | `0` |
| `m_PropertiesHash` | 16 zero bytes |

The difference between `m_Name` and `m_ClassName` is preserved as observed; they should not be silently treated as identical fields. This record complements the previously documented `Oculus.Platform.dll` assembly entry, the `DeviceApplicationIntegrity` strings in `globalgamemanagers.assets`, and the two exported native symbols in `libovrplatformloader.so`.

### 81.4 Interpretation of serialized fields

- Unity class ID `115` identifies a `MonoScript` script asset. Class ID `114` identifies a `MonoBehaviour` component instance. A script asset and a component instance are different serialized object types.
- `m_ClassName` and `m_AssemblyName` identify the managed type and assembly associated with a script record; they do not expose the class's method bodies.
- `m_ExecutionOrder = 0` is the serialized script execution-order field. It is not the same value or mechanism as `RuntimeInitializeOnLoads.json`'s `loadTypes` field. The runtime registry's `Boot`, `Install`, `NoteStart`, `Report`, `Forget`, `Fresh`, and `WatchProbes` entries remain separately documented in section 80.
- `m_Type = 0` appears in the inspected script records. No security meaning is assigned to that value.
- Some inspected `m_PropertiesHash` fields contained non-zero bytes, while others were all zero. No evidence establishes that this field is an anticheat checksum, signature, code hash, or runtime integrity verdict. Do not infer protection strength or tampering from it.
- A `MonoScript` record does not establish whether its class is static, attached to a scene object, invoked at runtime, or linked to a particular service. Those questions require method-body, call-site, or appropriately authorized runtime evidence.
- A serialized `MonoBehaviour` reference is represented through its `m_Script` PPtr (`m_FileID` and `m_PathID`). An isolated pointer must be resolved against the relevant file/collection before attributing the component to a particular script.

### 81.5 Consolidated evidence status

| Question | Current evidence | Status / limitation |
|---|---|---|
| Can AssetRipper read the inspected Unity SerializedFiles after the generation-23 error? | The Nightly GUI loaded data and displayed script records. | Confirmed for the resources actually opened; not proof that every bundle or metadata file was decoded. |
| Are the 26 listed GILLA script assets present? | AssetRipper returned `MonoScript` records with the corresponding `m_ClassName` and `Assembly-CSharp` assembly. | Confirmed script-asset presence; method behavior and runtime use unknown. |
| Are exact path IDs known for `GillaIntegrity` and `GillaMoveCheck`? | AssetRipper search results returned `2860` and `432`, respectively. | Confirmed. |
| Is a Meta Device Application Integrity script asset present? | `DeviceApplicationIntegrity` / `DeviceApplicationIntegrityClient` record in `Oculus.Platform`. | Confirmed script-asset presence; invocation by GILLA not established. |
| Do these records prove a functioning anticheat or an enforcement path? | No method bodies, call sites, server traces, or validated runtime decisions were obtained. | Not established. |

### 81.6 Change log — December 25, 2026

- Recorded the AssetRipper generation-23 compatibility issue and the official Windows x64 Nightly artifact used for the follow-up inspection, including its GitHub artifact ID and reported SHA-256.
- Added 26 GILLA `MonoScript` class names individually checked in AssetRipper, grouped by review area without attributing unverified behavior.
- Recorded the observed path IDs for `GillaIntegrity` (`2860`) and `GillaMoveCheck` (`432`).
- Added the separate Meta/Oculus `DeviceApplicationIntegrity` script record, preserving the observed distinction between `m_Name` and `m_ClassName`.
- Clarified the difference between `MonoScript` (115), `MonoBehaviour` (114), serialized `m_ExecutionOrder`, and the runtime registry's `loadTypes`.
- Documented why `m_PropertiesHash` values and name-based search results must not be interpreted as anticheat checksums or as complete reverse-reference evidence.
- Reaffirmed that script-asset presence does not demonstrate method behavior, runtime invocation, server-side validation, or sanction logic.


## 82. Quest 3S Runtime Snapshot and GILLA Package Audit (December 25, 2026)

This section records read-only ADB and `dumpsys package` observations from the Meta Quest 3S during December 25, 2026. It supplements the earlier static artifact review. The installed APK was **not** pulled and compared during this pass, so these runtime observations must not be silently attributed to the older static APK. No application, kernel, or anticheat code was modified, and no exploit was demonstrated.

### 82.1 Device, firmware, kernel, and security state

| Field | Value observed | Interpretation / limitation |
|---|---|---|
| Device | Meta Quest 3S (user-identified test device) | Model was identified in the investigation context; this query set did not independently verify the model property. |
| Build incremental | `4183210024500610` | Value returned by `ro.build.version.incremental`. |
| Android security patch | `2026-10-08` | Value returned by `ro.build.version.security_patch`; it does not prove that every vendor-specific fix is present. |
| Kernel | `Linux localhost 5.10.252-g3da587732ff5 #1 SMP PREEMPT Mon Dec 7 18:58:02 PST 2026 aarch64 Toybox` | Runtime string returned by `uname -a`. |
| SELinux | `Enforcing` | Policy enforcement was enabled at query time. |
| ADB identity | `uid=2000(shell) gid=2000(shell)`, context `u:r:shell:s0` | The ADB shell session was unprivileged. This does not determine the privilege state of every other process or kernel component. |

### 82.2 Tiramisu / KernelSU log observations

The supplied `logcat -b all` excerpt contained SELinux audit events attributed to `app=tir.am.isu`:

- Repeated `avc: denied { search }` events for the directory `tests` on `dm-55`, labeled `shell_test_data_file`.
- An `avc: denied { ioctl }` event for a pipe/FIFO object (`pipe:[1152864]`).
- Source context `u:r:untrusted_app:s0:c153,c256,c512,c768`, with `permissive=0`.
- Audit loss/rate-limit messages: `audit_lost=3951`, later `audit_lost=3959`, `audit_rate_limit=5`, `audit_backlog_limit=64`, and `rate limit exceeded`.

The same excerpt contained kernel-tagged messages from KernelSU:

```text
KernelSU: newfstatat su->ksud!
KernelSU: faccessat su->ksud!
KernelSU: sys_execve su found
KernelSU: ksu fd installed: 3 for pid ...
KernelSU: ksu fd released
```

These are evidence of KernelSU-related log activity during the captured interval. They do **not** prove that GILLA invoked KernelSU, that GILLA executed in kernel mode, or that a new kernel vulnerability was triggered. The SELinux denials show that the recorded operations from the Tiramisu application context were blocked; they are not proof of a bypass or memory-corruption flaw. Audit-loss counters also mean the supplied excerpt is incomplete.

Other messages in the excerpt (USB ADB FunctionFS reconnects/timeouts, camera/tracking telemetry, `syncboss_spi` warnings, and `FastPrintWriter`/Binder `EPIPE` during a system-server dump) were not linked to GILLA and must not be characterized as exploits without independent reproduction.

### 82.3 GILLA process identity and runtime log filter

The package manager listed `com.playgilla.gilla`. While GILLA was open, ADB returned PID `8924`:

```text
u0_a170  8924  3911  12069908  467280  0  S  com.playgilla.gilla
```

| Field | Observation |
|---|---|
| Package | `com.playgilla.gilla` |
| PID | `8924` |
| Android process UID name | `u0_a170` |
| Parent PID | `3911` |
| VSZ field in supplied `ps -A` output | `12069908` |
| RSS field in supplied `ps -A` output | `467280` |
| Process state | `S` |

The process ran under an Android application UID in this snapshot, not the root UID. This is consistent with the app sandbox. It does not establish that the device lacks a separate root-capable kernel component; the KernelSU log messages must be evaluated independently.

A PID-scoped query was run for `FATAL EXCEPTION`, `AndroidRuntime`, `Fatal signal`, `SIGSEGV`, `SIGABRT`, `ANR`, and `Exception`. It returned no matching lines. This only means that the selected patterns were not present in the available PID-scoped log buffer at query time. It is not proof that GILLA is free of bugs or vulnerabilities and does not replace native tombstone, crash-buffer, or longer-duration runtime review.

### 82.4 Installed GILLA package metadata and build discrepancy

The live device's `dumpsys package com.playgilla.gilla` output reported:

| Field | Live device value |
|---|---|
| `versionName` | `0.1.0` |
| `versionCode` | `515899` |
| `minSdk` | `29` |
| `targetSdk` | `34` |
| `firstInstallTime` | `2026-11-30 16:11:06` |
| `lastUpdateTime` | `2026-12-25 10:08:46` |

**Build identity discrepancy:** the earlier static artifact review documents `versionCode=513271`, while the live device reports `versionCode=515899`. Both report `versionName=0.1.0`, which is not sufficient to establish that they are the same APK. Findings from the earlier static APK remain associated with that artifact until the live base/split APKs are pulled, hashed, signature-checked, and compared.

`targetSdk=34` means the app targets Android API level 34; it does not prove that the headset itself runs Android 14.

### 82.5 Package flags and requested permissions

The package dump reported:

```text
pkgFlags=[ HAS_CODE ALLOW_CLEAR_USER_DATA ]
privatePkgFlags=[ PRIVATE_FLAG_ACTIVITIES_RESIZE_MODE_RESIZEABLE_VIA_SDK_VERSION ALLOW_AUDIO_PLAYBACK_CAPTURE PRIVATE_FLAG_ALLOW_NATIVE_HEAP_POINTER_TAGGING ]
```

The requested permissions in this live package dump were:

- `android.permission.INTERNET`
- `android.permission.ACCESS_NETWORK_STATE`
- `android.permission.RECORD_AUDIO`
- `android.permission.MODIFY_AUDIO_SETTINGS`

The install-permission section reported `INTERNET`, `ACCESS_NETWORK_STATE`, and `MODIFY_AUDIO_SETTINGS` as granted. The runtime-permission section reported `RECORD_AUDIO: granted=true`, with `USER_SET` and user-sensitive flags.

`ALLOW_AUDIO_PLAYBACK_CAPTURE` is recorded as a package/private flag. Its presence alone does not prove that GILLA records, transmits, or exposes audio during a session. Actual playback-capture behavior depends on Android audio-capture policy and application playback configuration.

The live package permission list differs from the older decoded static manifest, which also listed `org.khronos.openxr.permission.OPENXR` and `org.khronos.openxr.permission.OPENXR_SYSTEM`. Verify the installed build's manifest before merging the two sets of findings.

### 82.6 Component-export query — inconclusive

The following filtered query was run:

```powershell
& $adbPath -s $serial shell dumpsys package com.playgilla.gilla |
  Select-String -Pattern 'Activity Resolver Table|Service Resolver Table|Receiver Resolver Table|Provider Resolver Table|exported='
```

It returned only `Activity Resolver Table:`. This filter did **not** provide a complete inventory of activities, services, receivers, or providers, and it did not establish that no components are exported. Component exposure remains **unknown** until the installed APK manifest is decoded and each component's `android:exported`, intent filters, and permission guards are inspected.

### 82.7 Security conclusions and evidence confidence

| Question | Evidence from this pass | Status |
|---|---|---|
| Is the queried device running kernel `5.10.252-g3da587732ff5`? | `uname -a` output | Confirmed for the queried session. |
| Was SELinux enforcing? | `getenforce` output | Confirmed for the queried session. |
| Was the ADB shell root? | `id` reported `uid=2000(shell)` | No; ADB shell was unprivileged. |
| Did KernelSU emit kernel log messages? | KernelSU-tagged messages | Log activity confirmed; exact module state and relationship to GILLA are not established by these lines alone. |
| Did Tiramisu encounter SELinux denials? | `avc: denied` records attributed to `app=tir.am.isu` | Denials confirmed for the recorded operations. |
| Was GILLA running as an app UID? | `ps -A` output for PID `8924` | Confirmed for the captured process snapshot. |
| Did selected GILLA crash patterns appear? | PID-scoped `Select-String` returned no output | No matching lines found in the available buffer; not proof of absence of bugs or vulnerabilities. |
| Does GILLA have an exploitable kernel path? | No exploit, crash reproduction, kernel fault, or vulnerable call path demonstrated | Not established. |
| Can the anticheat be bypassed or fooled? | No controlled, authorized validation or reproducible result | Not established. |
| Are exported Android components absent? | Resolver-table filter returned a heading only | Unknown; query was incomplete. |
| Do earlier static findings apply to live `versionCode=515899`? | Older artifact says `513271`; live package says `515899` | Not established; compare artifacts first. |

**Confirmed vulnerabilities from this runtime pass: zero.** The result is a stronger runtime baseline and a build-identity discrepancy to resolve, not evidence of kernel RCE or an anticheat bypass.

### 82.8 Pending evidence and safe next steps

1. Pull every path returned by `pm path com.playgilla.gilla` (base APK and split APKs) and calculate SHA-256 hashes without modifying the files.
2. Verify signatures and certificate fingerprints with `apksigner verify --print-certs`; compare with an independently obtained official reference build where available.
3. Decode the installed build's binary manifest and inventory all activities, services, receivers, and providers, including export state, intent filters, and required permissions.
4. Keep the installed build (`versionCode=515899`) and the earlier static artifact (`versionCode=513271`) in separate evidence sets until identity and provenance are established.
5. Preserve exact app version, firmware, timestamps, logs, reproduction conditions, and hashes for any reproducible security-relevant behavior; use an authorized disclosure channel.
6. Do not treat KernelSU/Tiramisu logs, class names, permissions, missing log matches, or package flags as proof of a vulnerability. A kernel-level claim requires a reproducible security impact linked to an affected code path.

The scope of this documentation is defensive validation and responsible disclosure. It does not provide instructions for exploiting the kernel, hiding privileged code, or evading GILLA's anticheat.

### 82.9 Change log — December 25, 2026

- Added the Quest 3S runtime baseline: build incremental `4183210024500610`, security patch `2026-10-08`, kernel `5.10.252-g3da587732ff5`, SELinux `Enforcing`, and ADB shell identity `uid=2000(shell)`.
- Recorded Tiramisu-attributed SELinux denials, KernelSU-tagged log activity, and audit rate/backlog loss, with limits on their evidentiary meaning.
- Recorded the GILLA process snapshot (`com.playgilla.gilla`, PID `8924`, UID name `u0_a170`) and the PID-scoped crash-pattern query with no matches.
- Added live package metadata: `versionName=0.1.0`, `versionCode=515899`, `minSdk=29`, `targetSdk=34`, and installation/update timestamps.
- Recorded package flags and four requested Android permissions with their reported grant states.
- Marked the component-export query inconclusive rather than treating a resolver-table heading as proof that components are not exported.
- Flagged the discrepancy between the older static artifact (`versionCode=513271`) and the live installation (`versionCode=515899`); artifact identity and signature comparison remain pending.
- Reaffirmed that no kernel RCE, new kernel vulnerability, or GILLA anticheat bypass was demonstrated in this runtime pass.
