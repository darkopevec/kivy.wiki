# How to integrate AdBuddiz advertisements SDK with Kivy application deployed to Android device

Many developers that creates apps with Kivy framework want to include advertisements in their programs. Only RevMob has own SDK for Kivy, the rest of advertisements programs has only SDKs for Android/Java. But, with pyjnius and buildozer it is possible to include such advertisements in your application. This article will show you how to implement AdBuddiz advertisement system in your Kivy application.

## 1. SDK download and opening documentation

First, you need to create account at [AdBuddiz](adbuddiz.com). Next, you must add your first application. After that step, you can download AdBuddiz SDK. Now just unpack the JAR file with SDK from downloaded ZIP file and put it in the /libs directory of your Kivy project.

Next step is to open [AdBuddiz documentation](https://publishers.adbuddiz.com/portal/support/java). It will help you understand the code.

## 2. Add correct permissions and settings to your buildozer.spec file

```python
android.permissions = INTERNET,ACCESS_WIFI_STATE,ACCESS_NETWORK_STATE
```

```python
android.add_jars = %(source.dir)s/libs/*.jar
```

## 3. Add AdBuddiz Activity to your project's AndroidManifest.tmpl.xml file.

```xml
<activity android:name="com.purplebrain.adbuddiz.sdk.AdBuddizActivity" 
               android:theme="@android:style/Theme.Translucent" />
```

## 4. Import pyjnius autoclass module in your main.py

```python 
from jnius import autoclass
```

## 5. Use autoclass to access classes of your app's activity and AdBuddiz class

```python
PythonActivity=autoclass("org.renpy.android.PythonActivity")
AdBuddiz=autoclass("com.purplebrain.adbuddiz.sdk.AdBuddiz")
```

## 6. Final: use accessed classes to initialise the SDK, load the Ads cache and show Ad Interstitial

Above functions will initialise your SDK with your Publisher Key from AdBuddiz (KEY is just the string), download the Ads to show and finally show the Ads.

```python
AdBuddiz.setPublisherKey("KEY")

AdBuddiz.cacheAds(PythonActivity.mActivity)

AdBuddiz.showAd(PythonActivity.mActivity)
```

If you want to activate the test mode, just call the `AdBuddiz.setTestModeActive()` before the `AdBuddiz.cacheAds(PythonActivity.mActivity)` function.

## 7. Simple App with the AdBuddiz usage example

```python
from kivy.app import App
from kivy.uix.button import Button

from jnius import autoclass

from kivy.utils import platform

if platform=="android":
	PythonActivity=autoclass("org.renpy.android.PythonActivity")
	AdBuddiz=autoclass("com.purplebrain.adbuddiz.sdk.AdBuddiz")

class TestAdBuddizApp(App):
	def build(self):
		return Button(text="Show ads", on_release=self.show_ads())
	def on_start(self):
		AdBuddiz.setPublisherKey("KEY"); #replace the KEY with your Publisher Key
		AdBuddiz.setTestModeActive(); #test mode will be active
		AdBuddiz.cacheAds(PythonActivity.mActivity); #now we are caching the ads
	def show_ads(self):
		AdBuddiz.showAd(PythonActivity.mActivity) #lets show the ad ;)
		
if __name__=="__main__":
	TestAdBuddizApp().run()
```

## Notes

Tutorial and idea by Rafał Kaczor aka [rafalo1333](https://github.com/rafalo1333).