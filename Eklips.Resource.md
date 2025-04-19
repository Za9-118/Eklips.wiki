This is the class that loads every resource in the package folder on engine startup (images, audio, zipfiles, JSON files, etc..)
Most functions here will save their outcome to memory to make it faster to remake them again. Remaking the same object is usually not a good idea. But so am i. 

 - ## Eklips.Resource.RenderText(`text, size, font, color`)
     Render text as a Surface. It also includes newline support.

     ```
     text = A string that is the text to be displayed. (REQUIRED)
     size = The size of the rendered text. (Optional, Default = 40)
     font = The font of the rendered text. (Optional, Default = Depends on config)
     color = the RGB color of the rendered text. (Optional, Default = (255, 255,255))
     ```

 - ## Eklips.Resource.Spritesheet(`name`)
     Returns a list of filenames of the spritesheet `name` that are in the `data/sheet` folder and `media/sheet` folder.

     ```
     name = The name of the spritesheet.
     ```
        
 - ## Eklips.Resource.get_font(`font, size`)
     Used by `Eklips.Resource.RenderText`. There is no point to use this function.

     It returns a font object of the font `font` and of size `size`.

     ```
     font = A string or None bool that is the font of the returned font object (REQUIRED)
          = The size of the font object. (REQUIRED)
            ```
        
 - ## Eklips.Resource.Load(`asset`)
     Load the provided filename into memory for later use.

     ```
     asset = A string that is the filename of the asset. (REQUIRED)
     ```