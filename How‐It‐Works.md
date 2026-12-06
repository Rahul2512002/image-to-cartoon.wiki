# How It Works (Under the Hood)

The cartoon effect is achieved through a 4-step pipeline using OpenCV.

## Step 1: Pre-processing & Resizing
To ensure fast processing, images larger than 1000px (on the longest side) are scaled down proportionally.

## Step 2: Color Smoothing (Bilateral Filter)
We apply `cv2.bilateralFilter` **4 times**.
- **Why?** Unlike a standard Gaussian blur (which blurs everything), the bilateral filter smooths flat regions (like skin or walls) while preserving sharp edges (like the lion's mane or chains).
- **Result:** The image looks "painted" rather than "photographic."

## Step 3: Edge Detection (Adaptive Thresholding)
We convert the image to grayscale, apply a median blur, and then use `cv2.adaptiveThreshold`.
- **Why?** Global thresholding fails when lighting is uneven. Adaptive thresholding looks at small blocks of pixels and decides locally if a pixel is an edge.
- **Result:** We get crisp, ink-like black outlines that act as the "drawing" lines of the cartoon.

## Step 4: Color Quantization (K-Means Clustering)
We use `cv2.kmeans` to reduce the image to **14 distinct colors**.
- **Why?** Real photos have millions of colors. Cartoons have very few. K-Means groups similar colors together, creating "flat" regions of paint.
- **Result:** The gradients disappear, replaced by solid blocks of color.

## Step 5: Recombination
Finally, we use a `cv2.bitwise_and` operation.
- The flat colors are combined with the black edges.
- Where there is an edge (black pixel), the result is black.
- Where there is no edge (white pixel), the flat color shows through.