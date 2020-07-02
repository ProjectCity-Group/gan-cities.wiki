# pix2pix_citygenerator module


### class pix2pix_citygenerator.pix2pix_citygen()
Bases: `object`


#### genImage()
generates an image from __input_pic
Return:

> img: an numpy array


#### loadImage(folder: str)
loads an image and returns a numpy array and sets the array to an internal var
Args:

> folder: Folder in which training maps are contained


#### saveImage(img, folder: str)
saves a numpy array to folder
Args:

> img: an numpy array
> folder: Folder for saving the numpy array
