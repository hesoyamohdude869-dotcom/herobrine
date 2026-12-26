# Herobrine Ascension v1.1.0 — Minecraft Forge 26.3 (66.1.13)

Bilgisayarında Java/Forge kurmadan GitHub Actions ile tek tıkla **`herobrine-forge-26.3-1.1.0.jar`** alabilirsin!

## GitHub Actions ile `.jar` İndirme (Ücretsiz, 3 Adım)
1. [GitHub](https://github.com/new) üzerinden ücretsiz yeni bir repository oluştur (örnek isim: `herobrine-mod`).
2. Bu zip dosyasını bir klasöre çıkar ve **içindeki tüm dosya/klasörleri** (`.github` klasörü dahil!) repository'ye yükle (`Add file` → `Upload files` → `Commit changes`).
   - Not: GitHub web arayüzünde gizli `.github` klasörü sürüklenince görünmezse, `Add file` → `Create new file` deyip dosya adına `.github/workflows/build.yml` yazarak içeriğini yapıştırabilirsin.
3. Üst menüden **Actions** sekmesine gir:
   - Derleme otomatik başlar (başlamazsa soldan **Build Herobrine Mod (.jar)** → sağdan **Run workflow**).
   - Yeşil tik çıkınca derlemenin içine tıkla, en alttaki **Artifacts** kısmından **`herobrine-forge-26.3-jar`** dosyasını indir.
   - İnen zip içindeki `.jar` dosyasını `.minecraft/mods/` klasörüne at ve Forge 26.3 ile oyunu başlat!

## Mod Özellikleri
- `/herobrine` — Yüklediğin **64×64 özel Herobrine skinine** dönüşüm, kapatınca eski haline dönüş.
- **Boss Bar:** Sunucudaki herkese **`İꜱɪᴍ - <kullanıcı adın>`** (small-caps font) yazılı kırmızı Boss Bar.
- **1000 HP Can + Normal 10 Kalp Barı:** Gerçek canın 1000 olur, kalp barı ekranı kaplamaması için 10 kalp olarak ölçeklenir.
- **8 Aktif Güç:** `/herobrine lightning | blink | fireball | summon | storm | curse | meteor | shrine` (+ envantere gelen sağ tık güç eşyaları).

## Hata Çıkarsa?
GitHub Actions ekranında kırmızı çarpı görürsen hata satırlarını kopyalayıp buraya yapıştır, hemen düzeltip yeni zip vereyim.
