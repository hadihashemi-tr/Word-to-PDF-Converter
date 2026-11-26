# Excel Word to PDF Converter

![Version](https://img.shields.io/badge/version-1.0-blue) ![Platform](https://img.shields.io/badge/platform-Windows-blue) ![Language](https://img.shields.io/badge/interface-Türkçe-green)

**Word PDF Dönüştürücü** — Microsoft Excel üzerinden Word belgelerini toplu olarak PDF dosyalarına dönüştüren ücretsiz bir uygulama.

## Türkçe

### Özellikler
- DOC ve DOCX dosyalarını toplu dönüştürme.
- Kaynak ve hedef klasör seçimi.
- İlerleme çubuğu, başarı ve hata sayaçları, zaman damgalı işlem kayıtları.
- Mevcut PDF dosyalarının üzerine yazmadan çalışma.
- Ayrı Excel oturumunda bağımsız form görünümü.

### Sistem gereksinimleri
Windows, masaüstü Microsoft Excel ve Microsoft Word. Excel Online ve macOS desteklenmez.

### İndirme ve kurulum
v1.0 dağıtım dosyası henüz yüklenmedi. Yayınlandığında [Releases](../../releases) bölümünden indirilebilir.

1. WordToPdf.xlsm dosyasını istediğiniz klasöre kaydedin.
2. Windows'ta yeni bir kısayol oluşturun.
3. Hedef alanına aşağıdaki örneği yazın; Excel ve XLSM yollarını kendi bilgisayarınıza göre düzenleyin.

```text
"C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE" /x "C:\WordToPDF\WordToPdf.xlsm"
```

4. Uygulamayı bu kısayoldan çalıştırın. /x ayrı Excel oturumu sağlar.
5. Makrolar engellenirse dosyanın kaynağını doğrulayın. Yalnız güveniyorsanız dosyaya özel Office/Windows güvenlik seçeneklerini kullanın; genel makro güvenliğini düşürmeyin.

### Kullanım
Kaynak Word klasörünü ve hedef PDF klasörünü seçin. Dönüştürme düğmesine basın. İşlem sonuçlarını sayaçlardan ve log alanından takip edin. Alt klasörler taranmaz; mevcut PDF'ler atlanır.

## English

A free Windows Excel VBA utility for batch conversion of Word documents to PDF. The interface is in Turkish.

**Requirements:** Windows desktop Microsoft Excel and Word. Not supported on Excel Online or macOS.

**Installation:** The v1.0 download is pending publication. Once available, download the workbook from [Releases](../../releases). Create a Windows shortcut using the command shown above, adjusting both paths to match your installation. Launch using the /x switch to isolate the Excel instance. Only enable macros for files you trust.

**Usage:** Select the source and destination folders, then start conversion. DOC and DOCX files in the selected folder are converted; subfolders are not scanned. Existing PDFs are skipped. Progress, success/failure counts and timestamped logs are displayed.

## Distribution / Dağıtım

Free to use. Source code is not publicly licensed or distributed separately. The workbook's VBA project is locked for viewing; this is not a guarantee against reverse engineering.

Copyright © 2026 Hadi Hashemi. All rights reserved.
