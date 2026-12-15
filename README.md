# Climark — Android Map & Weather Prototype

**Kotlin · Jetpack Compose · Google Maps · Android**

## Overview

Climark is a collaborative Android application developed for the CS 407 Android application course. The project explores location-aware mobile development through an interactive map that lets users view their location and add or remove custom markers.

The codebase also includes early work on a weather forecast feature, although live forecasts are **not yet integrated into the main app screen**.

## Technologies

- **Kotlin** — Android development
- **Jetpack Compose and Material 3** — Declarative user interface
- **Google Maps SDK / Maps Compose** — Interactive map and markers
- **Google Play Services Location** — Device-location access
- **Android ViewModel and StateFlow** — Reactive UI state management
- **Kotlin Coroutines** — Asynchronous location operations
- **Retrofit, Gson, and Open-Meteo** — Weather integration components (in progress)

## Implemented Features

- **Interactive map:** Explore a Google Map with a default view centered on Madison, Wisconsin.
- **Current location:** Request location permissions and display the device's last known location when available.
- **Recenter button:** Move the map back to the user's location.
- **Custom markers:** Add markers by tapping the map in add mode.
- **Marker removal:** Select and remove previously added markers.
- **Reactive state:** Manage markers, location, and interaction modes using a ViewModel and StateFlow.

## Collaboration

Developed by **Eugene Park and Katie Krause** as a two-person CS 407 project. The repository showcases our collaborative work on an Android application combining map interactions, device location services, and UI state management. Individual feature ownership is not specified here.

## Project Status

**Course project / prototype.** The interactive map and marker features are implemented in the source code. The repository also contains a weather API interface, weather models, and a forecast-card UI, but these components are not connected to the main screen in the inspected `master` branch. Map markers are currently stored in memory rather than persisted between sessions.

## Academic Project Notice

This project was completed as university coursework and includes collaborative and potentially course-provided material.
