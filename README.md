# 📦 Paketleme Bandında Parti Seçimi (Proje 18)

**İstanbul Kent Üniversitesi** — Bilgisayar Mühendisliği Bölümü (2. Sınıf)  
**Ders:** BİL207 Sayısal Mantık Tasarımı  

Gerçek bir endüstriyel paketleme bandı senaryosunun, 4-bit girişli kombinasyonel lojik devre ile modellenmesi, Karnaugh Haritaları (K-Map) ile optimize edilmesi ve CircuitVerse üzerinde simüle edilmesi projesidir.

---

## 🎯 Proje Özeti

Bu sistem, bir üretim bandına gelen **0–15** arasındaki ürün siparişlerini ($N$) anlık olarak analiz eder ve bellek (memory) kullanmadan tamamen kombinasyonel lojik kapılarla iki farklı ambalajlama kararını üretir:

* **Giriş ($A, B, C, D$):** 4-bit işaretsiz tam sayı ($N = 8A + 4B + 2C + 1D$, $A$: MSB, $D$: LSB).
* **Çıkış 1 ($Y1$ — Dörtlü Kutu):** Sadece 4 ile 10 (dahil) arasındaki siparişler için kutu hazırlar.
  * Kural: $4 \le N \le 10 \implies Y1 = 1$
* **Çıkış 2 ($Y2$ — Ek Poşet):** Sipariş toplu ambalaj sınırının altındaysa ($N \le 10$) ve ürünler dörderli gruplandığında 2 veya 3 ürün artıyorsa ek poşet ekler.
  * Kural: $(N \le 10) \land (N \bmod 4 \in \{2, 3\}) \implies Y2 = 1$
* **Toplu Ambalaj Kuralı:** $N > 10$ durumlarında sistem doğrudan toplu ambalaja yönlendirir; hem $Y1$ hem de $Y2$ çıkışı `0` olarak üretilir.

---

## 📊 Doğruluk Tablosu

| Sipariş ($N$) | $A$ (8) | $B$ (4) | $C$ (2) | $D$ (1) | $Y1$ (Kutu) | $Y2$ (Poşet) | Durum |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | 0 | 0 | 0 | 0 | **0** | **0** | İşlem Yok |
| **1** | 0 | 0 | 0 | 1 | **0** | **0** | İşlem Yok |
| **2** | 0 | 0 | 1 | 0 | **0** | **1** | Sadece Ek Poşet |
| **3** | 0 | 0 | 1 | 1 | **0** | **1** | Sadece Ek Poşet |
| **4** | 0 | 1 | 0 | 0 | **1** | **0** | Sadece Dörtlü Kutu |
| **5** | 0 | 1 | 0 | 1 | **1** | **0** | Sadece Dörtlü Kutu |
| **6** | 0 | 1 | 1 | 0 | **1** | **1** | Kutu + Ek Poşet |
| **7** | 0 | 1 | 1 | 1 | **1** | **1** | Kutu + Ek Poşet |
| **8** | 1 | 0 | 0 | 0 | **1** | **0** | Sadece Dörtlü Kutu |
| **9** | 1 | 0 | 0 | 1 | **1** | **0** | Sadece Dörtlü Kutu |
| **10** | 1 | 0 | 1 | 0 | **1** | **1** | Kutu + Ek Poşet |
| **11** | 1 | 0 | 1 | 1 | **0** | **0** | Toplu Ambalaj (İptal) |
| **12** | 1 | 1 | 0 | 0 | **0** | **0** | Toplu Ambalaj (İptal) |
| **13** | 1 | 1 | 0 | 1 | **0** | **0** | Toplu Ambalaj (İptal) |
| **14** | 1 | 1 | 1 | 0 | **0** | **0** | Toplu Ambalaj (İptal) |
| **15** | 1 | 1 | 1 | 1 | **0** | **0** | Toplu Ambalaj (İptal) |

---

## 🧮 Minterm İfadeleri ve Boolean Sadeleştirme

Doğruluk tablosundan elde edilen Çarpımların Toplamı (SOP) minterm ifadeleri, 4-değişkenli Karnaugh Haritaları (K-Map) kullanılarak donanım maliyetini ve kapı gecikmesini en aza indirecek şekilde sadeleştirilmiştir.

### Çıkış 1: Dörtlü Kutu ($Y1$)
* **Minterm Listesi:** $Y1(A, B, C, D) = \Sigma m(4, 5, 6, 7, 8, 9, 10)$
* **Sadeleştirilmiş Denklem:**
  $$Y1 = A'B + AB'C' + AB'D'$$

### Çıkış 2: Ek Poşet ($Y2$)
* **Minterm Listesi:** $Y2(A, B, C, D) = \Sigma m(2, 3, 6, 7, 10)$
* **Sadeleştirilmiş Denklem:**
  $$Y2 = A'C + B'CD'$$
  *(Alternatif paranteze alınmış form: $Y2 = C(A' + B'D')$)*

---

## ⚙️ Donanım Mimarisi ve Simülasyon

* **Ortak Veri Yolu (Bus) Optimizasyonu:** $Y1$ ve $Y2$ devreleri birleştirilirken `NOT` (Değil) kapıları ortak kullanılmıştır. $A'$, $B'$ ve $D'$ hatlarının paylaşılmasıyla toplam kapı sayısı, donanım maliyeti ve sinyal gecikmesi düşürülmüştür.
* **Simülasyon Platformu:** Devre tasarımı ve canlı doğrulama **CircuitVerse** üzerinde gerçekleştirilmiştir.
  * 🔗 **CircuitVerse Simülasyon Linki:** *(Buraya proje linkinizi ekleyebilirsiniz)*

---

## ✅ Test ve Doğrulama Senaryoları

| Senaryo | Sipariş ($N$) | Giriş ($ABCD$) | Beklenen / Gözlenen Çıkış | Açıklama |
| :--- | :---: | :---: | :---: | :--- |
| **Senaryo 1** | 3 | `0011` | `Y1 = 0`, `Y2 = 1` | Çok küçük sipariş (Kutu YOK, Poşet VAR) |
| **Senaryo 2** | 6 | `0110` | `Y1 = 1`, `Y2 = 1` | Hedef aralık içi (Kutu VAR, Poşet VAR) |
| **Senaryo 3** | 10 | `1010` | `Y1 = 1`, `Y2 = 1` | Kutu üst sınırı (Kutu VAR, Poşet VAR) |
| **Senaryo 4** | 12 | `1100` | `Y1 = 0`, `Y2 = 0` | Toplu ambalaj sınırı aşımı (İptal) |

---

## 👥 Hazırlayanlar

| Ad Soyad | Öğrenci Numarası |
| :--- | :--- |
| **Tarek SHARABATY** | 2507020015 |
| **Emirhan AKTAŞ** | 2507020076 |
| **Ahmet SOLMAZ** | 2507020077 |
| **Ufuk SÖKMEN** | 2507020070 |
