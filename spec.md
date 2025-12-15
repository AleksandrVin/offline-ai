# Project Specification: Android Multimodal LLM PoC

**Type:** Proof of Concept (PoC)  
**Target:** Android (ARM64)  
**Hardware Acceleration:** GPU (MediaPipe)  
**Language:** Kotlin  
**UI Framework:** Jetpack Compose  

---

## 1. Configuration Strategy (Single Source of Truth)
All application constants, model parameters, and hardware settings must be centralized in a single object. No hardcoded values allowed in UI or Logic layers.

### `AppConfig.kt`

```kotlin
object AppConfig {
    // Filesystem & Model
    const val MODEL_FILENAME = "gemma-3n-multimodal.bin"
    const val MODEL_PATH = "/data/local/tmp/" // ADB Sandbox path
    const val INFERENCE_DEVICE = LlmInference.Backend.GPU // STRICTLY GPU

    // Generation Parameters
    const val MAX_TOKENS = 1024
    const val TEMPERATURE = 0.7f
    const val RANDOM_SEED = 42

    // Input Constraints
    const val INPUT_IMAGE_SIZE = 1024 // Max dimension for downscaling
    const val DEFAULT_PROMPT = "Describe this image in detail."
}
```

---

## 2. Technical Stack
### **Build System:** Gradle (Kotlin DSL) with Version Catalogs.
* **NDK Version:** r27b (or latest stable).
* **Dependencies:**
* **Core AI:** `com.google.mediapipe:tasks-genai` (Latest Stable).
* **UI:** Jetpack Compose (Material 3).
* **Image Loading:** Coil (Compose optimized).
* **Concurrency:** Kotlin Coroutines & Flow.
* **Architecture:** MVVM (Model-View-ViewModel).



### `libs.versions.toml` (Specification)
```toml
[versions]
agp = "latest"
kotlin = "latest"
mediapipe = "latest"
coil = "latest"

[libraries]
mediapipe-genai = { group = "com.google.mediapipe", name = "tasks-genai", version.ref = "mediapipe" }
coil-compose = { group = "io.coil-kt", name = "coil-compose", version.ref = "coil" }
androidx-lifecycle-runtime = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version = "latest" }

```

---

## 3. Feature Requirements
### A. Performance Statistics (Header)
A persistent status bar at the top of the screen displaying real-time metrics:

1. **Tokens/Min:** Calculated from generation speed.
2. **Process Time:** Total inference duration (ms).
3. **Image Size:** The resolution of the processed bitmap (e.g., `1024x768`).
4. **Memory:** Native Heap usage (`Debug.getNativeHeapAllocatedSize()`).
5. **Hardware:** Static label showing "GPU" (from Config).

### B. Media Selection
**Permission:** Request `READ_MEDIA_IMAGES` or `READ_EXTERNAL_STORAGE` at runtime.
* **Picker:** Use Android System Photo Picker (`PickVisualMedia`).
* **Preview:** Display selected image.
* **Processing:**
* Load URI -> Convert to Bitmap.
* **Crucial:** Downscale Bitmap to `AppConfig.INPUT_IMAGE_SIZE` (maintain aspect ratio) to prevent crashes.
* Convert to MediaPipe `MPImage`.



### C. Prompt & Control* 
**Input Field:** Editable text area pre-filled with `AppConfig.DEFAULT_PROMPT`.
* **Start Button:**
* Text: "RUN INFERENCE".
* State: **Disabled** if model is initializing OR no image selected.
* State: **Loading** (Spinner) during generation.



### D. Inference Engine* 
**Initialization:** Load model strictly from `AppConfig.MODEL_PATH`.
* **Method:** Use `LlmInference.generateResponseAsync()` for streaming output.
* **Error Handling:** Catch `IllegalStateException` (e.g., GPU driver issues) and display a user-friendly Snackbar.

---

## 4. Architecture###`InferenceManager` (Singleton)* 
**Responsibility:** Manage the MediaPipe `LlmInference` instance.
* **API:**
* `init()`: Loads model from `AppConfig` path.
* `generate(image: Bitmap, prompt: String): Flow<String>`: Emits partial results.



### `MainViewModel`* 
**State (`UiState`):**
* `stats`: Data class (tps, ram, time).
* `outputLog`: String (accumulated response).
* `isLoading`: Boolean.
* `error`: String? (for Snackbar).


* **Logic:**
* Updates RAM usage stats on a 1-second timer loop during inference.
* Calculates inference time by tracking start/end timestamps.



---

## 5. UI Layout Specification (`MainScreen.kt`)
**Root:** `Scaffold` or `Column` (Fill Max Size).

1. **Top Section:** `StatsRow`
* `Row` with `Arrangement.SpaceBetween`.
* Small, Monospace Font.
* Content: `TPS: 0` | `Time: 0ms` | `RAM: 0MB` | `GPU`


2. **Middle Section:** `ImageArea` (Weight: 1.0)
* `Box` containing `AsyncImage` (Coil).
* If null: Show "Select Image" Button (Center).
* If not null: Show Image (Fit Center) + "Change" Icon (Top Right).


3. **Bottom Section:** `ControlArea`
* `OutlinedTextField`: Max Lines = 3, Label = "Prompt".
* `Spacer`: 16dp.
* `Button`: Fill Width, Height 56dp.


4. **Overlay:** `LogBottomSheet` or `ScrollableText`
* Visible below Prompt or as a semi-transparent overlay on the image to show streaming text.



---

## 6. Development & Test Workflow
**1. ADB Setup (Pre-requisite):**
Push the model file to the device before running.

```bash
adb push gemma-3n-multimodal.bin /data/local/tmp/

```

**2. Runtime:**

* App checks for Model existence at `AppConfig.MODEL_PATH`.
* If missing -> Show UI Error: "Model not found in /data/local/tmp/".