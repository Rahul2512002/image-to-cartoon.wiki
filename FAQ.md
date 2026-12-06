# Frequently Asked Questions

**Q: Does this use Deep Learning (AI)?**
A: No. This is a classic Computer Vision technique using OpenCV. It's fast and runs on any CPU without a GPU. Deep learning cartoonizers (like AnimeGANv2) produce different results but require PyTorch/TensorFlow.

**Q: Can it process videos?**
A: Not out of the box. You could modify the script to loop through video frames using `cv2.VideoCapture`, but it would be very slow without optimization.

**Q: Does it work on portraits?**
A: Yes, but for faces, it's recommended to increase `K` (to ~20) to preserve facial features like eyes and lips.

**Q: Can I use this commercially?**
A: Yes, the project is open-source. However, you are responsible for ensuring you have the rights to the images you process.