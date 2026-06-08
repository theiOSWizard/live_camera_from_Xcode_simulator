# liveCamera_from_xcodeSimulator-main

This repository contains a small two-application Apple-platform system for simulating live camera capture inside an iOS app by streaming frames from a macOS companion app.

- `MacCameraStreamer`: a macOS menu bar application that captures frames from the Mac camera and writes raw BGRA frame data into a memory-mapped file.
- `iCameraSimulation`: an iOS SwiftUI application that reads those frames from shared storage, renders them as a fullscreen live preview, and lets the user capture the current frame into the app UI.

The overall design is intentionally simple: there is no backend, no network transport, and no formal IPC layer beyond a shared file-backed memory mapping.

## Repository Structure

```text
.
├── MacCameraStreamer/
│   ├── MacCameraStreamer.xcodeproj
│   └── MacCameraStreamer/
│       ├── AppDelegate.mm
│       ├── AppDelegate.h
│       ├── SharedCameraBuffer.hpp
│       ├── ViewController.m
│       ├── ViewController.h
│       ├── Info.plist
│       └── MacCameraStreamer.entitlements
├── iCameraSimulation/
│   ├── iCameraSimulation.xcodeproj
│   └── iCameraSimulation/
│       ├── iCameraSimulationApp.swift
│       ├── ContentView.swift
│       ├── CameraStreamReader.swift
│       └── Assets.xcassets
└── LICENSE
```

## Project Overview

`MacCameraStreamer` acts as the frame producer. It opens the system camera with `AVFoundation`, converts each captured frame into 32-bit BGRA pixel data, and copies that data into a shared memory region implemented with `open`, `ftruncate`, and `mmap`.

`iCameraSimulation` acts as the frame consumer. It opens the same memory-backed file in read-only mode, polls it on a background thread, converts each raw frame into a `UIImage`, and publishes the latest frame into SwiftUI so it can be displayed live.

Conceptually, the flow is:

1. macOS app starts.
2. User enables streaming from the menu bar item.
3. macOS app captures frames and writes them into a shared buffer.
4. iOS app opens a camera-style fullscreen view.
5. iOS app reads the buffer about 30 times per second and updates the preview.
6. User taps capture, and the latest frame is returned to the main screen.

## Core Components

### macOS: `MacCameraStreamer`

#### `AppDelegate.mm`
This is the main control layer for the macOS app.

Responsibilities:

- Initializes the shared buffer on app launch.
- Creates the menu bar status item and menu actions.
- Lazily creates and starts the `AVCaptureSession`.
- Receives camera sample buffers through `AVCaptureVideoDataOutputSampleBufferDelegate`.
- Throttles writes to roughly 30 FPS.
- Copies each frame into shared memory on a dedicated serial queue.
- Stops the session and cleans up mapped memory on quit or app termination.

Key methods:

- `applicationDidFinishLaunching:`: sets up the memory-backed buffer, write queue, and status bar UI.
- `toggleCamera:`: starts or stops the capture session.
- `setupSession`: configures `AVCaptureSession`, camera input, and video data output.
- `captureOutput:didOutputSampleBuffer:fromConnection:`: receives frames from AVFoundation and writes frame data asynchronously.
- `applicationWillTerminate:` and `quitApp:`: stop capture and release shared resources.

Architectural notes:

- Uses the Cocoa App Delegate pattern.
- Uses AVFoundation delegate callbacks for streaming input.
- Uses a producer pattern: camera capture produces frames, then a serial write queue persists them into shared memory.
- No dependency injection or service container is present; dependencies are created inline and owned by `AppDelegate`.

#### `SharedCameraBuffer.hpp`
This is the low-level memory-sharing utility.

Responsibilities:

- Opens or creates the file used as the backing store.
- Resizes it to one full frame with `ftruncate`.
- Maps it into memory with `mmap`.
- Writes raw frame bytes into the mapped region.
- Cleans up file descriptors and mappings on shutdown.

Key API:

- `initialize(bool isWriter, const char* filePath)`
- `writeFrame(const uint8_t* data)`
- `cleanup()`

Architectural notes:

- This is effectively a tiny shared-memory abstraction.
- Frame shape is fixed by compile-time constants:
  - `WIDTH = 1280`
  - `HEIGHT = 720`
  - `CHANNELS = 4`
  - `FRAME_SIZE = WIDTH * HEIGHT * CHANNELS`

#### `ViewController.m`
This file currently contains only the default storyboard-backed controller stub and does not participate in the runtime camera flow.

### iOS: `iCameraSimulation`

#### `iCameraSimulationApp.swift`
This is the SwiftUI application entry point.

Responsibilities:

- Launches the app.
- Creates the main `WindowGroup`.
- Sets `ContentView` as the root view.

