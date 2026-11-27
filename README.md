<div align="center">

<img src="assets/logo.png" alt="T-Desk Viewer Logo" width="96" height="96" />

<h1>T-Desk Viewer</h1>

<p>
  <strong>PDF, Office belgeleri, e-kitaplar, kod dosyaları ve ZIP arşivlerini tek çatı altında çevrimdışı ve reklamsız açan hızlı Android belge görüntüleyici.</strong>
</p>

<p>
  <a href="https://github.com/taha-sa/tdesk-viewer-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/taha-sa/tdesk-viewer-releases?style=for-the-badge&label=S%C3%BCr%C3%BCm&color=059669" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android%208.0%2B-1F2937?style=for-the-badge&logo=android&logoColor=10B981" alt="Platform" />
  <img src="https://img.shields.io/badge/Diller-TR%20%C2%B7%20EN%20%C2%B7%20DE-1F2937?style=for-the-badge" alt="Diller" />
  <a href="https://github.com/taha-sa/tdesk-viewer-releases/releases">
    <img src="https://img.shields.io/github/downloads/taha-sa/tdesk-viewer-releases/total?style=for-the-badge&label=%C4%B0ndirme&color=D97706" alt="Downloads" />
  </a>
</p>

<p>
  <a href="#-desteklenen-dosya-formatları">Formatlar</a> •
  <a href="#-öne-çıkan-özellikler">Özellikler</a> •
  <a href="#-indir-ve-kur">İndir & Kur</a> •
  <a href="#-gizlilik-ve-güvenlik">Güvenlik</a> •
  <a href="#-t-suite-ekosistemi">T-Suite</a>
</p>

</div>

<p align="center">
  <img src="assets/screenshot.png" alt="T-Desk Viewer Android Arayüzü" width="280" />
</p>

> **Not:** Bu depo yalnızca resmi imzalı Android kurulum paketini (`.apk`) ve `SHA-256` doğrulama özetini barındırır.

---

## 📄 Desteklenen Dosya Formatları

| Kategori | Formatlar | Yetenekler |
|---|---|---|
| **PDF Belgeleri** | `PDF` | Çift motor (Gelişmiş + Hızlı), Chrome hızında tam metin arama ve piksel hassasiyetinde vurgulama |
| **Office & Sunum** | `DOCX`, `XLSX`, `CSV`, `PPTX` | Temiz mobil okuma, tablo düzenleme ve **T-Bridge ile PC'ye kablosuz sunum** |
| **Kitap & Doküman** | `EPUB`, `Markdown (.md)` | Akıcı okuma deneyimi ve belge/bölüm içi arama |
| **Kod & Metin** | `TXT`, `JSON`, `JS/TS`, `PY`, `CS`, `HTML`, `CSS` vb. | Satır numaralı görüntüleme, uygulama içi düzenleme ve dışa aktarma |
| **Medya & Arşiv** | `PNG/JPG/WEBP`, `ZIP` | Yakınlaştırmalı görsel inceleme ve arşiv içeriğini çıkarma gerekmeden gezme |

---

## ✨ Öne Çıkan Özellikler

| Özellik | Detay |
|---|---|
| 🔍 **Chrome Hızında PDF Arama & Vurgulama** | Türkçe (`İ/I/ı/i`) uyumlu, çok kelimeli ifadeleri ve satır arası bölünmüş sözcükleri yakalayan yüksek hızlı arama motoru ve net eşleşme vurgulaması. |
| ⚙️ **Çift PDF Motoru** | Günlük belgelerde tam arama destekli **Gelişmiş Motor**; 60 MB üzeri devasa PDF'lerde akıcı sayfa geçişi sunan **Hızlı Yerel Motor** (otomatik geçiş destekli). |
| 🎯 **T-Bridge Kablosuz Sunum Kumandası** | Telefondaki sunumunuzu tek dokunuşla **T-Bridge** üzerinden bilgisayar ekranına gönderin ve telefonunuzu slayt kumandasına çevirin. |
| ✏️ **Yerleşik Kod & Tablo Düzenleme** | Kod, metin ve CSV/tablo dosyalarını doğrudan telefonunuzda düzenleyin, kaydedin ve dilediğinizde paylaşarak dışa aktarın. |
| 🔐 **Uygulama Kilidi & Favoriler** | Hassas belgelerinizi biyometrik/cihaz kilidiyle koruyun; sık kullandığınız belgeleri favorilere sabitleyin. |
| 🔄 **Akıllı Güncelleme Sistemi** | Uygulama içi OTA kod güncellemeleri ve GitHub Releases üzerinden tek dokunuşla yeni sürüm denetimi. |

