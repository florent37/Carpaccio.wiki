#Preview a cell

When you work with a RecyclerView, you should only use one carpaccio, but how to enable preview in this case ?
You can use the attribute **app:onlyForPreview="true"** so this Carpaccio will be an usual FrameLayout when compiled !

cell_user.xml
```xml
<com.github.florent37.carpaccio.Carpaccio xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    app:onlyForPreview="true"
    app:register="
            com.github.florent37.carpaccio.controllers.CommonViewController;
            com.github.florent37.carpaccio.controllers.ImageViewController;
            com.github.florent37.carpaccio.controllers.TextViewController;
        ">

    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="100dp"
        android:gravity="center_vertical"
        android:orientation="horizontal">

        <ImageView
            android:id="@+id/image_episode"
            android:layout_width="100dp"
            android:layout_height="match_parent"
            android:layout_marginRight="20dp"
            android:tag="
            enablePreview();
            previewUrl(http://lorempixel.com/400/400/);
            url($user.image);
            " />

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:tag="
            setText($user.name);
            font(Roboto-Black.ttf);" />

    </LinearLayout>
</com.github.florent37.carpaccio.Carpaccio>
```