Architectural notes:

- Uses the standard SwiftUI `@main` application pattern.

#### `ContentView.swift`
This file contains the user-facing UI and the lightweight camera workflow.

Key views:

- `ContentView`
  - Shows either the last captured image or a placeholder.
  - Presents the camera screen as a fullscreen cover.
- `CameraCaptureView`
  - Owns a `@StateObject` instance of `CameraStreamReader`.
  - Displays the latest streamed frame full-screen.
  - Exposes an `onCapture` callback that returns the current image to `ContentView`.

Responsibilities:

- Launches the simulated camera UI.
- Renders the live frame stream.
- Captures the latest image when the user taps the shutter button.
- Dismisses the fullscreen camera view and updates parent state.

Architectural notes:

- Uses unidirectional SwiftUI state flow:
  - `CameraStreamReader` publishes `latestImage`
  - `CameraCaptureView` renders it
  - `onCapture` passes the final image back up to `ContentView`
- Uses closure-based callback communication instead of a coordinator or service layer.

#### `CameraStreamReader.swift`
This is the iOS-side frame consumer and decoder.

Responsibilities:

- Opens the shared file path in read-only mode.
- Maps the file into memory.
- Polls frame bytes on a background queue until cancelled.
- Converts raw BGRA bytes into `CGImage` and then `UIImage`.
- Publishes the latest image on the main thread for SwiftUI rendering.
- Cleans up the mapping and file descriptor when stopped.

Key methods:

- `startReading()`
- `stopReading()`
- `cleanup()`
- `imageFromBGRAData(_:)`

Architectural notes:

- Uses `ObservableObject` with `@Published` state.
- Follows a reader/poller pattern rather than event-driven notifications.
- No injected configuration or abstraction layer is present; dimensions and the file path are hard-coded in the class.

## Component Interactions

### Data Flow

The system has a single primary data pipeline:

1. `AVCaptureSession` emits camera frames inside `MacCameraStreamer`.
2. `AppDelegate` receives frames via `captureOutput:didOutputSampleBuffer:fromConnection:`.
3. The raw pixel buffer is copied into heap memory and dispatched to `writeQueue`.
4. `SharedCameraBuffer::writeFrame` copies the bytes into the memory-mapped file and calls `msync`.
5. `CameraStreamReader` in the iOS app polls the same backing file.
6. The reader converts the raw BGRA bytes into a `UIImage`.
7. `latestImage` is published to SwiftUI.
8. `CameraCaptureView` renders the frame; `ContentView` stores the chosen capture.

### Control Flow

- macOS app launch initializes the shared buffer, but camera capture does not start until the user clicks the menu bar action.
- iOS app launch shows `ContentView`; frame reading does not start until `CameraCaptureView` appears.
- `CameraCaptureView.onAppear` starts the polling loop.
- `CameraCaptureView.onDisappear` sets cancellation so the polling loop can exit and release resources.
- The shutter button takes a snapshot of the latest decoded frame already in memory; there is no separate capture API.

### Communication Mechanisms

- Inter-process communication is file-backed shared memory via POSIX APIs.
- In-process communication on macOS uses delegate callbacks plus GCD serial queues.
- In-process communication on iOS uses `ObservableObject`, `@Published`, SwiftUI view state, and a closure callback.

### Dependency Injection / Services

There is no dependency injection framework or service container in this codebase.

- `AppDelegate` constructs and owns `AVCaptureSession`, queues, and `SharedCameraBuffer` directly.
- `CameraCaptureView` constructs and owns `CameraStreamReader` directly via `@StateObject`.
- Shared behavior is encapsulated in helper types rather than injected protocols.

## Deployment Architecture

## Build Targets

- macOS app: `MacCameraStreamer`
- iOS app: `iCameraSimulation`
- Test targets:
  - `iCameraSimulationTests`
  - `iCameraSimulationUITests`

## Platform Requirements

From the Xcode project settings:

- macOS deployment target: `15.1`
- iOS deployment target: `18.1`
- Swift version: `5.0` for the iOS target

## External Dependencies

There are no third-party package dependencies in the repository.

The project relies on Apple system frameworks only:

- macOS:
  - `Cocoa`
  - `AVFoundation`
- iOS:
  - `SwiftUI`
  - `Foundation`
  - Core Graphics / UIKit types used through Swift imports

## Required Environment

To build and run the full workflow, you need:

- Xcode with support for:
  - modern SwiftUI/iOS SDKs
  - macOS 15.1 target builds
  - iOS 18.1 simulator or compatible device builds
- A Mac with camera access for the macOS companion app
- Appropriate camera permission approval for `MacCameraStreamer`

The codebase does not define separate dev, staging, or production environments. It is a local-development style setup intended to run both apps on the same machine.

