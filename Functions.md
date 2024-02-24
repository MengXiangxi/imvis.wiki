Before start, I assume the the package has been imported by 

```python
import imvis as iv
```

# Visualizing

## Scrolling through slices of the 3D volume

Visualizing 3D images on the screen often interrupts the development workflow. To provide an in-situ solution, I am presenting the `imagesc3s()` function, using an interactive `matplotlib` canvus and let the users scroll through slices in a volume. This UI simulates using a vendor-provided workstation or a third-party DICOM viewer.

Here is an example:

```python
import SimpleITK as sitk
import numpy as np

img = sitk.ReadImage("/path/to/nifti")
imarray = sitk.GetArrayFromImage(img)
mip_array = np.zeros((36, imarray.shape[0], imarray.shape[1]))
for i in range(0, 360, 10):
    mip_array[int(i/10),:,:] = iv.mipz(imarray, i)
iv.imagesc3s(mip_array, [0, 10])
```

A dialog box will pop up like this:

![imagesc3s: scroll](https://github.com/MengXiangxi/imvis/raw/main/resources/imagesc3s_window.png)

And you can scroll through the slices using the middle mouse wheel.

## Navigate through slices using a slider bar

In cases where scrolling is not possible (e.g. in a Jupyter notebook), the alternative version `imagesc3slider()` can be used. It allows to scroll through the slices of a 3D image using a slider. When using Jupyter notebook, the `matplotlib` backend can be changed to `tk` or `qt` to enable scrolling. This can be done using the following magic command.

```python
%matplotlib tk
iv.imagesc3slider(img)
```

![imagesc3slider: slide](https://github.com/MengXiangxi/imvis/raw/main/resources/imagesc3slider_window.png)

Slide the bar to nevigate through slices.

# DICOM processing