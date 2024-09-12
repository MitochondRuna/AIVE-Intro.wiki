## Blur Masks Marco

### Why Blur the Masks?

In the context of organelle segmentation, blurring the masks plays an important role. Especially when working with biological images that demonstrate real-world structures, things aren't pixelated in the real world context. By implementing a blurring approach, we smoothen out the boundaries, which:

- **Reduces Hard Borders:** 
In high contrast, sharp edges can draw out a clear delineation between segments, which may not accurately reflect the true nature of biological structures. Blurring helps mimic the gradual transitions that are more common in the context of real-world biology, removing artificial borders that generated from pixel-based representations.

- **Minimizes Bias & Improves Comparability:**
If without blurring, segmented images may appear too precise. This can lead to variability in interpretations made by different biologists. Since biological structures are inherently irregular and don't have strict boundaries, the blur approach helps to reduce the influence of individual bias and make manually drawn masks more consistent, which can better reflect the biological variability across different users.

In summary, we attempt to approximate real-world biological conditions better via blurring, remove bias from pixel-based representations, and increase the reliability of manual segmentation across different researchers.