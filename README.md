# NCNN Android YOLOv5 App

This is a fully working Android app running **YOLOv5** offline on mobile using **NCNN** with Vulkan acceleration.  
It uses the **nihui/ncnn-android-yolov5** repo as base and is packaged for modern Android Studio.

---

## Features

- Real-time object detection on Android devices
- Uses NCNN for fast CPU/GPU inference
- Vulkan acceleration for supported devices
- Works fully offline (no internet required)
- Camera preview with bounding boxes and labels

---

## Requirements

- **Android Studio** (Flamingo or newer recommended)  
- **NDK** installed (for building C++/JNI code)  
- Android device running **Android 9+**  
- USB debugging enabled for device deployment

---

## Getting Started

### 1. Clone this repository

```bash
git clone https://github.com/abigit240/ncnn-android-yolov5-android9.git
cd ncnn-android-yolov5-android9
```

### 2. Open in Android Studio

File → Open → select project folder

Wait for Gradle sync

### 3. Connect your Android device

Enable Developer Options → USB Debugging

Allow installs from USB

### 4. Run the app

Click Run ▶ in Android Studio

App will build APK, install, and launch

### Notes

The prebuilt NCNN Vulkan libraries are included in app/src/main/jni/ncnn-20201218-android-vulkan

App uses the default YOLOv5s model included in the repo

To replace with your own model later, place converted NCNN files in app/src/main/assets/

### Troubleshooting

If APK fails to install: disable Play Protect and “Verify apps over USB”

Gradle build errors: remove archivesBaseName from app/build.gradle

For low-end devices, reduce camera resolution or disable Vulkan for stability

### License

MIT License (same as nihui/ncnn-android-yolov5)
