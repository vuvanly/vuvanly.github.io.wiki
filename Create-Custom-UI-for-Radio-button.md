`Layout`
```xml
<RadioGroup
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:id="@+id/group_kanji"
        android:layout_below="@id/tv_kanji_level"
        android:orientation="horizontal"
        android:layout_marginTop="8dp"
        android:background="@drawable/radio_border"
        android:layout_marginBottom="8dp"
        >
        <RadioButton
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            style="@style/MyRadioButtonLeft"
            android:text="N1"/>
        <RadioButton
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            style="@style/MyRadioButton"
            android:text="N2"/>
        <RadioButton
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            style="@style/MyRadioButton"
            android:text="N3"/>
        <RadioButton
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            style="@style/MyRadioButton"
            android:text="N4"/>
        <RadioButton
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            style="@style/MyRadioButtonRight"
            android:text="N5"/>
    </RadioGroup>
```
Below are styles for RadioButton (inside `values\styles.xml`)
```xml
    <style name="MyRadioButton"> // for center options
        <item name="android:button">@null</item>
        <item name="android:textColor">@drawable/radio_text_kanji_mode</item>
        <item name="android:background">@drawable/radio_background_kanji_mode</item>
        <item name="android:padding">8dp</item>
        <item name="android:gravity">center</item>
    </style>

    <style name="MyRadioButtonLeft" parent="MyRadioButton"> // for left options
        <item name="android:background">@drawable/radio_background_kanji_mode_left</item>
    </style>

    <style name="MyRadioButtonRight" parent="MyRadioButton">  // for right options
        <item name="android:background">@drawable/radio_background_kanji_mode_right</item>
    </style>
```
Background for Left options (`drawable\radio_background_kanji_mode_left.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:state_checked="true">
        <shape android:shape="rectangle" android:padding="10dp">
            <solid android:color="@color/blue"/>
            <corners
                android:topLeftRadius="@dimen/border_radius"
                android:bottomLeftRadius="@dimen/border_radius"/>
        </shape>
    </item>
    <item>
        <shape android:shape="rectangle" android:padding="10dp">
            <stroke android:width="1dp" android:color="@color/blue"/>
            <corners
                android:topLeftRadius="@dimen/border_radius"
                android:bottomLeftRadius="@dimen/border_radius"/>
        </shape>
    </item>
</selector>
```
Background for Right option (`drawable\radio_background_kanji_mode_right.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:state_checked="true">
        <shape android:shape="rectangle" android:padding="10dp">
            <solid android:color="@color/blue"/>
            <corners android:topRightRadius="@dimen/border_radius"
                android:bottomRightRadius="@dimen/border_radius"/> />
        </shape>
    </item>
    <item android:drawable="@android:color/transparent"  />
</selector>
```
Background for center option (`drawable\radio_background_kanji_mode.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:state_checked="true"
        android:drawable="@color/blue"/>
    <item>
        <layer-list>

            <item>
                <shape android:shape="rectangle">
                    <solid android:color="@color/blue" />
                </shape>
            </item>
            <item android:right="1dp"
                android:top="1dp"
                android:bottom="1dp">
                <shape android:shape="rectangle">
                    <solid android:color="@android:color/white" />
                </shape>
            </item>

        </layer-list>
    </item>
</selector>
```
Border for Radio Group (`drawable\radio_border.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle" android:padding="10dp">
    <solid android:color="@android:color/transparent"/>
    <stroke android:width="1dp"
        android:color="@color/blue"/>
    <corners android:radius="@dimen/border_radius"/>
</shape>
```
Radio button text (`drawable\radio_text_kanji_mode.xml`)
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_checked="true" android:color="@android:color/white"/>
    <item android:color="@android:color/black"/>
</selector>
```
#Result
![Screenshot](https://github.com/vuvanly/vuvanly/blob/master/IMG_0913.JPG)