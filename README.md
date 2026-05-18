

## 1. Objective

The goal is to bypass the application’s protections and extract the hidden flag from the APK.

Typical protections include:

* Root detection
* Frida detection
* Debugger detection
* Native (C/C++) verification logic
* Obfuscation and string encryption

---

# 2. Requirements

## Required Tools

* Android Emulator (x86 / x86_64 / ARM64)
* ADB (Android Debug Bridge)
* Frida + matching `frida-server`
* JADX or APKTool
* Optional:

  * Ghidra
  * IDA Pro

---

# 3. Static Analysis

## Decompile the APK

Use JADX or APKTool to inspect the application structure.

Focus on:

* `MainActivity`
* Validation / Check classes
* Native library loaders
* JNI bridge methods

Example:

```java
public native boolean verify(String input);
```

---

## Detect Native Library Usage

Search for:

```java
System.loadLibrary("native-lib");
```

This indicates that important verification logic is implemented inside a native `.so` library.

---

# 4. Runtime Setup

## Start Frida Server

Push the Frida server binary:

```bash
adb push frida-server /data/local/tmp/
```

Make it executable:

```bash
adb shell chmod +x /data/local/tmp/frida-server
```

Launch Frida server:

```bash
adb shell /data/local/tmp/frida-server &
```

---

## Verify Frida Connection

```bash
frida-ps -U
```

If the target app appears in the process list, instrumentation is working.

---

# 5. Bypass Application Protections

Common protections include:

* Root detection
* Emulator detection
* Debugger detection
* Frida detection
* Tamper detection

The objective is to make the app believe it is running in a clean environment.

Typical strategy:

* Force detection methods to return `false`
* Disable anti-debug checks
* Hide Frida-related artifacts

---

# 6. Hook Java Validation Logic

Search for methods such as:

* `verify()`
* `validate()`
* `checkPassword()`
* `isCorrect()`

Possible goals:

* Force validation to always succeed
* Capture runtime arguments
* Observe decrypted strings

Example hook target:

```java
public boolean verify(String input)
```

Possible outcomes:

* Return value forced to `true`
* Correct input captured dynamically

---

# 7. Native Analysis

Extract the native library:

```text
lib/armeabi-v7a/libnative-lib.so
```

Analyze it using:

* Ghidra
* IDA Pro

Focus on:

* JNI exported functions
* String comparison logic
* Encryption routines
* Hashing functions
* Obfuscated control flow
<img width="563" height="270" alt="Screenshot 2026-04-26 172923" src="https://github.com/user-attachments/assets/13e13651-500f-4fc5-b8e7-6af4f1fbeb30" />

---

# 8. Native Hooking (If Required)

If Java-layer hooks are insufficient:

* Hook native JNI functions
* Intercept comparison functions
* Modify return values dynamically

Common targets:

* `strcmp`
* Custom validation routines
* JNI bridge methods

Goal:

* Force successful verification
* Observe plaintext values in memory

---
<img width="1919" height="851" alt="Screenshot 2026-04-26 174014" src="https://github.com/user-attachments/assets/371b1686-a090-43ed-875a-ebd20218eabd" />

# 9. Extract the Flag

After protections are bypassed:
<img width="1919" height="1029" alt="Screenshot 2026-04-22 144941" src="https://github.com/user-attachments/assets/de4b7ca2-f102-429d-b5cd-2da4b7790d30" />

1. Launch the application
2. Enter arbitrary input
3. Trigger validation
4. Observe the output
<img width="1420" height="204" alt="Screenshot 2026-05-09 182455" src="https://github.com/user-attachments/assets/dbe38b42-8009-4533-b5c7-7b6e1ce8730b" />

The flag may appear in:

* UI elements
* Toast messages
* Android logs
* Native memory
<img width="1474" height="121" alt="Screenshot 2026-05-09 182526" src="https://github.com/user-attachments/assets/c5b7317d-342b-43ea-8274-0967645176b5" />

Typical format:

```text
MSTG{...}
```

---

# 10. Complete Attack Flow

```text
1. Decompile APK
2. Identify validation logic
3. Detect native library usage
4. Start Frida instrumentation
5. Bypass anti-debug and anti-Frida checks
6. Hook validation functions
7. Force successful verification
8. Extract the flag
```

---
<img width="471" height="909" alt="Screenshot 2026-05-09 175138" src="https://github.com/user-attachments/assets/50a802eb-d10d-4ba2-a115-d90985c8341c" />

# Notes

* UnCrackable Level 3 is designed for mobile application security training.
* Dynamic instrumentation and native analysis are commonly used in mobile reverse engineering exercises.
* Always perform testing only in authorized lab or educational environments.