---

## 📥 İndir ve Kur

### 👉 [En Son Sürümü İndir (Latest Release)](https://github.com/taha-sa/tdesk-viewer-releases/releases/latest)

| Dosya | Açıklama | Platform |
|---|---|---|
| `T-Desk-Viewer-1.2.0.apk` | Resmi imzalı Android kurulum paketi | Android 8.0+ |
| `SHA256SUMS.txt` | Bütünlük doğrulama özeti (SHA-256) | Tümü |

<details>
<summary><strong>📌 Kurulum Notları (Bilinmeyen Kaynaklar · Güncelleme · SHA-256)</strong></summary>

<br/>

- **İlk Kurulum:** İndirdiğiniz `.apk` dosyasını açtığınızda Android izin isterse *"Bu kaynaktan uygulamalara izin ver"* seçeneğini onaylayın.
- **Google Play Protect Uyarısı:** Uygulama Play Store dışında doğrudan imzalı APK olarak dağıtıldığı için kurulum sırasında Play Protect uyarısı çıkabilir; **Yine de yükle** seçeneğiyle (veya Play Store → Play Protect'i geçici kapatarak) kurulumu tamamlayabilirsiniz.
- **Veri Kaybı Olmadan Güncelleme:** Tüm sürümler aynı resmi EAS anahtarıyla imzalanır; yeni sürümleri eski uygulamanın üzerine doğrudan kurabilirsiniz.

```powershell
Get-FileHash .\T-Desk-Viewer-1.2.0.apk -Algorithm SHA256
# Çıktıyı sürüm sayfasındaki SHA256SUMS.txt ile karşılaştırın.
```

</details>

---

## 💻 Sistem Gereksinimleri

- **İşletim Sistemi:** Android 8.0 (Oreo) veya üzeri
- **Arayüz Dilleri:** Türkçe (TR) · English (EN) · Deutsch (DE)

---

## 🔒 Gizlilik ve Güvenlik

- **Tamamen Çevrimdışı:** Belgeleriniz cihazınızdan dışarı çıkmaz; buluta yükleme, hesap girişi veya internet zorunluluğu yoktur.
- **Sıfır Telemetri & Reklamsız:** Analitik, takip kodu veya araya giren reklamlar içermez.

---

## 🧩 T-Suite Ekosistemi

| Uygulama | Ne İşe Yarar? | Platform | Sürüm Deposu |
|---|---|---|---|
| **T-Bridge** | Windows & Android arası dosya, pano, bildirim, kumanda ve T-Suite Hub | Windows, Android | [taha-sa/t-bridge-releases](https://github.com/taha-sa/t-bridge-releases) |
| **T-Downloader** | Çok parçacıklı indirme yöneticisi + video/HLS + tarayıcı eklentisi | Windows, Chrome/Edge/Brave | [taha-sa/t-downloader-releases](https://github.com/taha-sa/t-downloader-releases) |
| **T-DeskTree** | NTFS MFT ultra hızlı disk & klasör analizi + Treemap | Windows | [taha-sa/t-desktree-releases](https://github.com/taha-sa/t-desktree-releases) |
| **T-RamCash** | 5 katmanlı RAM temizleyici ve canlı sistem tepsisi izleyici | Windows | [taha-sa/t-ramcash-releases](https://github.com/taha-sa/t-ramcash-releases) |
| **T-Desk Viewer** *(bu depo)* | PDF, Office, EPUB, Kod & ZIP mobil belge görüntüleyici | Android | [taha-sa/tdesk-viewer-releases](https://github.com/taha-sa/tdesk-viewer-releases) |

<details>
<summary><strong>🇬🇧 English Summary</strong></summary>

<br/>

**T-Desk Viewer** is a fast, ad-free, 100% offline all-in-one Android document viewer supporting **PDF, DOCX, XLSX/CSV, PPTX, EPUB, Markdown, Code/Text, Images, and ZIP**. Features dual PDF engines (Chrome-speed search with pixel-accurate highlighting + native fast engine for huge files), wireless PC presentation remote via T-Bridge, built-in code/table editing, biometric app lock, and zero telemetry in Turkish, English, and German.

</details>

---

<p align="center">
  Hata bildirimi veya özellik önerisi için <a href="https://github.com/taha-sa/tdesk-viewer-releases/issues">Issues</a> sekmesini kullanabilirsiniz · <a href="https://github.com/taha-sa">T-Suite Ekosistemi</a>
</p>