Our goal is to implement face recognition on Jetson Nano. Our main considerations are:
- The model should be small enough to run on Jetson Nano.
- The operation speed should be fast and the delay should be low.
- Faces can still be recognized when wearing a mask.

At the beginning, we tried to use the well-known open source package ```face_recongnition```. This package has many users and discussions and can also be installed on Jetson-Nano. However, after we used it, we found that it ran very lag on the Jetson Nano, and it couldn't detect faces with masks. Therefore, we switched to using ```Mediapipe```, although the speed improved a lot, but it still couldn't detects faces with masks.

After a long search, we found a [project](https://github.com/chandrikadeb7/Face-Mask-Detection) on Github. The face detection in it works well even when wearing a mask, and the speed is not slow.

# Face Detection
# Mask Detection
# Face Comparison