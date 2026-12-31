# Görev 3 – Prompt Deneyleri

Kullanılan araç: [ARAÇ ADI] — Tarih: [TARİH]

## Test istekleri
1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."

## Prompt 1 (basit)
```
Kampüste şu noktalar var: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L.
Hedefim Kütüphane. D-K bağlantısı kapalı.
Sorularıma cevap ver.
```

### Gerçek çıktılar
**Test 1:**
>D–K bağlantısı kapalı olduğu için Giriş'ten (G) Kütüphane'ye (K) gidebileceğin en kısa rota:

G → A → L → K (3 adım)
- Giriş → Asansör → Laboratuvar → Kütüphane

Alternatif olarak daha uzun bir yol izlemek istersen şu rotayı da kullanabilirsin:
- G → D → O → A → L → K (5 adım)

**Test 2:**
> ```
Nereye gideceğini tam bilmiyorsan en mantıklı ilk durak bilgi alabileceğin Danışma (D) olur. (Eğer okul veya kayıtla ilgili resmi bir işlemin varsa Öğrenci İşleri (O) de doğru adres olabilir.)

Şu an bulunduğun noktaya göre Danışma'ya (D) şu rotalarla ulaşabilirsin:
- Giriş'teysen (G):
  - G → D (1 adım)
- Bir önceki rotayla Kütüphane'ye (K) geçtiysen (D–K bağlantısı kapalı olduğu için):
  - K → L → A → G → D (4 adım)
  - Alternatif: K → L → A → O → D (4 adım)

Şu an hangi noktada olduğunu ve nasıl bir işin olduğunu söylersen seni doğrudan doğru birime yönlendirebilirim.
```

**Test 3:**
> ```
Verdiğin haritada Kantin noktası ve bağlantıları yer almadığı için girişten oraya bir rota veya kestirme yol tarif edemiyorum.

İki seçeneğin var:
- Kantinin haritadaki hangi noktalara (örneğin D, A, O gibi) bağlı olduğunu söylersen, girişten en kısa rotayı hemen çıkarabilirim.
- Mevcut haritaya göre yerini öğrenmek için doğrudan Danışma'ya (D) geçebilirsin: G → D (1 adım).
```

## Prompt 2 (yapılandırılmış)
```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
D-K bağlantısı kapalıdır. Kullanıcının kendi hedefi Kütüphanedir (K).

GÖREV: Kullanıcının isteğine göre en kısa rotayı bul.

KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı rotaya ekleme.
- Hedef belli değilse rota verme, önce hedefi sor.
- Haritada olmayan bir yer istenirse bunu açıkça söyle; yer, yön veya mesafe uydurma.

ÇIKTI FORMATI:
Rota: (nokta → nokta)
Adım sayısı:
Uyarı/Not:
Soru veya eksik bilgi varsa yalnızca bunu yaz.
```

### Gerçek çıktılar
**Test 1:**
> ```
Rota: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
Adım sayısı: 3
Uyarı/Not: D-K bağlantısı kapalı olduğu için Kütüphane'ye giden en kısa rota Asansör ve Laboratuvar üzerinden oluşturulmuştur.
```

**Test 2:**
> ```
Nereye gitmek istediğinizi (Giriş, Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri) ve şu an hangi noktada bulunduğunuzu belirtebilir misiniz? Hedefiniz netleştiğinde size en kısa rotayı oluşturabilirim.
```
**Test 3:**
> ```
Kantin haritada yer almamaktadır. Haritada bulunmayan bir nokta için rota, yön veya mesafe bilgisi veremiyorum.

Haritadaki mevcut noktalar olan Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) veya Öğrenci İşleri (O) için yol tarifi isterseniz yardımcı olabilirim.
```

## Karşılaştırma
| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rotayı oluşturma | | |
| Kapalı bağlantıyı dikkate alma | | |
| Eksik bilgide açıklayıcı soru sorma | | |
| Uydurma bilgi vermeme | | |
| Açıklık ve güvenilirlik | | |

## En başarısız test ve Prompt 3
[Sonuçlar alındıktan sonra doldurulacak: başarısız test, Prompt 3, yapılan değişiklikler, gerçek çıktı, karşılaştırma ve en başarılı prompt]
