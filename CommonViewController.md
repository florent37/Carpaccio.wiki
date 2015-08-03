#Use CommonViewController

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

Bind a RecyclerView (see Wiki/RecyclerView)

Usage :

* **adapter(listMappedName,cellLayoutName)**

```xml
<android.support.v7.widget.RecyclerView
     android:layout_width="match_parent"
     android:layout_height="match_parent"

     android:tag="
         adapter(user,R.layout.cell_user)
     "
     />
```

#Replace a view

You can replace by another View class
_This method is used for ImageViewController methods like kenburns() which replace by `https://github.com/flavioarfaria/KenBurnsView`_

```xml
<ScrollView
      android:layout_width="match_parent"
      android:layout_height="match_parent"

      android:tag="
          replace(com.github.ksoichiro.android.observablescrollview.ObservableScrollView);
      "
      />
```

#Loop include view

* **forInclude( LAYOUT_NAME , NUMBER)**

```xml
<LinearLayout
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      android:layout_marginTop="150dp"
      android:orientation="vertical"
      android:tag="forInclude(R.layout.card_view,10);"/>
```

![forInclude](https://raw.githubusercontent.com/florent37/Carpaccio/master/screenshot/forInclude_small.png)

#Open an activity onClick

* **clickStartActivity(activityName) **

```xml
<Button
      android:tag="clickStartActivity(.MainActivitySample)"
      />

<Button
      android:tag="clickStartActivity(com.github.florent37.carpaccio.sample.MainActivitySample)"
      />

<Button
      android:tag="clickStartActivity($activity1)"
      />
```

#Margin and Padding

* **margin(top,right,bottom,left)** & **padding(top,right,bottom,left)**

```xml
<View
      android:layout_width="match_parent"
      android:layout_height="match_parent"

      android:tag="
          margin(0,10,0,0);
          padding(5,0,5,0);
      "
      />
```