<p align="center">
  <img src="assets/banner.svg" alt="Q-AeroLink: İHA sürüleri için kuantum destekli haberleşme kaynak yönetimi" width="100%">
</p>

<p align="center">
  <b>Aynı dar haberleşme kaynağını paylaşan İHA'lar arasında kanal, güç ve bant genişliğini anlık olarak yeniden dağıtan karar yazılımı.</b><br>
  <i>A decision layer that reallocates channels, power and bandwidth across a UAV swarm in real time.</i>
</p>

<p align="center">
  <a href="https://sayko89.github.io/Q-AeroLink/"><img alt="Canlı site" src="https://img.shields.io/badge/canl%C4%B1-siteyi%20a%C3%A7-FFB547?style=flat-square&labelColor=0A0F16"></a>
  <img alt="Aşama: MVP" src="https://img.shields.io/badge/a%C5%9Fama-MVP%20%C2%B7%20m%C3%BC%C5%9Fteri%20do%C4%9Frulama-7FA7C9?style=flat-square&labelColor=0A0F16">
  <img alt="Program: TÜBİTAK HANGAR BİGG" src="https://img.shields.io/badge/program-T%C3%9CB%C4%B0TAK%20HANGAR%20B%C4%B0GG-7FA7C9?style=flat-square&labelColor=0A0F16">
  <img alt="Çekirdek: QUBO, QAOA ve klasik" src="https://img.shields.io/badge/%C3%A7ekirdek-QUBO%20%C2%B7%20QAOA%20%2B%20klasik-5CD6A0?style=flat-square&labelColor=0A0F16">
  <img alt="Derleme adımı yok" src="https://img.shields.io/badge/derleme-yok%20%C2%B7%20tek%20HTML-8FA0B5?style=flat-square&labelColor=0A0F16">
</p>

<p align="center">
  <a href="https://sayko89.github.io/Q-AeroLink/"><b>Siteyi aç</b></a> &nbsp;·&nbsp;
  <a href="https://sayko89.github.io/Q-AeroLink/#simulasyon">Simülasyonu çalıştır</a> &nbsp;·&nbsp;
  <a href="#simülasyon-nasıl-çalışıyor">Nasıl çalışıyor</a> &nbsp;·&nbsp;
  <a href="#yerelde-açmak">Yerelde açmak</a>
</p>

<br>

## Problem

Bir sürüdeki her İHA görüntü, telemetri ve komuta verisini aynı sınırlı kaynak üzerinden gönderir. Bugün bu kaynak çoğunlukla görevden önce sabit olarak dağıtılıyor. Koşullar değiştiği anda en kritik veri geride kalıyor:

- **Savunmada** karıştırma (elektronik harp) kanalları daraltır; hedef görüntüsü ve komuta bağlantısı kesilir.
- **Afette** şebeke çöker. 6 Şubat depreminde Turkcell'in 3.300 baz istasyonundan 1.600'ü kapandı ve arama-kurtarma İHA'ları geriye kalan dar telsiz kaynağını paylaşmak zorunda kaldı.
- **Operasyonda** araç sayısı arttıkça operatör, öncelik ve kanal ayarlarına elle yetişemez.

Q-AeroLink yeni bir telsiz ya da veri linki değil. Mevcut altyapının üstüne entegrasyonla eklenen, kaynağın kime ne kadar verileceğine saniyenin altında karar veren bir yazılım katmanı.

<br>

## Ekranlar

<p align="center">
  <img src="assets/genel.jpg" alt="Genel bakış sekmesi: 'Sürü büyüse de bağlantı kopmasın' başlığı, sistem durumu tablosu ve bölümlere giden kısayol kartları." width="49%">
  <img src="assets/simulasyon.jpg" alt="Simülasyon sekmesi: harita üzerinde İHA'lar, kırmızı karıştırma bölgesi, yer kontrol istasyonuna giden bağlantılar; sağda karar modu, senaryo seçimi ve anlık ölçümler." width="49%">
