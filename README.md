

# 🚀 Daily Data Scraper

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-yellow)
![CI](https://github.com/bahattinyunus/daily-data-scraper/actions/workflows/ci.yml/badge.svg?branch=main)

Basit, özelleştirilebilir ve günlük veri çekme işlerini otomatikleştirmek için hazırlanmış bir Python scraper örneğidir. Hedef siteyi düzenleyip istediğiniz veriyi çekmek ve `data/` klasörüne kaydetmek üzere tasarlanmıştır.

**Değişiklikler:** Repoya temel bir `scraper.py`, `requirements.txt`, `.gitignore`, `data/.gitkeep` ve bu README'nin iyileştirilmiş hali eklendi. Ayrıca `LICENSE` (MIT), basit bir CI workflow ve katkı yönergeleri de eklendi.

---

**Öne Çıkanlar:**
- `scraper.py`: `https://example.com` örneğini çeker ve `data/output.csv` ile `data/output.json` ekler.
- Kolayca hedef URL ve parsing mantığını değiştirerek özelleştirilebilir.

---

**Hızlı Başlangıç (Windows PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r .\requirements.txt
python .\scraper.py
```

Çalıştırdıktan sonra `data/output.csv` ve `data/output.json` oluşacaktır.

---

**Neler eklendi / yapılabilir geliştirmeler**
- CI: Syntax kontrol için GitHub Actions workflow (`.github/workflows/ci.yml`).
- Lisans: `LICENSE` (MIT).
- Katkı: `CONTRIBUTING.md` eklendi.
- İyileştirme önerileri: CLI argümanları, logging, retry/backoff, hedeflenen scraper sınıfları, testler.

---

## Lisans

Bu proje MIT lisansı ile lisanslanmıştır — ayrıntılar için `LICENSE` dosyasına bakınız.



# 🌐 Daily Data Scraper – Part 2: Web Veri Avcısının Gücü Artıyor

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Status](https://img.shields.io/badge/Status-Enhanced-purple)
![License](https://img.shields.io/badge/License-MIT-yellowgreen)

---

### 🚀 Yeni Özellikler ve Gelişmeler

**Part 2**, klasik scraper’ın ötesine geçiyor. Artık sadece veriyi çekmekle kalmıyor, onu **akıllıca yönetiyor, analiz ediyor ve görselleştiriyor**.  

- 📅 **Zaman damgası ve geçmiş kayıt takibi** – artık günlük, haftalık ve aylık trendleri gözlemleyebilirsin.  
- 📊 **Basit istatistik ve analiz** – kelime sayısı, en çok tekrar eden başlıklar, artış/azalış trendleri.  
- 🌈 **Renkli ve okunabilir CSV/Excel çıktıları** – verin hem kullanışlı hem göze hoş.  
- 🤖 **Otomatik tekrar çekme & loglama** – hata aldığında tekrar deniyor, başarılı çekimleri logluyor.  
- 🔗 **Çoklu site desteği** – tek script ile farklı sitelerden veri çekebilirsin.  

---

### 💻 Gelişmiş Kullanım

1. **Repo’yu klonla**:
```bash
git clone https://github.com/yourusername/daily-data-scraper.git
cd daily-data-scraper
````

2. **Gerekli paketleri yükle**:

```bash
pip install -r requirements.txt
```

3. **Scripti çalıştır**:

```bash
python scraper_part2.py
```

4. **Opsiyonel parametreler**:

* `--site` → Hangi siteyi çekmek istediğini belirle
* `--format` → CSV veya JSON çıktısı seç
* `--daily` → Günlük otomatik çekme aktif/pasif

---

### 🔥 Örnek Çıktılar

* **Günlük teknoloji haberleri trend tablosu**
* **Döviz kurlarının haftalık değişim grafiği**
* **Hava durumu geçmiş kaydı ile analiz**

---

### 🛠️ Tech Stack (Enhanced)

* **Python 3.x** – güçlü ve esnek
* **Requests & BeautifulSoup** – veri çekme kralı
* **pandas & openpyxl** – veriyi düzenle ve Excel’e aktar
* **matplotlib / seaborn** – basit görselleştirme
* **logging** – hata ve süreç takibi

---

### 🌟 Katkıda Bulunmak

* Yeni siteler ekle, scraping algoritmasını geliştir
* Analiz ve görselleştirme modüllerini ekle
* Pull request ile projeyi büyüt

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<a href="https://github.com/ARAT-DYNAMICS">
  <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING%20%26%20OPEN%20SOURCE-0B1F3A?style=for-the-badge" alt="Arat Dynamics" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-163A5F?style=for-the-badge" alt="Project focus: YAPAY ZEKA" />
<img src="https://img.shields.io/badge/OPEN%20SOURCE-ARAT%20DYNAMICS-8B6F47?style=for-the-badge" alt="Open source by Arat Dynamics" />

<br/><br/>

<sub><strong>BUILDING WHAT COMES NEXT</strong></sub><br/>
<sub>Designed &amp; engineered by</sub><br/>
<a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a>
&nbsp;&middot;&nbsp;
<strong>Bahattin Yunus ÇETİN</strong>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
