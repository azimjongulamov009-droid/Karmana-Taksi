KARMANA TAKSI — APK BUILD

Bu loyiha APK'ni GitHub Actions orqali avtomatik yig'ish uchun sozlangan.

1. ZIP'ni oching.
2. Ichidagi KarmanaTaksiAndroid papkasini GitHub'da yangi repository'ga yuklang.
3. Repository'da Actions bo'limiga kiring.
4. "Build Karmana Taksi APK" workflow'ini tanlab, "Run workflow" ni bosing.
5. Build tugagach, shu run sahifasining pastidagi Artifacts bo'limidan
   "Karmana-Taksi-APK" ni yuklab oling.
6. Yuklangan ZIP ichida app-debug.apk bo'ladi.

Eslatma:
- Bu muhitda internet/DNS cheklovi va Android SDK yo'qligi sababli APK'ni bevosita
  kompilyatsiya qilib bera olmadim. Workflow GitHub serverida yig'adi.
- Ilova Three.js CDN uchun internet talab qiladi.
- HTML ichidagi claude.use("db") bulutli DB integratsiyasi oddiy Android WebView'da
  ishlamasligi mumkin; localStorage qurilmada saqlanadi.
