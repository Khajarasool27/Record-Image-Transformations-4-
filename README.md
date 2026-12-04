# Experiment 4: Image Geometric Transformations Using OpenCV
## Name: B.Khaja Rasool
## Reg No: 212224230040
## Aim
To perform geometric transformations on an image using Python and OpenCV, including translation, scaling, shearing, reflection, rotation, and cropping.

## Objectives
- To load and display an input image.
- To translate an image horizontally and vertically.
- To resize an image using scaling factors.
- To perform image shearing using an affine transformation matrix.
- To reflect an image using the OpenCV flip function.
- To rotate an image by a specified angle.
- To crop a selected region from an image.
- To visualize the original and transformed images using Matplotlib.


## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Load the input image using `cv2.imread()`.
4. Display the original image.
5. Perform **translation** by shifting the image 100 pixels horizontally and 50 pixels vertically.
6. Perform **scaling** using horizontal and vertical scaling factors of 5.0 and 2.0.
7. Perform **shearing** using an affine transformation matrix.
8. Perform **reflection** using `cv2.flip()`.
9. Rotate the image by 45 degrees using `cv2.getRotationMatrix2D()`.
10. Crop a region of width 200 pixels and height 150 pixels from the specified coordinates.
11. Display each transformed image using Matplotlib.
12. Stop the program.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Load the image
image = cv2.imread('My_Image.png')

# Display the original image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')
plt.show()

# Step 2: Image Translation
tx, ty = 100, 50
M_translation = np.float32([
    [1, 0, tx],
    [0, 1, ty]
])

translated_image = cv2.warpAffine(
    image,
    M_translation,
    (image.shape[1], image.shape[0])
)

plt.imshow(cv2.cvtColor(translated_image, cv2.COLOR_BGR2RGB))
plt.title("Translated Image")
plt.axis('off')
plt.show()

# Step 3: Image Scaling
fx, fy = 5.0, 2.0

scaled_image = cv2.resize(
    image,
    None,
    fx=fx,
    fy=fy,
    interpolation=cv2.INTER_LINEAR
)

plt.imshow(cv2.cvtColor(scaled_image, cv2.COLOR_BGR2RGB))
plt.title("Scaled Image")
plt.axis('off')
plt.show()

# Step 4: Image Shearing
shear_matrix = np.float32([
    [1, 0.5, 0],
    [0.5, 1, 0]
])

sheared_image = cv2.warpAffine(
    image,
    shear_matrix,
    (image.shape[1], image.shape[0])
)

plt.imshow(cv2.cvtColor(sheared_image, cv2.COLOR_BGR2RGB))
plt.title("Sheared Image")
plt.axis('off')
plt.show()

# Step 5: Image Reflection
reflected_image = cv2.flip(image, 2)

plt.imshow(cv2.cvtColor(reflected_image, cv2.COLOR_BGR2RGB))
plt.title("Reflected Image")
plt.axis('off')
plt.show()

# Step 6: Image Rotation
(height, width) = image.shape[:2]
angle = 45
center = (width // 2, height // 2)

M_rotation = cv2.getRotationMatrix2D(center, angle, 1)

rotated_image = cv2.warpAffine(
    image,
    M_rotation,
    (width, height)
)

plt.imshow(cv2.cvtColor(rotated_image, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image")
plt.axis('off')
plt.show()

# Step 7: Image Cropping
x, y, w, h = 100, 100, 200, 150

cropped_image = image[y:y+h, x:x+w]

plt.imshow(cv2.cvtColor(cropped_image, cv2.COLOR_BGR2RGB))
plt.title("Cropped Image")
plt.axis('off')
plt.show()
```

## output
<img width="635" height="471" alt="image" src="https://github.com/user-attachments/assets/f9f3a3b2-bbed-48b9-ac4a-20a7c63f7bfb" />
<img width="637" height="466" alt="image" src="https://github.com/user-attachments/assets/c6497851-9aac-4453-9ccc-53b14bc7a297" />
<img width="640" height="208" alt="image" src="https://github.com/user-attachments/assets/8b969c92-8032-4015-9a29-2ef02a67eb5a" />
<img width="632" height="465" alt="image" src="https://github.com/user-attachments/assets/49afa8dd-6747-47eb-afd4-42e1beccffe6" />
<img width="630" height="465" alt="image" src="https://github.com/user-attachments/assets/10283d31-348c-44f0-be22-55c5a4808b24" />
<img width="477" height="493" alt="image" src="https://github.com/user-attachments/assets/59066f6a-ef73-4a2f-acd6-1fddfd399609" />
<img width="632" height="502" alt="image" src="https://github.com/user-attachments/assets/8260d64f-fa19-4b4d-858e-0badb04ad4eb" />

## Result
The histogram of the input image was plotted, and histogram equalization was performed on both grayscale and color images. The original and equalized images and their histograms were displayed for comparison. In the color image, equalization was applied to the Value channel in HSV color space to improve contrast while retaining the color information.
