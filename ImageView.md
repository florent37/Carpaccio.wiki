#Use ImageViewController

```xml
<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.ImageViewController;
        ">

        <ImageView
             android:tag="
                 MY_IMAGEVIEW_ACTIONS
             " />
</com.github.florent37.carpaccio.Carpaccio>
```

#Load with Url

Usage : **url(imageUrl)**

```xml
<ImageView
      android:tag="
              url(http://i.imgur.com/DvpvklR.png)
      " />
```

![url](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/url_small.png)

##Usage with DataMapping

It can be used with DataMapping

```xml
<ImageView
      android:tag="
              url($user.image)
      " />
```

##Preview on Android Studio

Usage : **enablePreview();url(imageUrl);**

```xml
<ImageView
       android:tag="
                enablePreview();
                url(http://i.imgur.com/DvpvklR.png);
       " />
```

This operation can slow down your Android Studio !

![url](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/preview_image_url_small.png)

You can set a specific image preview Url

```xml
<ImageView
     android:tag="
        enablePreview();
        previewUrl(http://i.imgur.com/DvpvklR.png);
        url($user.image);
     " />
```

##Customisation

###KenBurns
Usage : **kenburns()**

```xml
<ImageView
      android:tag="
           kenburns();
           url(http://i.imgur.com/DvpvklR.png);
      " />
```

[![Video](http://share.gifyoutube.com/vpMYjp.gif)](https://youtu.be/4b84gswKGkA)

###Make your ImageView circle

Usage : **circle()**

```xml
<ImageView
      android:tag="
           circle();
           url(http://i.imgur.com/DvpvklR.png);
      " />
```

![circle](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/circle_small_2.png)

###Blur

You can blur an ImageView

Usage :
* **willBlur()** if use url(www...)
* **blur()** else

```xml
<ImageView
      android:tag="
           willBlur();
           url(http://i.imgur.com/DvpvklR.png);
      " />

<ImageView
      android:src="@drawable/my_image"
      android:tag="
           blur()
      " />
```

![blur](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/blur_small.png)

###GreyScale

Usage :
* **willGreyScale()** if use url(www...)
* **greyScale()** else

```xml
<ImageView
      android:tag="
           willGreyScale();
           url(http://i.imgur.com/DvpvklR.png);
      " />

<ImageView
      android:src="@drawable/my_image"
      android:tag="
           greyScale()
      " />
```

![greyscale](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/greyscale_small.png)

###AnimateMaterial

Display your image with a material animation
Usage : **animateMaterial(duration)**

```xml
<ImageView
      android:tag="
           animateMaterial(6000);
           url(http://i.imgur.com/DvpvklR.png);
      " />
```

[![Video](http://share.gifyoutube.com/mGz9OZ.gif)](https://youtu.be/A0eyvpNh5wM)