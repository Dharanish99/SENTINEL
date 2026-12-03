# SENTINEL placement guide
SENTINEL is Dharanish's solo Android dialer project. It uses Android Telecom to explore the default-dialer role, call lifecycle, audio routing and proximity behavior.
## Architecture and demo
The [Compose app module](../app) renders the dialer. The [Telecom core](../telecom-core) handles platform events and call state. See the [project overview](../PROJECT_OVERVIEW.md) and [validation notes](../DIALER_VALIDATION.md).
Open the repo in Android Studio with JDK 17 and Android SDK 36. Minimum SDK is 29. Use an approved test device and a controlled call to demonstrate role selection, a call transition and one audio-route or proximity behavior. Device acceptance remains unverified. Keep contact and call details out of demo captures.
## Next steps
Check real device behavior across the intended SDK range and fallback when the dialer role is removed. Detection performance requires separate evidence.
