Resources are quite a simple class. They have 4 functions; `__init__()`, `get()`, `get_path()` and `serialize(path)`.

# Resource class

### Resource.__init__()
To initialize the Resource class, you can pass 4 arguments. They are all optional.

```
data: The data the Resource should store. This can be a Sprite, a Media object, or text.
type: Dummy
path: The path of the file where you got the `data` variable from. You can make it empty, but it's recommended not to as it can mess up some stuff with the rendering. (String)
parameters: Any external parameters that the Resource should know about. (Dictionary)
```

### Resource.get()
This function returns the data stored in the Resource.

### Resource.get_path()
This function returns the file path stored in the Resource.

### Resource.serialize(path)
```
path: The file path of where the data should be saved. (string)
```
This function saves the data that the Resource stores into the `path` argument.

***


# Image
This Resource is the exact same as `Resource`, but used for storing Sprites. This has the same functions as Resource, and do the same thing.
You may get only the image by getting the `image` variable from the Resource. Calling `get()` gives the sprite.


***

# SheetImage
A portion of a spritesheet image. Works just like a regular image resource, but saved differently.

### SheetImage.__init__()
This is the same as all the other Resource init functions, but needs one entry in the `parameters` value.

```
data: The data the Resource should store. This can be a Sprite, a Media object, or text.
type: Dummy
path: The path of the file where you got the `data` variable from. You can make it empty, but it's recommended not to as it can mess up some stuff with the rendering. (String)
parameters: Any external parameters that the Resource should know about. (Dictionary)
parameters["clip"]: A key in the parameters argument that is either 0, or a list with 4 entries. If 0, then nothing will happen. If a list, then the image is cropped into the dimensions of the list. (eg: [x,y,w,h])
```

***

# Media
This Resource is the exact same as `Resource`, but used for storing pyglet Media. This has the same functions as Resource, and it does the same thing.

***

# img_to_sheet(img, clip)
This function turns an Image resource into a SheetImage resource, and returns the result.

```
img:  The Image resource.
clip: The clip parameter to pass into the SheetImage parameters resource. This defaults to 0/keeping the full image.
```