CART3R/
├── .github/
│   └── workflows/
│       └── android.yml
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/cart3r/app/
│           ├── MainActivity.kt
│           ├── navigation/
│           │   └── AppNavigation.kt
│           ├── screens/
│           │   ├── HomeScreen.kt
│           │   ├── ExploreScreen.kt
│           │   └── SettingsScreen.kt
│           └── ui/theme/
│               ├── Color.kt
│               └── Theme.kt
├── build.gradle.kts
└── settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(
        RepositoriesMode.FAIL_ON_PROJECT_REPOS
    )
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "CART3R"
include(":app")
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply 
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.cart3r.app"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.cart3r.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0.0"
    }

    buildFeatures {
        compose = true
    }
}

dependencies {
    implementation(
        platform("androidx.compose:compose-bom:2024.12.01")
    )

    implementation("androidx.activity:activity-compose:1.10.0")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.navigation:navigation-compose:2.8.5")

    debugImplementation("androidx.compose.ui:ui-tooling")
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="CART3R"
        android:theme="@android:style/Theme.Material.NoActionBar"
        android:supportsRtl="true">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>

        </activity>
    </application>

</manifest>
package com.cart3r.app.ui.theme

import androidx.compose.ui.graphics.Color

val Background = Color(0xFF080808)
val SurfaceDark = Color(0xFF151010)
val SurfaceCard = Color(0xFF1C1012)
val Crimson = Color(0xFFFF303F)
val CrimsonDark = Color(0xFF981B2A)
val TextWhite = Color(0xFFF5F5F5)
val TextGray = Color(0xFFAAAAAA)
package com.cart3r.app.ui.theme

import androidx.compose.material3.*
import androidx.compose.runtime.Composable

private val Cart3rColors = darkColorScheme(
    primary = Crimson,
    secondary = CrimsonDark,
    background = Background,
    surface = SurfaceDark,
    onPrimary = TextWhite,
    onBackground = TextWhite,
    onSurface = TextWhite
)

@Composable
fun Cart3rTheme(
    content: @Composable () -> Unit
) {
    MaterialTheme(
        colorScheme = Cart3rColors,
        content = content
    )
}
package com.cart3r.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import com.cart3r.app.navigation.AppNavigation
import com.cart3r.app.ui.theme.Cart3rTheme

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            Cart3rTheme {
                AppNavigation()
            }
        }
    }
}
package com.cart3r.app.navigation

import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Home
import androidx.compose.material.icons.filled.Explore
import androidx.compose.material.icons.filled.Settings
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.navigation.compose.*

import com.cart3r.app.screens.*

