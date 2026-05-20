# RealSense D435 Video Streaming to PICO 4 Ultra

This document describes how to stream Intel RealSense D435 camera data to a PICO 4 Ultra headset using XRoboToolkit.

The workflow is based on `XRoboToolkit-Orin-Video-Sender`, modified to support Intel RealSense D435 on an x86_64 Intel NUC without CUDA or Jetson-specific GStreamer plugins.

## Acknowledgement

This project is based on and inspired by the XRoboToolkit ecosystem and the discussion in:

- https://github.com/XR-Robotics/XRoboToolkit-Unity-Client/issues/6

Special thanks to the XR-Robotics team for the open-source XR teleoperation framework and RealSense integration discussions.

## Overview

The streaming pipeline is:

```text
Intel RealSense D435
        ↓
RealSense SDK / librealsense2
        ↓
OpenCV frame processing
        ↓
GStreamer H.264 encoding
        ↓
TCP video stream
        ↓
PICO 4 Ultra XRoboToolkit Client
```

Two RealSense streaming modes are supported:

| Mode | Input | Output to PICO | Notes |
|---|---|---|---|
| Stereo IR | Infrared 1 + Infrared 2 | 1280x480 grayscale side-by-side | True D435 stereo, black-and-white |
| Color duplicated stereo | RGB color 640x480 duplicated left/right | 1280x480 color side-by-side | Color image, not true stereo |

## Important Notes

D435 has two infrared stereo sensors but only one RGB color camera.

Therefore:

- True stereo uses `Infrared 1 + Infrared 2`, but the image is grayscale.
- Color streaming uses the single RGB frame duplicated as left and right views.
- Color duplicated mode is useful for visual teleoperation, but it does not provide real binocular stereo depth.

## Tested Platform

- Intel NUC13 / x86_64 Ubuntu
- Intel RealSense D435
- PICO 4 Ultra
- XRoboToolkit Debug / Release APK
- GStreamer with `x264enc`
- `librealsense2`

## 1. Install Dependencies

On the Intel NUC / Ubuntu machine:

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  pkg-config \
  libopencv-dev \
  libssl-dev \
  librealsense2-dev \
  librealsense2-utils \
  libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev \
  gstreamer1.0-tools \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav
```

Verify RealSense:

```bash
realsense-viewer
```

Verify GStreamer plugins:

```bash
gst-inspect-1.0 x264enc
gst-inspect-1.0 h264parse
```

If `h264parse` is missing, install the GStreamer plugin packages above again.

## 2. RealSense Sender Behavior

### A. Stereo IR Mode

The sender enables:

```cpp
cfg.enable_stream(RS2_STREAM_INFRARED, 1, 640, 480, RS2_FORMAT_Y8, 30);
cfg.enable_stream(RS2_STREAM_INFRARED, 2, 640, 480, RS2_FORMAT_Y8, 30);
```

Then it creates:

```text
[left IR 640x480 | right IR 640x480] = 1280x480
```

Because `RS2_FORMAT_Y8` is grayscale, the headset image is black-and-white.

### B. Color Duplicated Stereo Mode

The sender enables:

```cpp
cfg.enable_stream(RS2_STREAM_COLOR, 640, 480, RS2_FORMAT_BGR8, 30);
```

Then it creates:

```text
[color RGB 640x480 | color RGB 640x480] = 1280x480
```

This produces a color image in PICO, but both eyes receive the same RGB image.

## 3. GStreamer Encoding on Intel NUC

Do not use Jetson-specific plugins on Intel NUC:

```text
nvvidconv
nvv4l2h264enc
nvv4l2h265enc
```

Use x264 instead:

```text
appsrc name=mysource is-live=true format=time do-timestamp=true block=true \
  caps=video/x-raw,format=BGR,width=1280,height=480,framerate=30/1 ! \
  queue ! videoconvert ! video/x-raw,format=I420 ! \
  x264enc tune=zerolatency speed-preset=ultrafast byte-stream=true key-int-max=15 bitrate=6000 ! \
  h264parse config-interval=1 ! \
  video/x-h264,stream-format=byte-stream,alignment=au ! \
  appsink name=mysink emit-signals=true sync=false max-buffers=1 drop=true
