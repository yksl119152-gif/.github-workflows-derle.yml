# Dünya Küresi (APK projesi)

Parmakla döner, iki parmakla yakınlaşır. Siyasi / Fiziki / Uydu haritası, Türkçe ülke isimleri.
Uydu modu internetten yüksek çözünürlüklü görüntü yükler (Esri World Imagery).

## APK'yı bilgisayarsız, GitHub ile derle
1. github.com'da ücretsiz hesap aç, "New repository" ile yeni bir depo oluştur.
2. Bu klasörün içindeki her şeyi (www, package.json, capacitor.config.json, .github...) depoya yükle
   ("Add file > Upload files"). `.github` klasörü yüklenmezse "Add file > Create new file" ile
   `.github/workflows/build-apk.yml` yolunu yazıp dosyanın içeriğini yapıştır.
3. Depoda "Actions" sekmesi > "APK Derle" > "Run workflow" de. Yaklaşık 5-8 dakika sürer.
4. Bitince çalışmanın sayfasının altındaki "Artifacts" bölümünden `dunya-apk` dosyasını indir,
   zip'i aç, içindeki `app-debug.apk` dosyasını telefona gönderip kur
   (telefon "bilinmeyen kaynaklardan yükleme" izni isteyebilir).

## Bilgisayarda derlemek istersen
`npm install && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug`
(Node 18+, JDK 17 ve Android SDK gerekir.) APK: `android/app/build/outputs/apk/debug/app-debug.apk`
