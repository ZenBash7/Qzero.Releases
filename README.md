<p align="center"><img src="assets/hero.svg" alt="QZero QA Releases — QA builds of the Patient and Doctor apps." width="100%"></p>

<p align="center">
<a href="https://github.com/ZenBash7/Qzero.Releases/releases?q=patient&amp;expanded=true"><img src="https://img.shields.io/badge/Patient%20App-download-2B67F0?logo=android&amp;logoColor=white" alt="Patient app downloads"></a>
<a href="https://github.com/ZenBash7/Qzero.Releases/releases?q=doctor&amp;expanded=true"><img src="https://img.shields.io/badge/Doctor%20App-download-2FE6A8?logo=android&amp;logoColor=white" alt="Doctor app downloads"></a>
<img src="https://img.shields.io/github/v/release/ZenBash7/Qzero.Releases?label=latest&amp;color=0C1A23" alt="Latest release">
<img src="https://img.shields.io/badge/Language-AR%20%2F%20EN-2FE6A8" alt="Arabic and English">
</p>

QA builds of the QZero **Patient** and **Doctor** Android apps. QZero is an Egyptian clinic-queue platform: patients
book and track their turn, doctors run their clinic, and nobody sits in a waiting room.

## Install a build

1. Open [Releases](https://github.com/ZenBash7/Qzero.Releases/releases) on your Android phone.
2. Pick the newest **Patient App vX.Y** or **Doctor App vX.Y**.
3. Download the `.apk` under *Assets* and open it. Allow installs from your browser if Android asks.

Already have a QA build? It checks this page on start and offers **Update** when a newer version of the same app is
out.

## What each release holds

| Item | Details |
| :--- | :--- |
| Tag | `patient-vX.Y` or `doctor-vX.Y`; both apps share the same version number |
| APK | The Android build for QA |
| Change log | Date, source commit, SHA-256 of the APK, then the finished stories and the ones blocked by the backend |

## Testing tips

- The QA server sends no SMS yet: sign in with any Egyptian mobile number and the code **`123456`**.
- Report bugs in Jira with the app version, the steps, and what you expected.

> Code lives in private repos; only builds are published here.