```

`CamBitrate` in `video_source.yml` is in bps, while `x264enc bitrate` is in kbps.

Example conversion:

```text
6000000 bps -> 6000 kbps
```

## 4. Example `video_source.yml`

Add this entry to `/sdcard/Android/data/com.xrobotoolkit.client/files/video_source.yml` on PICO.

### Color 640x480 x2 Mode

```yaml
- name: "RSD435_COLOR"
  camera: "RealSense"
  description: "RealSense D435 Color 640x480 duplicated stereo stream"
  properties:
    - name: "visibleRatio"
      type: "float"
      description: "Visible ratio for the shader"
      value: 0.439464

    - name: "contentRatio"
      type: "float"
      description: "Content ratio for the shader"
      value: 1.704850

    - name: "heightCompressionFactor"
      type: "float"
      description: "Height compression factor for the shader"
      value: 1.333333

    - name: "RawImageRectSize"
      type: "string"
      description: "Size of the RawImage rectangle for the stereo view"
      value: "600x225"

    - name: "CamWidth"
      type: "int"
      description: "Camera width for the video stream"
      value: 1280

    - name: "CamHeight"
      type: "int"
      description: "Camera height for the video stream"
      value: 480

    - name: "CamFPS"
      type: "int"
      description: "Frame rate of the video stream in FPS"
      value: 30

    - name: "CamBitrate"
      type: "int"
      description: "Bitrate of the video stream in bps"
      value: 6000000
```

### Stereo IR Mode

```yaml
- name: "RSD435"
  camera: "RealSense"
  description: "RealSense D435 IR stereo stream"
  properties:
    - name: "visibleRatio"
      type: "float"
      description: "Visible ratio for the shader"
      value: 0.439464

    - name: "contentRatio"
      type: "float"
      description: "Content ratio for the shader"
      value: 1.704850

    - name: "heightCompressionFactor"
      type: "float"
      description: "Height compression factor for the shader"
      value: 1.333333

    - name: "RawImageRectSize"
      type: "string"
      description: "Size of the RawImage rectangle for the stereo view"
      value: "600x225"

    - name: "CamWidth"
      type: "int"
      description: "Camera width for the video stream"
      value: 1280

    - name: "CamHeight"
      type: "int"
      description: "Camera height for the video stream"
      value: 480

    - name: "CamFPS"
      type: "int"
      description: "Frame rate of the video stream in FPS"
      value: 30

    - name: "CamBitrate"
      type: "int"
      description: "Bitrate of the video stream in bps"
      value: 4000000
```

## 5. Push `video_source.yml` to PICO

Install adb on macOS:

```bash
brew install android-platform-tools
```

Check device:

```bash
adb devices
```

Push config:

```bash
adb push video_source.yml /sdcard/Android/data/com.xrobotoolkit.client/files/
```

Verify:

```bash
adb shell cat /sdcard/Android/data/com.xrobotoolkit.client/files/video_source.yml
```

If the folder does not exist, open the PICO XRoboToolkit app once and quit. Then push the file again.

## 6. Build the Sender

Example Makefile target:

```makefile
CXX = g++
APP := OrinVideoSender

SRCS := main_realsense_tcp.cpp
OBJS := $(SRCS:.cpp=.o)

CPPFLAGS := -std=c++11 \
  -I./asio-1.30.2/include \
  -I/usr/include/librealsense2 \
  $(shell pkg-config --cflags opencv4 2>/dev/null || echo "-I/usr/include/opencv4") \
  $(shell pkg-config --cflags gstreamer-1.0 gstreamer-app-1.0 glib-2.0 2>/dev/null || echo "")

CXXFLAGS := -Wall -Wextra -O2 -g

LDFLAGS := -lrealsense2 \
  $(shell pkg-config --libs opencv4 2>/dev/null || echo "-lopencv_core -lopencv_imgproc -lopencv_videoio -lopencv_imgcodecs") \
  $(shell pkg-config --libs gstreamer-1.0 gstreamer-app-1.0 glib-2.0 2>/dev/null || echo "-lgstreamer-1.0 -lgstapp-1.0 -lglib-2.0") \
  -lssl -lcrypto -lpthread

