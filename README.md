# Cloudflare (com.cloudflare.tunnel)

Quick + **Named** টানেল, credentials ইমপোর্ট, **Backup/Restore**, এবং টানেলের URL **Firebase Realtime DB**-তে সিঙ্ক — সব ফিচার আগের মতোই আছে।

## v1.1 — Named টানেলে সব প্রোটোকল + ফোন ক্লায়েন্ট
- **Firebase শুধু Quick (random URL) টানেলে**: Named/Client নির্বাচন করলে Firebase সেকশন লুকিয়ে যায়, আর সেভ করা পুরনো সেটিং থাকলেও Named-এ সিঙ্ক হয় না।
- **Named টানেলে `rdp`, `smb`, `tcp`, `ssh`, `http`, `https`**: অ্যাপ এখন প্রতি টানেলের জন্য `ingress` সহ `config.yml` নিজে বানায় (`tunnel --config … run <name>`), তাই `rdp://localhost:3389`, `smb://localhost:445` ইত্যাদি সরাসরি চলে। Hostname ফাঁকা থাকলে একটাই catch-all rule হয়। Quick টানেলে শুধু `http/https` (trycloudflare অন্য প্রোটোকল দেয় না)।
  - FTP-র আলাদা স্কিম নেই; `tcp` দিয়ে port 21 টানেল করা যায়, কিন্তু passive data port-এর কারণে সাধারণত ট্রান্সফার চলে না। SFTP/SMB ব্যবহার করুন।
- **Client মোড (নতুন)**: ফোনে `cloudflared access tcp --hostname <host> --url 127.0.0.1:<port>` চালায়। এরপর RDP/SMB অ্যাপে `127.0.0.1:<port>` দিন। Cloudflare Access দিয়ে সুরক্ষিত হোস্টের জন্য Service Token (ID + Secret) দিন (Android-এ ব্রাউজার-লগইন চলে না)।
  - Service Token Secret অ্যাপের প্রাইভেট স্টোরেজে থাকে; Backup-এ "Include secrets" না দিলে বাদ যায়।

> এই ভার্সন এখানে কম্পাইল/টেস্ট করা হয়নি — GitHub Actions-এ বিল্ড করে যাচাই করুন।

## আগের ভার্সনে ঠিক/নতুন
- **নতুন ডার্ক UI** (Cloudflare-অরেঞ্জ): বাইনারি কার্ড, টানেল কার্ড (QUICK/NAMED ব্যাজ, LIVE/CONNECTING), কনসোল, "New tunnel" বাটন; Add/Edit একই আধুনিক ডায়ালগ।
- **Named tunnel**: কানেকশন রেজিস্টার হলে তবেই LIVE; URL এখন সবসময় `https://` সহ (কপি/QR ঠিক); tunnel name ফাঁকা থাকলে ID ব্যবহার; Firebase এখন Named-এও চলে।
- **Backup/Restore**: এখন `.cloudflared` ফোল্ডারের সাথে **সব টানেল কনফিগও** (`tunnels.json`) ব্যাকআপ হয়, রিস্টোরে মার্জ হয়। রিস্টোরে **Zip-Slip** (../ পাথ) ও zip-bomb প্রতিরোধ। Firebase key ব্যাকআপে রাখা ঐচ্ছিক।
- **Firebase**: `PATCH` Android-এ নির্ভরযোগ্য নয় → `X-HTTP-Method-Override`; auth key URL-encode।
- **সিকিউরিটি**: tunnel name/hostname/credentials ফাইলে শেল-ইনজেকশন আটকানো (শুধু নিরাপদ অক্ষর); ইউজার-CA ট্রাস্ট বাদ; অপ্রয়োজনীয় লোকেশন/ফোন পারমিশন ও VPN সার্ভিস বাদ।
- **CI কম্পাইল এরর** (`Process.pid()` unresolved) ঠিক।
- টানেল বন্ধ করা নন-ব্লকিং; `TunnelManager` অ্যাপ-স্কোপ (নোটিফিকেশনের "Stop All" কাজ করে); TAR/XZ আংশিক-রিড বাগ, ভার্সন রেজেক্স, CPU আর্কিটেকচার-ভিত্তিক ডাউনলোড; লগ ১০০০ লাইনে সীমিত; `SSL_CERT_FILE` ভুল সরানো; https অরিজিনে `--no-tls-verify`; নেটিভ `fork()` কোড সরানো।
- Gradle: Gradle 8.10.2 ↔ AGP 8.7.3, Compose বাদ।

> `targetSdk=28` ইচ্ছাকৃত — Android 10+ এ বেশি হলে অ্যাপের স্টোরেজ থেকে বাইনারি চালানো যায় না। এটা সাইডলোডের জন্য।

## GitHub Actions (অটো বিল্ড)

`.github/workflows/android.yml` যা করে:

| কখন | কী হয় |
|---|---|
| `main`/`master`-এ push, Pull Request, বা Actions → *Run workflow* | **Debug APK** + **Signed Release APK** দুটোই বিল্ড হয়, Artifacts-এ পাওয়া যায় |
| `v1.2.0` ধরনের ট্যাগ push | উপরের দুটো APK সহ **GitHub Release** তৈরি হয় |

### নিজের কী দিয়ে সাইন করতে (ঐচ্ছিক, কিন্তু আপডেটের জন্য জরুরি)
```bash
keytool -genkeypair -v -keystore release.jks -alias myalias -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 release.jks     # আউটপুটটা KEYSTORE_BASE64 সিক্রেটে বসান
```
Repo → Settings → Secrets and variables → Actions → এই ৪টা যোগ করুন:
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

সিক্রেট না দিলে workflow প্রতি রানে একটা অস্থায়ী কী বানিয়ে সাইন করে (APK ইনস্টল হবে, তবে আলাদা কী-র APK-এর ওপর আপডেট হবে না)।

ভার্সন বদলাতে `gradle.properties`-এর `APP_VERSION_NAME` এডিট করুন; `versionCode` = CI run number।
