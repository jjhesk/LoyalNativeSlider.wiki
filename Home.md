Welcome to the LoyalNativeSlider wiki!

Big Screen Slider [Sample Code](https://github.com/jjhesk/LoyalNativeSlider/blob/master/AppDemo/src/main/java/com/hkm/sliderdemo/BigScreenDemo.java)
For more similar setup please refer to this [link](https://github.com/daimajia/AndroidImageSlider/wiki)

The current support attributes - [explore](https://github.com/jjhesk/LoyalNativeSlider/blob/master/library/src/main/res/values/attrs.xml)



#List of trasnformers

* [AccordionTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/AccordionTransformer)
* [BackgroundToForegroundTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/BackgroundToForegroundTransformer)
* [CubeInTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/CubeInTransformer)
* [CubeOutTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/CubeOutTransformer)
* [DefaultTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/DefaultTransformer)
* [DepthPageTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/DepthPageTransformer)
* [DrawFromBackTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/DrawFromBackTransformer)
* [FlipHorizontalTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/FlipHorizontalTransformer)
* [FlipVerticalTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/FlipVerticalTransformer)
* [ForegroundToBackgroundTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/ForegroundToBackgroundTransformer)
* [ParallaxPageTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/ParallaxPageTransformer)
* [RotateDownTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/RotateDownTransformer)
* [RotateUpTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/RotateUpTransformer)
* [StackTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/StackTransformer)
* [TabletTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/TabletTransformer)
* [ZoomInTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/ZoomInTransformer)
* [ZoomOutSlideTransformer](https://github.com/geftimov/android-viewpager-transformers/wiki/ZoomOutSlideTransformer)
* [ZoomOutTranformer](https://github.com/geftimov/android-viewpager-transformers/wiki/ZoomOutTranformer)





#Creating Custom Transforms

All ViewPagerTransform implementations extend [BaseTransformer](https://github.com/geftimov/android-viewpager-transformers/blob/master/library/src/main/java/com/eftimoff/viewpager/tranformators/BaseTransformer.java) providing useful hooks improving readability of animations and basic functionality important when switching between animations. [BaseTransformer](https://github.com/geftimov/android-viewpager-transformers/blob/master/library/src/main/java/com/eftimoff/viewpager/tranformators/BaseTransformer.java) provides three lifecycle hooks and two flags for default handling of hiding offscreen fragments and mimicking the default paging functionality of the ViewPager.

* [preTransform(View view, float position)](https://github.com/geftimov/android-viewpager-transformers/blob/master/library/src/main/java/com/eftimoff/viewpager/tranformators/BaseTransformer.java#L42)
 * Default implementation resets the animation state of the fragment to defaults that will place it on the screen if its position permits.
* [onTransform(View view, float position)](https://github.com/geftimov/android-viewpager-transformers/blob/master/library/src/main/java/com/eftimoff/viewpager/tranformators/BaseTransformer.java#L14)
 * Animations should perform all or most of their work inside this callback.
* [postTransform(View view, float position)](https://github.com/geftimov/android-viewpager-transformers/blob/master/library/src/main/java/com/eftimoff/viewpager/tranformators/BaseTransformer.java#L75)
 * Default implementation does nothing. This provides a logical location for any additional work to be done that is not directly related to the animation.
