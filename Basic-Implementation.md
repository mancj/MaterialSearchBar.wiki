## Basic implementation
<img src="https://github.com/mancj/MaterialSearchBar/blob/master/art/preview.gif" width="400"> 

add this code to the the project level build.gradle file

```gradle
allprojects {
	repositories {
		...
		maven { url "https://jitpack.io" }
	}
}
```

add the dependency to the the app level build.gradle file 

```gradle
dependencies {
	compile 'com.github.mancj:MaterialSearchBar:0.6'
}

```

then add SearchBar to your activity:

```xml
<com.mancj.materialsearchbar.MaterialSearchBar
    app:speechMode="true"
    app:hint="Custom hint"
    app:maxSuggestionsCount="10"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:id="@+id/searchBar" />
```