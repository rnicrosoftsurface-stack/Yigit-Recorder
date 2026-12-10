# Yigit Recorder
Native Android-App, Java, Android 7.0+ (API 24). Dunkles Design, AAC/M4A-Aufnahmen, Pause/Fortsetzen, Live-Wellenform, Bibliothek, Wiedergabe, Umbenennen, Export und Löschen. Aufnahme wird beim Verlassen der App automatisch gespeichert; keine Hintergrundaufnahme. Keine Internetberechtigung.

## APK erstellen
Android Studio: Projektordner öffnen, Gradle synchronisieren, Build > Build APK(s). Ausgabe: app/build/outputs/apk/debug/app-debug.apk. Benötigt JDK 17, Android SDK 35 und Gradle 8.9.

Alternativ: Inhalt dieses Ordners in ein eigenes GitHub-Repository hochladen (einschließlich .github/workflows/apk.yml). Unter Actions > Android APK den Build starten und anschließend das Artefakt Yigit-Recorder-APK herunterladen und entpacken.

Der Quellcode wurde in einer Umgebung ohne Android SDK erstellt; ein Android-Build oder Gerätetest war dort nicht möglich.
