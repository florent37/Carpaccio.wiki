#Use TextViewController

```xml
<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.TextViewController;
        ">

        <TextView
             android:tag="
                 MY_TEXTVIEW_ACTIONS
             " />
</com.github.florent37.carpaccio.Carpaccio>
```

#Set a custom Font

TextViewController can set a custom font (from assets/fonts/) to a TextView

**WORKS WITH ANDROID STUDIO PREVIEW !!!**

![font](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/custom_font_small.png)

Usage : **font(fontName)**

```xml
<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.TextViewController;
        ">

        <TextView
             android:tag="
                 font(Roboto-Light.ttf)
             "/>
</com.github.florent37.carpaccio.Carpaccio>
```

#Data Binding

TextViewController can set a text with data binding

Usage : **setText($variable)** or **setText($variable.function())**

```xml
<TextView
     android:tag="
         setText($user) //call user.toString()
     "/>

<TextView
     android:tag="
         setText($user.getName())
     "/>

<TextView
     android:tag="
         setText($user.getCity().getName())
     "/>
```

##Minify

You can minify your calls

```xml
<TextView
     android:tag="
         setText($user.name)
     "/>

<TextView
     android:tag="
         setText($user.city.name)
     "/>
```

#Set text from android:text

Or directly on the android:text

Usage : **android:text="$variable"**

```xml
<TextView
     android:text="$user"/>
```



#Lorem Ipsum

Fill your TextView with a Lorem Ipsum

Usage : **lorem()**

```xml
<TextView
     android:tag="
              lorem()
          "/>
```