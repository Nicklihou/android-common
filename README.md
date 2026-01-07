Maintenance has been discontinued.

About me, welcome to follow
Weibo: <a title="Android Technology and Mobile Internet Sharing" href="http://weibo.com/trinea? s=6cm7D0" target="_blank">Trinea</a href="https://codekk.com/" target="_blank">codekk.com</a href="mailto:trinea.cn@gmail.com" target="_blank">trinea.cn#gmail.com</a href="http://codekk.com/about" target="_blank">codek2</a>

Mainly include: <strong
Example source code: [TrineaAndroidDemo] (https://github.com/Trinea/AndroidDemo).
Use: Pull code into the IDE, right-click your project ->properties ->Android, and select TrineaAndroidCommon in library.
Api Guide：[TrineaAndroidCommon API Guide](http://trinea.github.io/doc/trinea_android_common/index.html)。


### Dev Tools App
The Dev Tools App is a powerful android development tool that can help you improve efficiency greatly, It can be used to view the latest open source projects, view activity history, view manifest, decompile, color picker, extract apk or so, view app info, open or close the options in the developer options quickly, and more.

You can download it from **[DevTools@Google Play](https://play.google.com/store/apps/details? id=cn.trinea.android.developertools)**.
! [](https://lh3.googleusercontent.com/ERb20Y50r3u_tZMMlqpH5cnS_MC_n366WoKvEjJyFfHz6d-EwvhaEUf7ZKAgRajboTWR=w720-h440-rw)


I. Cache Class
Main Features: (1). Easy to use (2). Easily access and prefetch new images (3). Includes secondary cache (4). You can choose from multiple caching algorithms (FIFO, LIFO, LRU, MRU, LFU, MFU, etc.) or customize caching algorithms (5). Conveniently save and initialize recovered data (6). Excellent traffic-saving performance (with and only one thread acquiring images) (7). Supports HTTP request header settings and different types of network processing (8). The cache can be initialized according to the system configuration (9). Strong scalability (10). Supports most interfaces that include maps in the waiting queue (11).
1. Image Cache
See: [Usage of Image Cache] (http://www.trinea.cn/android/android-imagecache/)
Applicable to: Applications that capture a large number of images and use them frequently, including secondary caches such as Sina Weibo, Twitter, WeChat avatars, Meilishuo, Mogujie, Huapetal, Taobao, and so on. The rendering is as follows:
! [ImageCahe](http://farm4.staticflickr.com/3710/9312163125_81f1c1997b_o.jpg)


2. Image SD Card Cache
See: [Usage of Image SD Card Cache] (http://www.trinea.cn/android/android-imagesdcardcache/)
Applicable: Cases where a large number of images are obtained within the application and the images are substantial. It is recommended to use the [ImageCache] (http://www.trinea.cn/android/android-imagecache/) above for secondary caching and ListView or GridView image loading. The rendering is as follows:
! [ImageSDCardCache](http://farm3.staticflickr.com/2834/9314949798_ea69bdb5e8_o.jpg)


3. Network Cache
See: [Android Network Cache] (http://www.trinea.cn/android/android-http-cache)
Applicable to: Applications where online content is not widely available, especially API interface data, such as Sina Weibo, Twitter's timeline, and content sent by WeChat official accounts, etc. The rendering is as follows:
! [HttpCache](http://farm3.staticflickr.com/2843/12566457534_2cfa4297a1_o.jpg)


4. Prefetch data cache
See: [Prefetch Data Cache] (http://www.trinea.cn/android/preloaddatacache/)
The cache class diagram is as follows: where HttpCache is the subsequent planned HTTP cache.
! [Image Cache](https://farm8.staticflickr.com/7336/13991252450_f1e154012d_o.png)

2. Public View
1. Pull down to refresh and scroll to the bottom to load more Listviews.
Usage: [Use drop-down refresh and scroll to the bottom to load more listviews] (http://www.trinea.cn/android/dropdown-to-refresh-and-bottom-load-more-listview/)
Principle of implementation: [http://trinea.iteye.com/blog/1562281] (http://trinea.iteye.com/blog/1562281). The rendering is as follows:
! [DropDownListView](http://farm8.staticflickr.com/7376/9312162951_74b597ebaa_o.jpg)


2. Swipe a page (one Item) of the gallery
Usage and Implementation Principle: [Usage of a Gallery for Swipe a page (one Item)] (http://www.trinea.cn/android/gallery-scroll-one-page/). The rendering is as follows:
! [ViewPager1](http://farm8.staticflickr.com/7330/9321381014_fb404e2430_o.jpg)
! [ViewPager2](http://farm3.staticflickr.com/2827/9321380982_d8619d1601_o.jpg)


3. Swipe to the bottom or top to respond to the ScrollView.
Principle of Usage and Implementation: [ScrollView used to respond to scroll to the bottom or top] (http://www.trinea.cn/android/on-bottom-load-more-scrollview/). The rendering is as follows:
! [ScrollView](http://farm4.staticflickr.com/3669/9459686814_1a523ceeb6_o.jpg)


Three. Tool Category
For detailed introduction, see: [Common Android Tools] (http://www.trinea.cn/android/android-common-utils/)
Currently includes HttpUtils, [DownloadManagerPro] (http://www.trinea.cn/android/android-downloadmanager/), [ShellUtils] (http://www.trinea.cn/android/android-java-execute-shell-commands/), [PackageUtils] (http://www.trinea.cn/android/android-silent-install/), PreferencesUtils, JSONUtils, FileUtils, ResourcesUtils, StringUtils, ParcelUtils, RandomUtils, ArrayUtils, ImageUtils, ListUtils, MapUtils, ObjectUtils, SerializeUtils, SystemUtils, and TimeUtils.
<br/>
1. Android System Download Management Download Manager Usage
Usage example: [Introduction and Usage Examples of the DownloadManager feature for Android System Download Management] (http://www.trinea.cn/android/android-downloadmanager/)
Feature Extensions: [Android Download Management DownloadManager Feature Extensions and Bug Fixes] (http://www.trinea.cn/android/android-downloadmanager-pro/)
The rendering is as follows:
! [downloadManagerDemo](http://www.trinea.cn/wp-content/uploads/2013/05/downloadDemo2.gif)

2. Silent installation of Android APK root permissions
Usage example: [Silent installation of Android APK root permissions] (http://www.trinea.cn/android/android-silent-install/)

3. Android root permissions
Directly invoke the [ShellUtils.execCommand](https://github.com/Trinea/AndroidCommon/blob/master/src/cn/trinea/android/common/util/ShellUtils.java#LC43) method

4. Image Tool Category
(1) Convertable, Bitmap, and byte arrays into each other; (2) Obtain InputStream, Drawable, and Bitmap based on the URL
For more introduction to utility classes, see [Common Android Utilities] (http://www.trinea.cn/android/android-common-utils/).


### Proguard
``` xml
-keep class cn.trinea.android.** { *; }
-keepclassmembers class cn.trinea.android.** { *; }
-dontwarn cn.trinea.android.**
```

### Download
Gradle:
``` xml
compile 'cn.trinea.android.common:trinea-android-common:4.2.15'
```

## License

Copyright 2013 trinea.cn

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