</p>
<p align="center">
  <img src="assets/kimin-icin.jpg" alt="Kimin için sekmesi: savunma, afet ve enerji segmentleri için kaynağı yöneten kişinin işi, zorlandığı an ve kazancı." width="49%">
  <img src="assets/senaryolar.jpg" alt="Senaryolar sekmesi: karıştırma altında 12 İHA'lık keşif senaryosunun durum, sorun, Q-AeroLink ve sonuç adımları." width="49%">
</p>

<br>

## Sitede neler var

Site, üstteki sekmelerle gezilen tek sayfalık bir uygulama. Her sekmenin kendi bağlantısı var (ör. `#simulasyon`), böylece belirli bir bölüm doğrudan paylaşılabiliyor.

| Sekme | İçerik |
|---|---|
| **Genel bakış** | Tek cümlelik değer önerisi, sistem durumu ve bölümlere kısayollar |
| **Problem** | Savunma, afet ve operasyon tarafında kaynağın neden yetmediği |
| **Kimin için** | Üç müşteri segmenti: kaynağı yöneten kişinin işi, zorlandığı an, kazancı |
| **Çözüm** | Girdi → QUBO modeli → QAOA + klasik çözücü → karar akışı |
| **Simülasyon** | Statik plan ile Q-AeroLink'i yan yana karşılaştıran canlı prototip |
| **Senaryolar** | Sınır keşfi, deprem arama-kurtarma ve hat denetimi kullanım senaryoları |
| **Farkımız** | Statik plan, kural tabanlı QoS ve operatör müdahalesiyle karşılaştırma |
| **İş birliği** | Keşif, pilot ve entegrasyon modelleri; görüşmelerden beklenen katkılar |
| **Neden kuantum** | Kuantumun rolü, hibrit yaklaşım ve açık soru (500 ms altı karar) |
| **Yol haritası** | Aşamalar, kritik varsayımlar (P1, M2, T1) ve başarı ölçütü |
| **Ekip** | Ekip üyeleri, alanları ve iletişim |

<br>

## Simülasyon nasıl çalışıyor

```mermaid
flowchart LR
    A["İHA sürüsü<br>konum · kanal kalitesi · öncelik"] --> B["Kanal modeli<br>mesafe + sönümleme + karıştırma"]
    B --> C{"Karar modu"}
    C -->|Statik plan| D["Sabit kanal<br>eşit paylaşım"]
    C -->|Q-AeroLink| E["Her 0,9 sn yeniden atama<br>önce kritik akış"]
    D --> F["Ölçümler<br>kritik veri teslim · gecikme · kopuk bağlantı"]
    E --> F
```

1. **Sürü.** 4 ile 18 arasında İHA, harita üzerinde kendi devriye yörüngelerinde uçar. Her birkaç saniyede bir İHA kritik bir şey görür (hedef, enkaz altı sinyal, hat arızası) ve önceliği yükselir. Kritik akış 4 Mbps, normal akış 1,5 Mbps ister.
2. **Kanal modeli.** Bağlantı kalitesi, yer kontrol istasyonuna uzaklıkla düşer ve zamanla hafifçe dalgalanır. Kırmızı bölgenin içindeki araçların bozulan kanallardaki kalitesi onda birine iner.
3. **Statik plan.** Her İHA görev başında atanan kanalda kalır, kanal kapasitesi araçlar arasında eşit bölünür.
4. **Q-AeroLink.** Karar motoru her 0,9 saniyede kritik araçlardan başlayarak her İHA'yı "kalite × boş kapasite" değeri en yüksek kanala taşır. Kanal içinde önce kritik akışın ihtiyacı karşılanır, kalan kapasite diğerlerine bölünür.
5. **Ölçümler.** İki yöntem her an aynı koşullarda hesaplanır. Ekranda kritik veri teslim oranı, ortalama gecikme, yetersiz bağlantı sayısı (0,4 Mbps altı) ve karar süresi gösterilir.