## Build and Run

### Option 1: Use Xcode

1. Open [MacCameraStreamer.xcodeproj](/Users/jagadishpaul/Desktop/liveCamera_from_xcodeSimulator-main/MacCameraStreamer/MacCameraStreamer.xcodeproj).
2. Build and run the `MacCameraStreamer` target.
3. Grant camera permission if prompted.
4. Use the menu bar camera icon to start streaming.
5. Open [iCameraSimulation.xcodeproj](/Users/jagadishpaul/Desktop/liveCamera_from_xcodeSimulator-main/iCameraSimulation/iCameraSimulation.xcodeproj).
6. Build and run the `iCameraSimulation` target in the iOS Simulator or an iOS runtime environment used for development.
7. Tap `Open Camera` in the iOS app to begin reading the shared frame buffer.

### Option 2: Build with `xcodebuild`

Example build commands:

```bash
xcodebuild -project MacCameraStreamer/MacCameraStreamer.xcodeproj -scheme MacCameraStreamer build
xcodebuild -project iCameraSimulation/iCameraSimulation.xcodeproj -scheme iCameraSimulation -sdk iphonesimulator build
```

## Infrastructure / Packaging

- No server infrastructure
- No cloud resources
- No Docker or containerization
- No CI/CD configuration checked into the repository
- No release packaging scripts beyond the Xcode projects themselves

## Runtime Behavior

### Initialization

#### macOS startup

- `applicationDidFinishLaunching:` resolves the buffer path with `SharedBufferPath()`.
- `SharedCameraBuffer.initialize(...)` prepares the mapped frame file.
- A serial `writeQueue` is created for frame writes.
- A status bar item with Start/Stop/Quit actions is registered.

#### iOS startup

- `iCameraSimulationApp` creates `ContentView`.
- `ContentView` stays idle until the camera modal is opened.
- When `CameraCaptureView` appears, it starts the reader loop.

### Request / Response Model

This application is not request/response driven in the network or web sense. Instead, it behaves as a continuous producer-consumer pipeline:

- Producer: macOS camera capture
- Transport: memory-mapped file
- Consumer: iOS frame reader
- UI response: SwiftUI updates and capture callback

The closest thing to a request is the user tapping `Open Camera`, which starts the reader side, and tapping the shutter button, which returns the current `latestImage` back to `ContentView`.

### Business Workflow

The main workflow is:

1. Start the macOS streamer.
2. Enable capture from the menu bar.
3. Open the iOS simulated camera screen.
4. Observe live preview frames from the shared buffer.
5. Capture the current frame.
6. Display the captured frame in the main iOS screen.

### Concurrency Model

- macOS:
  - AVFoundation delivers frames on a dedicated serial capture queue.
  - Shared memory writes are serialized on `writeQueue`.
- iOS:
  - Frame polling runs on a global background queue.
  - UI updates are marshalled back to the main queue.

### Error Handling

Error handling is lightweight and mostly log-based:

- If the shared buffer cannot be created on macOS startup, the app logs an error and exits.
- If no camera is found or camera input creation fails, the macOS app logs the issue and skips starting capture.
- If the iOS app cannot open or map the shared file, it logs the error and stops reading.
- There is no retry strategy, surfaced user error UI, or structured recovery flow.

### Background Tasks / Long-Running Work

- The macOS app performs continuous camera capture while streaming is enabled.
- The iOS app performs continuous polling while the camera view is visible.
- There are no scheduled background jobs, database workers, or remote task processors.

## Current Technical Characteristics

- Fixed frame resolution: `1280x720`
- Fixed pixel format: `BGRA`
- Approximate refresh target: `30 FPS`
- Local-only runtime architecture
- Shared-memory style transport instead of sockets or IPC frameworks
- Minimal test coverage; current test targets contain default Xcode template tests rather than workflow-specific coverage

## Notes for Developers

- The two applications are loosely coupled by a shared file path and a fixed frame format contract.
- In the current source, the writer and reader do not use the same literal path:
  - macOS writer: `~/camera_shared_buffer` via `SharedBufferPath()` in `AppDelegate.mm`
  - iOS reader: `/Users/jagadishpaul/Library/Containers/com.jagadish.ai.MacCameraStreamer/Data/camera_shared_buffer` in `CameraStreamReader.swift`
- The frame reader assumes width, height, channel count, and byte order match the writer exactly.
- The project currently uses direct object ownership and framework callbacks rather than layered services, repositories, or injected interfaces.
- The app is best understood as a prototype or local utility for simulator camera substitution rather than a multi-environment production system.

## License

This project is licensed under the MIT License. See [LICENSE](/Users/jagadishpaul/Desktop/liveCamera_from_xcodeSimulator-main/LICENSE).