all: $(APP)

%.o: %.cpp
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) -c $< -o $@

$(APP): $(OBJS)
	$(CXX) -o $@ $(OBJS) $(LDFLAGS)

clean:
	rm -f $(APP) $(OBJS)

.PHONY: all clean
```

Build:

```bash
make clean
make
```

## 7. Run the Sender

Recommended mode:

```bash
GST_DEBUG=2 ./OrinVideoSender --listen 0.0.0.0:13579
```

Then in PICO XRoboToolkit Client:

1. Connect to the NUC IP and port `13579`.
2. Select `RSD435_COLOR` for color mode, or `RSD435` for IR stereo mode.
3. Start listening / streaming.

Expected sender log:

```text
Received protocol command: 'OPEN_CAMERA'
Camera config - Width: 1280, Height: 480, FPS: 30, Bitrate: 6000000, type: RealSense
Updated sender target to <PICO_IP>:12345
Connected to server <PICO_IP>:12345
RealSense D435 requested COLOR: 640x480 duplicated x2 => 1280x480 @ 30fps
RealSense D435 actual COLOR: 640x480 duplicated x2 => 1280x480 @ 30fps
Pipeline from command: ... x264enc ... h264parse ...
Starting RealSense D435 color duplicated stereo streaming loop...
Pushed color duplicated stereo frame: 30
Encoded packet count: 30, size: xxxx bytes
Sent encoded packet to <PICO_IP>:12345
```

## 8. Debugging

### Problem: PICO shows `client is not connected`

Check:

1. PICO and NUC are on the same LAN.
2. PICO connects to the NUC IP, not the PICO IP.
3. Sender is launched with:

```bash
./OrinVideoSender --listen 0.0.0.0:13579
```

4. The sender receives `OPEN_CAMERA`.
5. The sender connects back to the PICO IP and port.
6. The sender logs `Encoded packet count` and `Sent encoded packet`.

### Problem: `no such element factory "h264parse"`

Install GStreamer plugins:

```bash
sudo apt install -y \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav
```

Verify:

```bash
gst-inspect-1.0 h264parse
```

### Problem: Pipeline still shows `nvvidconv` or `nvv4l2h264enc`

You are running the old Jetson version.

Check source:

```bash
grep -n "nvvidconv\|nvv4l2\|x264enc" main_realsense_tcp.cpp
```

Rebuild completely:

```bash
make clean
rm -f OrinVideoSender *.o
make
```

Check binary:

```bash
strings ./OrinVideoSender | grep -E "x264enc|nvv4l2|nvvidconv"
```

### Problem: Image is black-and-white

You are using IR stereo mode. This is expected because D435 stereo sensors are infrared grayscale sensors.

Use color duplicated mode if you need color.

### Problem: Color has no stereo depth

This is expected. D435 only has one RGB color camera. The color duplicated mode sends the same RGB frame to both eyes.

## 9. Recommended Workflow

1. Install dependencies on the NUC.
2. Verify D435 with `realsense-viewer`.
3. Verify GStreamer plugins with `gst-inspect-1.0`.
4. Add `RSD435` or `RSD435_COLOR` to `video_source.yml`.
5. Push `video_source.yml` to PICO using adb.
6. Build the sender on the NUC.
7. Run:

```bash
GST_DEBUG=2 ./OrinVideoSender --listen 0.0.0.0:13579
```

8. Open PICO XRoboToolkit Client.
9. Select the RealSense source.
10. Confirm that the sender prints encoded packet logs.

## 10. Resolution Summary

| Mode | RealSense input | Output frame | yml size | Color | True stereo |
|---|---|---|---|---|---|
| IR stereo | IR1 640x480 + IR2 640x480 | 1280x480 | 1280x480 | No | Yes |
| Color duplicated | RGB 640x480 duplicated | 1280x480 | 1280x480 | Yes | No |

