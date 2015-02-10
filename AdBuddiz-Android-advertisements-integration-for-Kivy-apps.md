# How to integrate AdBuddiz advertisements SDK with Kivy application deployed to Android device

This article will show you how to implement AdBuddiz advertisement system in your Kivy application.

## 1. SDK download and opening documentation

First, you need to create account at [AdBuddiz](http://adbuddiz.com). After that step, you can download AdBuddiz SDK. Now just unpack the JAR file with SDK from downloaded ZIP file and put it in the /libs directory of your Kivy project. Once you add your first application you can get the API keyy. You don't need to publish it on the play store right away, just type the package name and click "Ok", then "Continue" in the error message. You will have to click "Refresh app information" once the app is published and accessible through the main website.

Next step is to open [AdBuddiz documentation](https://publishers.adbuddiz.com/pub_portal/support/java). It will help you understand the code.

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

You should request to cache ads as soon as your app starts with the following code:
```python
AdBuddiz.setPublisherKey("TEST_PUBLISHER_KEY") # Replace with your real app key
AdBuddiz.setTestModeActive() # Comment this line before releasing!
AdBuddiz.cacheAds(PythonActivity.mActivity)
```
Before releasing the application you need to replace the test API key with your actual key and disable the test mode. Keep test mode enabled while testing, as repeated installations on the same device are against their terms of use.

Whenever you want to display an ad, call showAd().
We recommend this call be made where there is a natural break in play like between levels for example.
```
AdBuddiz.showAd(PythonActivity.mActivity)
```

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
		AdBuddiz.setPublisherKey("TEST_PUBLISHER_KEY") #replace the key with your app Key
		AdBuddiz.setTestModeActive() #test mode will be active
		AdBuddiz.cacheAds(PythonActivity.mActivity) #now we are caching the ads
	def show_ads(self):
		AdBuddiz.showAd(PythonActivity.mActivity) #let's show the ad ;)
		
if __name__=="__main__":
	TestAdBuddizApp().run()
```

## Notes

Tutorial and idea by Rafał Kaczor aka [rafalo1333](https://github.com/rafalo1333).