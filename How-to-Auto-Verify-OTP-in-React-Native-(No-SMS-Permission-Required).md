Welcome to the react-native-otp-auto-verify wiki!

How to Auto-Verify OTP in React Native (No Permissions)
Welcome to the react-native-otp-auto-verify wiki! Manual OTP entry is a major friction point in mobile onboarding. This guide demonstrates how to implement seamless, automatic OTP detection on Android using the Google SMS Retriever API and native AutoFill on iOS.


Why choose react-native-otp-auto-verify?
Most OTP libraries require sensitive READ_SMS permissions, which can lead to Play Store rejection or user distrust. This library provides:

Zero Permissions: Fully compliant with Google Play Store policies.

New Architecture Ready: Built with TurboModules for high performance.

Security Focused: Uses an 11-character app hash to ensure only your app reads the specific OTP.

Universal Support: Smooth integration for both React Native old and new architectures.



### How to Auto-Verify OTP in React Native (No SMS Permission Required)
 
### Manual OTP entry creates friction in mobile onboarding and reduces conversion rates. This guide shows how to implement automatic OTP verification in React Native using the Google SMS Retriever API (Android) and native OTP AutoFill (iOS) with `react-native-otp-auto-verify`.
 
---
 
## ⚡ Why use `react-native-otp-auto-verify`?
 
Many OTP libraries rely on sensitive permissions like `READ_SMS`, which can lead to Play Store rejection or user distrust.
 
This library is built for modern, secure, production-grade apps:
 
- ✅ No SMS Permission Required (Play Store compliant)
- ✅ Uses SMS Retriever API (official Google solution)
- ✅ Built for React Native New Architecture (TurboModules ready)
- ✅ Secure OTP detection via app hash validation
- ✅ Lightweight and easy to integrate
 
---
 
## 📋 Requirements
 
| Requirement   | Details                     |
|--------------|-----------------------------|
| React Native | 0.60+                       |
| Android      | minSdkVersion 24+           |
| iOS          | Native OTP AutoFill support |
 
---
 
## 📦 Installation
 

```sh
npm install react-native-otp-auto-verify
# or
yarn add react-native-otp-auto-verify

🛠️ Implementation Guide
🔑 1. Retrieve Your App Hash (Android)
The SMS Retriever API requires your backend to include an app-specific hash in the OTP message.
import { getHash } from 'react-native-otp-auto-verify';

async function fetchHash() {
  const hashes = await getHash();
  console.log('App Hash:', hashes[0]);
}
⚠️ Important:
* Hash differs between debug and release builds
* Always use the release hash in production

📩 2. Configure Correct SMS Format
Your backend must send OTP messages in the correct format.
✅ Example SMS
Your verification code is 123456

FA+9qCX9VSu
Rules:
* OTP must be 4–8 digits
* Message must be ≤ 140 bytes
* App hash must be on the last line
* No extra characters after the hash
❌ If the hash is missing or incorrect → OTP will NOT be detected

⚛️ 3. Implement OTP Auto Verification (React Hook)
```sh
import React, { useEffect } from 'react';
import { View, Text } from 'react-native';
import { useOtpVerification } from 'react-native-otp-auto-verify';

export function OtpVerificationScreen() {
  const {
    otp,
    timeoutError,
    startListening,
    stopListening,
  } = useOtpVerification({
    numberOfDigits: 6,
  });

  useEffect(() => {
    startListening();

    return () => {
      stopListening(); // cleanup to prevent memory leaks
    };
  }, []);

  return (
    <View>
      <Text>OTP: {otp ?? 'Waiting for SMS...'}</Text>
      {timeoutError && <Text>Timeout. Please resend OTP.</Text>}
    </View>
  );
}

📱 iOS OTP AutoFill (Native Support)
iOS does not allow automatic SMS reading. Instead, it provides OTP suggestions in the keyboard.
import { TextInput } from 'react-native';

<TextInput
  keyboardType="number-pad"
  textContentType="oneTimeCode"
  autoComplete="sms-otp"
  maxLength={6}
/>

🧠 How It Works
Android (SMS Retriever API)
1. App starts OTP listener
2. SMS arrives with app hash
3. Google Play Services validates message
4. OTP is extracted and returned to app
iOS (AutoFill)
1. OTP SMS received
2. iOS detects OTP pattern
3. Suggests OTP in keyboard
4. User taps to autofill

🏗️ Architecture Support
This library supports:
* ✅ React Native Old Architecture
* ✅ React Native New Architecture (TurboModules)
Enable New Architecture (Optional)
# android/gradle.properties
newArchEnabled=true

⚠️ Troubleshooting
❌ OTP Not Detected
* SMS format incorrect
* Hash mismatch
* Hash not in last line

❌ Works in Debug but Not in Release
* Hash is different per build
* Use release hash in backend

❌ Timeout Error
* SMS not received within ~5 minutes
* Restart listener using startListening()

❌ SMS Gateway Issues
* Some providers modify SMS format
* Ensure message is delivered exactly as required

🔐 Security Advantages
* ❌ No access to user SMS inbox
* ✅ Uses Google-verified SMS retrieval
* ✅ Prevents OTP interception
* ✅ Fully compliant with Play Store policies

💡 Use Cases
* Login / Signup OTP
* Banking & fintech apps
* Payment verification
* Phone number authentication
* Two-factor authentication (2FA)

🔍 SEO Keywords
React Native OTP Auto Verify SMS Retriever API, React Native OTP Autofill Android, React Native No Permission OTP, and React Native TurboModule. otp react native

🔗 Links
* GitHub: https://github.com/kailas-rathod/react-native-otp-auto-verify
* NPM: https://www.npmjs.com/package/react-native-otp-auto-verify



