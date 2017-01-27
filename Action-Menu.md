## Action Menu
<img src="https://github.com/mancj/MaterialSearchBar/blob/master/art/pv_menu_res.png" width="400">

To use the Action Menu in MaterialSearchBar, perform the following steps.

### Step 1. Create XML menu resource file.

Create `main.xml` file in `res` folder

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:title="Item 1"/>
    <item android:title="Item 2"/>
    <item android:title="Item 3"/>
</menu>
```

### Step 2. Associate xml resource with MaterialSearchBar

```java
searchBar = (MaterialSearchBar) findViewById(R.id.searchBar);
searchBar.inflateMenu(R.menu.main);

searchBar.getMenu().setOnMenuItemClickListener(new PopupMenu.OnMenuItemClickListener() {
    @Override
    public boolean onMenuItemClick(MenuItem item) {
        switch (item.getItemId())
        {
            case R.id.action_settings:
                break;
            ...
        }
        return false;
    }
});
```