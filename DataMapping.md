#DataMapping

##Usage from layout

```xml
android:tag="setText($user)" //will call toString
android:tag="setText($user.getName())" //will call getName() on the user
android:tag="setText($user.name)" //will call getName() on the user
android:tag="setText($user.getCity())" //will call getCity, then city.toString()
android:tag="setText($user.getCity().getLocation())" //will call getCity, then city.getLocation()
android:tag="setText($user.city.location)" //will call getCity, then city.getLocation()
```

##Map your object

```java
User myUser = ...//your initialisation

Carpaccio carpaccio = (Carpaccio)findViewById(R.id.carpaccio);
carpaccio.mapObject("user",myUser);
```

#TextView

Please see at wiki/TextView

```xml
<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.TextViewController;
        ">

        <TextView
             android:tag="
                 setText($user.getName())
             " />
</com.github.florent37.carpaccio.Carpaccio>
```

#ImageView

Please see at wiki/ImageView

```xml
<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.ImageViewController;
        ">

        <ImageView
             android:tag="
                 url($user.image)
             " />
</com.github.florent37.carpaccio.Carpaccio>
```

#RecyclerView

Please see at wiki/RecyclerView

<com.github.florent37.carpaccio.Carpaccio
        app:register="
            com.github.florent37.carpaccio.controllers.CommonViewController;
        ">

        <android.support.v7.widget.RecyclerView
             android:tag="
                 adapter(user,R.layout.cell_user)
             " />
</com.github.florent37.carpaccio.Carpaccio>