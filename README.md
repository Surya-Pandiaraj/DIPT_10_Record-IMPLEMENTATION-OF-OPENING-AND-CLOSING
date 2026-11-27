### NAME: SURYA P <br>
### REG NO: 212224230280 <br> 
### Date: 27/11/2026

## EX. No. 10 : RECORD IMPLEMENTATION OF OPENING AND CLOSING

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
   
## Algorithm:
### Step1:
Import the necessary packages

### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing operation

 
## Program:

### NAME : Surya P
### REF NO : 212224230280
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Surya 212224230280', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')
# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')

```

## Output:

### Display the input Image
<img width="700" height="557" alt="image" src="https://github.com/user-attachments/assets/a3b3fa2c-312f-431a-886a-61c975f5daa3" />


### Display the result of Opening
<img width="691" height="566" alt="image" src="https://github.com/user-attachments/assets/b9367711-159f-4ea8-96c1-69d66323429c" />


### Display the result of Closing
<img width="683" height="567" alt="image" src="https://github.com/user-attachments/assets/a2811d75-2dfd-4b6e-9ffc-69b8b99ce472" />



## Result:
Thus the Opening and Closing operation is used in the image using python and OpenCV.
