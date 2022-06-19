# Face recognition
Our goal is to implement face recognition on Jetson Nano. Our main considerations are:
- The model should be small enough to run on Jetson Nano.
- The operation speed should be fast and the delay should be low.
- Faces can still be recognized when wearing a mask.

At the beginning, we tried to use the well-known open source package ```face_recongnition```. This package has many users and discussions and can also be installed on Jetson-Nano. However, after we used it, we found that it ran very lag on the Jetson Nano, and it couldn't detect faces with masks. Therefore, we switched to using ```Mediapipe```, although the speed improved a lot, but it still couldn't detects faces with masks.

After a long search, we found a [project](https://github.com/chandrikadeb7/Face-Mask-Detection) on Github. The face detection in it works well even when wearing a mask, and the speed is not slow. At this point, the face detection problem is solved, but we still have the face recognition problem to deal with. Fortunately, the ```face_recognition``` package can still compare the similarity of the faces of two photos even if the face cannot be detected by it, and the speed is quite fast.

In conclusion, in order to implement the application of face recognition, we combine the face detection model of this [project](https://github.com/chandrikadeb7/Face-Mask-Detection) with the face comparison model of the ```face_recognition```.

# Mask Detection
We use the model in this [project](https://github.com/chandrikadeb7/Face-Mask-Detection) on Github to implement mask detection. When we use it, the main problem we encounter is that it use Tensorflow-gpu as default, but Jetson Nano's GPU memory is not enough to run it. We originally planned to give up the function of mask detection. Fortunately, after some exploration, we found that this problem can be solved as long as the program is limited to only the CPU.