In this project I used Python and OpenCV to create a "magic" invisibility cloak just like in Harry Potter! 🪄
It works by first taking a photo of my empty room (the background) and then using color detection to find a specific color—like a red cloth—in the video. 🔴
The code creates a "mask" to cut out that color and fills the empty space with the background pixels it saved earlier, making the cloak look transparent. 👻
By using HSV color filtering and some digital cleaning, it smoothly swaps the pixels in real-time to hide anything behind the cloth! ✨

How It Works
The project follows a four-step computer vision pipeline:

Background Capture: The script first records several frames of the empty scene to establish what the "invisible" view should look like.

Color Detection (HSV): It converts the video frames from BGR to HSV color space. This makes it easier to isolate the red color of the cloak despite changes in lighting or shadows.

Mask Generation: A mathematical mask is created to identify every red pixel. We apply Morphological Transformations (Opening and Dilation) to remove noise and ensure the edges of the cloak are smooth.

The "Magic" Swap: * Part A: We extract the background pixels corresponding to the cloak's location.

Part B: We keep the rest of the live video pixels where the cloak is not present.

Result: The two parts are merged to create the illusion of transparency.

🛠️ Key Features
HSV Color Segmentation: Highly accurate red color detection using dual-range masking (detecting both light and dark red)

Video Processing: Works with local .mp4 files for high-quality post-processed results.

📦 Prerequisites
Python 3.x

OpenCV (pip install opencv-python)

NumPy (pip install numpy)
