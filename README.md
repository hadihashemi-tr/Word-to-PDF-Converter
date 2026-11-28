# Word to PDF Converter

![Version](https://img.shields.io/badge/version-1.1-blue) ![Platform](https://img.shields.io/badge/platform-Windows-blue) ![Language](https://img.shields.io/badge/interface-Türkçe-green)

**Word PDF Dönüştürücü** — Windows için ücretsiz toplu Word PDF dönüştürme programı. DOC ve DOCX belgelerini PDF'e dönüştürür; Excel VBA yalnızca çalışma altyapısıdır. Excel dosyalarını PDF'e dönüştürmez.

[Resmi tanıtım sitesi](https://hadi-excel-word-to-pdf.hadihashemi-tr.chatgpt.site)

## Türkçe

### Özellikler
- DOC ve DOCX dosyalarını toplu dönüştürme.
- Kaynak ve hedef klasör seçimi; son klasörleri hatırlama ve Gözat penceresini seçili klasörde açma.
- Türkçe/İngilizce karşılama ekranı, güvenli makro talimatları ve GitHub bağlantısı.
- İlerleme çubuğu, başarı ve hata sayaçları, zaman damgalı işlem kayıtları.
- Mevcut PDF dosyalarının üzerine yazmadan çalışma.
- Ayrı Excel oturumunda bağımsız form görünümü.

### Sistem gereksinimleri
Windows, masaüstü Microsoft Excel ve Microsoft Word. Excel Online ve macOS desteklenmez.

### İndirme ve kurulum
**[v1.1 — WordToPdf.xlsm indir](../../releases/download/v1.1/WordToPdf.xlsm)** · [Tüm sürümler](../../releases)

1. WordToPdf.xlsm dosyasını istediğiniz klasöre kaydedin.
2. Dosyayı açın ve karşılama ekranındaki güvenli makro talimatlarını izleyin. Bağımsız form görünümü için isteğe bağlı olarak Windows'ta yeni bir kısayol oluşturun.
3. Hedef alanına aşağıdaki örneği yazın; Excel ve XLSM yollarını kendi bilgisayarınıza göre düzenleyin.

```text
"C:\Program Files\Microsoft Office\root\Office16\EXCEL.EXE" /x "C:\WordToPDF\WordToPdf.xlsm"
```

4. Bağımsız görünüm için uygulamayı bu kısayoldan çalıştırın. /x ayrı Excel oturumu sağlar.
5. Makrolar engellenirse dosyanın kaynağını doğrulayın. Yalnız güveniyorsanız dosyaya özel Office/Windows güvenlik seçeneklerini kullanın; tüm makroları etkinleştirmeyin ve kurumsal güvenlik politikalarını aşmayın.

Not: Aynı Excel oturumunda başka kitaplar açıksa karşılama ekranı form ile birlikte görünebilir.

### Kullanım
Kaynak Word klasörünü ve hedef PDF klasörünü seçin. Dönüştürme düğmesine basın. İşlem sonuçlarını sayaçlardan ve log alanından takip edin. Alt klasörler taranmaz; mevcut PDF'ler atlanır.

## English

A free batch Word to PDF converter for Windows that converts DOC and DOCX documents to PDF. Excel VBA is the underlying runtime; Excel files are not converted. The interface is in Turkish.

[Official product website](https://hadi-excel-word-to-pdf.hadihashemi-tr.chatgpt.site)

**Requirements:** Windows desktop Microsoft Excel and Word. Not supported on Excel Online or macOS.

**Installation:** [Download v1.1 — WordToPdf.xlsm](../../releases/download/v1.1/WordToPdf.xlsm). Open the workbook and follow the bilingual Welcome sheet instructions. For an optional standalone view, create a Windows shortcut using the command shown above, adjusting both paths to match your installation. Launch using the /x switch to isolate the Excel instance. Only enable macros for files you trust; never enable all macros or bypass organizational policies. If other workbooks are open in the same Excel instance, the Welcome sheet may remain visible alongside the form.

**Usage:** Select the source and destination folders, then start conversion. DOC and DOCX files in the selected folder are converted; subfolders are not scanned. Existing PDFs are skipped. Progress, success/failure counts and timestamped logs are displayed. Source and destination folders are remembered per Windows user; Browse opens the selected existing folder.

## Release history / Sürüm geçmişi

- **v1.1:** Bilingual Welcome screen, saved folders, improved folder picker.
- **v1.0:** Initial batch conversion release.

## Distribution / Dağıtım

Free to use. Source code is not publicly licensed or distributed separately. The workbook's VBA project is locked for viewing; this is not a guarantee against reverse engineering.

Copyright © 2026 Hadi Hashemi. All rights reserved.