@Composable
fun AppNavigation() {

    val navController = rememberNavController()

    val items = listOf(
        Triple("home", "Home", Icons.Default.Home),
        Triple("explore", "Explore", Icons.Default.Explore),
        Triple("settings", "Settings", Icons.Default.Settings)
    )

    Scaffold(
        containerColor = MaterialTheme.colorScheme.background,

        bottomBar = {
            NavigationBar(
                containerColor = MaterialTheme.colorScheme.surface
            ) {
                val entry by navController
                    .currentBackStackEntryAsState()

                val currentRoute = entry?.destination?.route

                items.forEach { (route, label, icon) ->

                    NavigationBarItem(
                        selected = currentRoute == route,

                        onClick = {
                            navController.navigate(route) {
                                popUpTo("home") {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        },

                        icon = {
                            Icon(
                                imageVector = icon,
                                contentDescription = label
                            )
                        },

                        label = { Text(label) }
                    )
                }
            }
        }
    ) { padding ->

        NavHost(
            navController = navController,
            startDestination = "home",
            modifier = Modifier.padding(padding)
        ) {

            composable("home") {
                HomeScreen()
            }

            composable("explore") {
                ExploreScreen()
            }

            composable("settings") {
                SettingsScreen()
            }
        }
    }
}
package com.cart3r.app.screens

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.cart3r.app.ui.theme.*

@Composable
fun HomeScreen() {

    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(Background)
            .padding(20.dp)
    ) {

        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {

            Column {
                Text(
                    "CART3R",
                    color = Crimson,
                    fontSize = 30.sp
                )

                Text(
                    "COMMAND DASHBOARD",
                    color = TextGray,
                    fontSize = 11.sp
                )
            }

            Icon(
                Icons.Default.Terminal,
                contentDescription = "Terminal",
                tint = Crimson
            )
        }

        Spacer(Modifier.height(30.dp))

        Card(
            colors = CardDefaults.cardColors(
                containerColor = SurfaceCard
            ),
            shape = RoundedCornerShape(18.dp),
            modifier = Modifier.fillMaxWidth()
        ) {

            Column(
                modifier = Modifier.padding(20.dp)
            ) {

                Text(
                    "SYSTEM STATUS",
                    color = TextGray,
                    fontSize = 12.sp
                )

                Spacer(Modifier.height(12.dp))

                Row(
                    verticalAlignment = Alignment.CenterVertically
                ) {

                    Icon(
                        Icons.Default.CheckCircle,
                        contentDescription = null,
                        tint = Color(0xFF43D17D)
                    )

                    Spacer(Modifier.width(10.dp))

                    Text(
                        "ALL SYSTEMS OPERATIONAL",
                        color = Color(0xFF43D17D)
                    )
                }
            }
        }

        Spacer(Modifier.height(24.dp))

        Text(
            "QUICK ACCESS",
            color = Crimson,
            fontSize = 15.sp
        )

        Spacer(Modifier.height(12.dp))

        DashboardCard(
            "Developer Tools",
            "Access your development workspace",
            Icons.Default.Code
        )

        DashboardCard(
            "System Overview",
            "Monitor application information",
            Icons.Default.Memory
        )

        DashboardCard(
            "Security Center",
            "Review security and privacy",
            Icons.Default.Security
        )

        Spacer(Modifier.weight(1f))

        Text(
            "CART3R VERSION 1.0.0",
            color = TextGray,
            fontSize = 10.sp,
            modifier = Modifier.align(Alignment.CenterHorizontally)
        )
    }
}

@Composable
fun DashboardCard(
    title: String,
    description: String,
    icon: androidx.compose.ui.graphics.vector.ImageVector
) {

    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 5.dp),

        colors = CardDefaults.cardColors(
            containerColor = SurfaceDark
        ),

        shape = RoundedCornerShape(14.dp)
    ) {

        Row(
            modifier = Modifier.padding(16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {

            Icon(
                icon,
                contentDescription = null,
                tint = Crimson
            )

            Spacer(Modifier.width(14.dp))

            Column {
                Text(title, color = TextWhite)
                Text(
                    description,
                    color = TextGray,
                    fontSize = 11.sp
                )
            }
        }
    }
}
package com.cart3r.app.screens

import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.cart3r.app.ui.theme.*

@Composable
fun ExploreScreen() {

    var selected by remember {
        mutableStateOf("")
    }

    val features = listOf(
        "Developer Workspace",
        "Code Generator",
        "Project Manager",
        "Security Center",
        "System Information"
    )

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(22.dp)
    ) {

        Text(
            "EXPLORE",
            color = Crimson,
            fontSize = 28.sp
        )

        Text(
            "Available CART3R modules",
            color = TextGray
        )

        Spacer(Modifier.height(24.dp))

        features.forEach { feature ->

            Card(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 5.dp),

                colors = CardDefaults.cardColors(
                    containerColor = SurfaceDark
                ),

                onClick = { selected = feature }
            ) {

                Column(
                    modifier = Modifier.padding(18.dp)
                ) {
                    Text(feature, color = TextWhite)
                    Text(
                        "Select to view module",
                        color = TextGray,
                        fontSize = 11.sp
                    )
                }
            }
        }

        if (selected.isNotEmpty()) {
            Spacer(Modifier.height(15.dp))
            Text(
                "Selected: $selected",
                color = Crimson
            )
        }
    }
}
package com.cart3r.app.screens

import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.cart3r.app.ui.theme.*

@Composable
fun SettingsScreen() {

    var notifications by remember {
        mutableStateOf(true)
    }

    var darkMode by remember {
        mutableStateOf(true)
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(22.dp)
    ) {

        Text(
            "SETTINGS",
            color = Crimson,
            fontSize = 28.sp
        )

        Text(
            "Customize your CART3R experience",
            color = TextGray
        )

        Spacer(Modifier.height(25.dp))

        SettingRow(
            "Dark Theme",
            darkMode
        ) {
            darkMode = it
        }

        SettingRow(
            "Notifications",
            notifications
        ) {
            notifications = it
        }

        Spacer(Modifier.height(30.dp))

        Text(
            "APPLICATION INFORMATION",
            color = Crimson
        )

        Spacer(Modifier.height(12.dp))

        Text(
            "Application: CART3R",
            color = TextWhite
        )

        Text(
            "Version: 1.0.0",
            color = TextGray
        )

        Text(
            "Package: com.cart3r.app",
            color = TextGray
        )
    }
}

@Composable
fun SettingRow(
    title: String,
    checked: Boolean,
    onChange: (Boolean) -> Unit
) {

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 12.dp),

        horizontalArrangement =
            Arrangement.SpaceBetween
    ) {

        Text(title, color = TextWhite)

        Switch(
            checked = checked,
            onCheckedChange = onChange
        )
    }
}
name: CART3R Android Build

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout project
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build Android APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: CART3R-APK
          path: app/build/outputs/apk/debug/app-debug.apk



