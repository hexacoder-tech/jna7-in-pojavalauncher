# jna7-in-pojavalauncher
How to Enable JNA 7.0.2 in PojavLauncher

This guide explains how to upgrade PojavLauncher to use JNA 7.0.2, which allows many heavy NeoForge 1.21.1 mods to run correctly on Android devices.

---

📌 Requirements
- ZArchiver
- Apktool M
- JNA 7.0.2 file (download link below)

---

📥 Download JNA 7.0.2
Download the JNA file I used:

https://github.com/java-native-access/jna/raw/refs/heads/master/dist/android-aarch64.jar

---

🔧 Steps to Install JNA 7.0.2 in PojavLauncher

1. Open the PojavLauncher APK
Use ZArchiver to open the APK file.

2. Navigate to the correct folder
For 64‑bit devices:
`
lib/arm64-v8a/
`

For 32‑bit devices:
`
lib/armeabi-v7a/
`

3. Replace the native JNA file
Replace the existing file:
`
libjnidispatch.so
`
with the one from JNA 7.0.2.

4. Rebuild and sign the APK
Use Apktool M to:
- Rebuild the APK  
- Sign it twice

5. Install the modified APK
Now PojavLauncher will load JNA 7+, allowing many heavy NeoForge mods to run without crashing.

---

✅ Result
With this method, PojavLauncher can run mods that normally fail on mobile, including:
- Aeronautics  
- Sable  
- Simulated  
- Create 6  
- Flywheel  
- Diesel Generators  
- Big Cannons  
and many more.

---

📌 Notes
This guide is for educational purposes.  
You are modifying your own APK — no redistributed APKs are included here.