| Senaryo | Kanal | Bozulan kanallar | Kritik olay |
|---|---|---|---|
| Savunma · sınır keşfi | 4 × 5 Mbps | K1, K2 (karıştırma) | Hedef tespiti |
| Afet · arama-kurtarma | 3 × 4 Mbps | K1 (parazit) | Enkaz altı sinyal |
| Enerji · hat denetimi | 4 × 6 Mbps | K1, K3 (elektromanyetik girişim) | Hat arızası |

> **Not:** Bu temsili bir prototiptir. Sayılar basitleştirilmiş bir kanal modelinden üretilir, gerçek saha ölçümü değildir. Demodaki karar motoru, QUBO probleminin klasik sezgisel bir yaklaşımıyla çalışır; karar süresi de temsilidir.

<br>

## Neden kuantum

Kanal, güç ve bant ataması, araç ve kanal sayısı arttıkça olasılıkları hızla büyüyen bir kombinatoryal problem. Bu problem bir **QUBO** olarak yazılabiliyor ve doğrudan **QAOA** gibi kuantum algoritmalarına verilebiliyor.

Kuantum üstünlüğü varsaymıyoruz: aynı problemi QAOA ile ve klasik çözücülerle çözüp sonuçları yan yana raporluyoruz. Sahada hangisi daha iyiyse o çalışacak. Kararın 500 ms altında üretilip üretilemeyeceği henüz doğrulanmadı ve ilk test hedeflerimizden biri.

<br>

## Proje yapısı

| Dosya | Görevi |
|---|---|
| [`index.html`](index.html) | Sitenin tamamı: sekmeler, simülasyon, senaryolar, iletişim formu |
| [`assets/`](assets) | README görselleri: banner ve ekran görüntüleri |
| [`.github/workflows/pages.yml`](.github/workflows/pages.yml) | `main` dalına her push'ta siteyi GitHub Pages'e yayınlar |

Düz HTML, CSS ve JavaScript; çatı (framework) yok, derleme adımı yok. Simülasyon `<canvas>` üzerinde çizilir. Yazı tipleri Google Fonts'tan yüklenir.

<br>

## Yerelde açmak

```bash
git clone https://github.com/sayko89/Q-AeroLink.git
cd Q-AeroLink
python3 -m http.server 8000      # ardından http://localhost:8000 adresini açın
```

Ya da `index.html` dosyasını doğrudan tarayıcıda açın. Siteyi güncellemek için `index.html` dosyasını değiştirip `main` dalına push etmeniz yeterli; yayın yaklaşık bir dakika içinde yenilenir.

<br>

## Yol haritası

- [x] Problem/İhtiyaç Analizi, Değer Önerisi ve İş Modeli Kanvasları
- [x] Canlı simülasyonlu tanıtım sitesi
- [ ] Savunma ve afet tarafında en az 10 müşteri görüşmesi (P1, M2)
- [ ] QAOA ve klasik çözücü karşılaştırması; 500 ms karar süresi testi (T1)
- [ ] Gerçekçi kanal modeliyle 5, 10 ve 20 İHA'lık testler: statik plana göre en az %10 iyileşme hedefi
- [ ] Bir İHA üreticisiyle pilot entegrasyon

<br>

## Ekip

| | Alan | |
|---|---|---|
| **Emir Metin** | Uçak-Uzay Mühendisliği | Proje yürütücüsü; İHA platformu ve uçuş testleri |
| **Safiye Özkan** | Yazılım Mühendisliği | Kuantum takım kaptanı; veri ve optimizasyon |
| **Uğur Furkan Yeşil** | Elektrik-Elektronik Mühendisliği | Aviyonik ve QUBO modelleme |

İletişim ve pilot görüşmesi talepleri için sitenin [Pilot görüşmesi](https://sayko89.github.io/Q-AeroLink/#iletisim) sayfasına bakabilirsiniz.

<p align="center"><sub>Q-AeroLink · Periapsis · TÜBİTAK HANGAR BİGG · 2026</sub></p>
