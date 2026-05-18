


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

 Verify Frida Connection

```bash
frida-ps -U
```

If the target app appears in the process list, instrumentation is working.

---

Bypass Application Protections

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

Hook Java Validation Logic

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

 Native Analysis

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

 Native Hooking (If Required)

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

 Extract the Flag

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





* UnCrackable Level 3 is designed for mobile application security training.
* Dynamic instrumentation and native analysis are commonly used in mobile reverse engineering exercises.
* Always perform testing only in authorized lab or educational environments.
