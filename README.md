# AnyFlow Wan2.1 1.3B inference samples

The two clips are from a paired run using the [published checkpoint revision](https://huggingface.co/nvidia/AnyFlow-Wan2.1-T2V-1.3B-Diffusers/tree/4c2ec05c7fa4dbafbca131ad32430905c7ff2974), identical initial latents, FP32 UMT5, and Torch SDPA. Both are 832×480, 81 frames, 16 FPS, and four steps at seed 42. The JPEGs show the frame at 2.5 seconds.

- `fastvideo.mp4`: native FastVideo output.
- `diffusers.mp4`: Diffusers 0.41.0 reference output.

Mean MS-SSIM is 0.9833; the lowest per-frame MS-SSIM is 0.9744.

```text
5b1634228c102f42a262bcba715211ef98b4472b4847c4d4c0b8c41d797edfb5  fastvideo.mp4
cedc2fc9c3ce3d6f1a66355cd71c847063802b0c906aafa89a51aed2d0485905  diffusers.mp4
```
