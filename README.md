---

## 📁 প্রজেক্ট স্ট্রাকচার

AddaChat/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
└── app/
 ├── build.gradle.kts
 ├── proguard-rules.pro
 └── src/main/
 ├── AndroidManifest.xml
 ├── java/com/example/addachat/MainActivity.kt
 └── res/
 ├── layout/activity_main.xml
 ├── values/strings.xml
 ├── values/themes.xml
 ├── values/colors.xml
 └── xml/network_security_config.xml
---

## 1️⃣ settings.gradle.kts (প্রজেক্ট রুট)

pluginManagement {
 repositories {
 google()
 mavenCentral()
 gradlePluginPortal()
 }
}
dependencyResolutionManagement {
 repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
 repositories {
 google()
 mavenCentral()
 }
}

rootProject.name = "AddaChat"
include(":app")
---

## 2️⃣ build.gradle.kts (প্রজেক্ট রুট)

plugins {
 id("com.android.application") version "8.5.2" apply false
 id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
---

## 3️⃣ gradle.properties

org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
---

## 4️⃣ app/build.gradle.kts

plugins {
 id("com.android.application")
 id("org.jetbrains.kotlin.android")
}

android {
 namespace = "com.example.addachat"
 compileSdk = 34

 defaultConfig {
 applicationId = "com.example.addachat"
 minSdk = 24
 targetSdk = 34
 versionCode = 1
 versionName = "1.0"
 }

 buildTypes {
 release {
 isMinifyEnabled = false
 proguardFiles(
 getDefaultProguardFile("proguard-android-optimize.txt"),
 "proguard-rules.pro"
 )
 }
 }

 compileOptions {
 sourceCompatibility = JavaVersion.VERSION_17
 targetCompatibility = JavaVersion.VERSION_17
 }
 kotlinOptions {
 jvmTarget = "17"
 }
}

dependencies {
 implementation("androidx.core:core-ktx:1.13.1")
 implementation("androidx.appcompat:appcompat:1.7.0")
 implementation("androidx.webkit:webkit:1.11.0")
 implementation("com.google.android.material:material:1.12.0")
}
---

## 5️⃣ app/proguard-rules.pro

# ডিফল্ট খালি রাখা হয়েছে
---

## 6️⃣ app/src/main/AndroidManifest.xml

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

 <uses-permission android:name="android.permission.INTERNET" />
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

 <application
 android:allowBackup="true"
 android:icon="@mipmap/ic_launcher"
 android:label="@string/app_name"
 android:networkSecurityConfig="@xml/network_security_config"
 android:supportsRtl="true"
 android:theme="@style/Theme.AddaChat">

 <activity
 android:name=".MainActivity"
 android:exported="true"
 android:configChanges="orientation|screenSize|keyboardHidden"
 android:windowSoftInputMode="adjustResize">
 <intent-filter>
 <action android:name="android.intent.action.MAIN" />
 <category android:name="android.intent.category.LAUNCHER" />
 </intent-filter>
 </activity>
 </application>
</manifest>
---

## 7️⃣ app/src/main/java/com/example/addachat/MainActivity.kt

`kotlin
package com.example.addachat

import android.annotation.SuppressLint
import android.graphics.Bitmap
import android.os.Bundle
import android.view.View
import android.webkit.WebResourceRequest
import android.webkit.WebView
import android.webkit.WebViewClient
import androidx.activity.OnBackPressedCallback
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

 // 👇 এখানে আপনার ডিপ্লয় করা চ্যাট সার্ভারের লিংক বসান
 private val chatUrl = "https://adda-chat.onrender.com"

 private lateinit var webView: WebView

 @SuppressLint("SetJavaScriptEnabled")
 override fun onCreate(savedInstanceState: Bundle?) {
 super.onCreate(savedInstanceState)
 setContentView(R.layout.activity_main)

 webView = findViewById(R.id.webView)
