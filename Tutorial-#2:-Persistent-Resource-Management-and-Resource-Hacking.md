In the first tutorial, you stumble upon this line of code:

    add_event(:right, 720, 280, Resource.loaded_images[:rightnav], lambda { ...

You have been told not to think too much about this section of the code:

    Resource.loaded_images[:rightnav]

Now, this is the time to think about it.

Well, before this tutorial, your main method of handling image object is by loading it in the Room's constructor. Although convenient, this has the problem of making the object non-persistent. As soon as you leave the room, the object is gone. If you want to reuse the object for many and many times, you will want to make it persistent. The way to do this is to register the object to the manifest. The manifest can be found in ./lib/resource.rb. To register the object to the manifest, simply add an extra element into this hash:

    @image_load_manifest = {
        :leftnav => "./res/img/leftnav.png",
        :rightnav => "./res/img/rightnav.png"
    }

When the game begins, it will load the image from the path specified in the hash. The result will be available in Resource.loaded_images[the key in manifest]. So if, in the manifest, you add:

    :mileycyrus => "./res/img/doge.png"

You can get the image by using:

    Resource.loaded_images[:mileycyrus]

So now, you can use the image wherever you like. You won't need to reload the object over and over again.

Since we are talking about resources, we may also want to change the title screen and the loading screen. Although I think that my title screen and my loading screen are the best ones ever in the existent, you are free to change them. Simply editing the PNG files title.png and loading.png to get what you want. Note that files must be PNG or you will need to edit the core code which is yucky.
