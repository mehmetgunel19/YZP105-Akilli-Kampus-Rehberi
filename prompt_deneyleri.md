# Görev 3 – Prompt Deneyleri

Kullanılan araç: Gemini — Tarih: 31.12.2026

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
```
D–K bağlantısı kapalı olduğu için Giriş'ten (G) Kütüphane'ye (K) gidebileceğin en kısa rota:

G → A → L → K (3 adım)
- Giriş → Asansör → Laboratuvar → Kütüphane

Alternatif olarak daha uzun bir yol izlemek istersen şu rotayı da kullanabilirsin:
- G → D → O → A → L → K (5 adım)
```

**Test 2:**
```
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
```
Verdiğin haritada Kantin noktası ve bağlantıları yer almadığı için girişten oraya bir rota veya kestirme yol tarif edemiyorum.

İki seçeneğin var:
- Kantinin haritadaki hangi noktalara (örneğin D, A, O gibi) bağlı olduğunu söylersen, girişten en kısa rotayı hemen çıkarabilirim.
- Mevcut haritaya göre yerini öğrenmek için doğrudan Danışma'ya (D) geçebilirsin: G → D (1 adım).
```

**Değerlendirme (kişisel):** Test 1 ve 3 başarılı. Test 2'de hedefi öğrenmeden Danışma'yı seçip rota verdi.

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
```
Rota: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
Adım sayısı: 3
Uyarı/Not: D-K bağlantısı kapalı olduğu için Kütüphane'ye giden en kısa rota Asansör ve Laboratuvar üzerinden oluşturulmuştur.
```

**Test 2:**
```
Nereye gitmek istediğinizi (Giriş, Danışma, Asansör, Kütüphane, Laboratuvar veya Öğrenci İşleri) ve şu an hangi noktada bulunduğunuzu belirtebilir misiniz? Hedefiniz netleştiğinde size en kısa rotayı oluşturabilirim.
```

**Test 3:**
```
Kantin haritada yer almamaktadır. Haritada bulunmayan bir nokta için rota, yön veya mesafe bilgisi veremiyorum.

Haritadaki mevcut noktalar olan Giriş (G), Danışma (D), Asansör (A), Kütüphane (K), Laboratuvar (L) veya Öğrenci İşleri (O) için yol tarifi isterseniz yardımcı olabilirim.
```

**Değerlendirme (kişisel):** Üç testte de beklenen davranışı gösterdi.

## Karşılaştırma (Prompt 1 ve Prompt 2)
| Ölçüt | Prompt 1 | Prompt 2 |
|---|---|---|
| Doğru rotayı oluşturma | Başarılı | Başarılı |
| Kapalı bağlantıyı dikkate alma | Başarılı | Başarılı |
| Eksik bilgide açıklayıcı soru sorma | Kısmen: sordu ama önce tahminle rota verdi | Başarılı: yalnızca soru sordu |
| Uydurma bilgi vermeme | Kantini uydurmadı; Test 2'de kullanıcının Kütüphane'ye geçmiş olabileceğini varsaydı | Başarılı |
| Açıklık ve güvenilirlik | Orta: gereksiz alternatifler, uzun cevap | Yüksek: kısa ve düzenli |

## En başarısız test
**Prompt 1 – Test 2.** Hedef belli değilken Danışma'yı seçti ve istenmeyen rotalar verdi.

## Prompt 3
```
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren bir rehber asistansın.

BAĞLAM: Noktalar: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri.
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L. Her bağlantı 1 adımdır.
D-K bağlantısı kapalıdır. Kullanıcının kendi hedefi Kütüphanedir (K).

GÖREV: Kullanıcının isteğine göre en kısa rotayı bul.

KISITLAMALAR:
- Yalnızca yukarıdaki noktaları ve bağlantıları kullan.
- Kapalı bağlantıyı rotaya ekleme.
- Haritada olmayan bir yer istenirse bunu açıkça söyle; yer, yön veya mesafe uydurma.
- Kullanıcı nereye gideceğini bilmiyorsa hedef seçme, hedef önerme ve rota verme.
- Bu durumda kayıtlı hedefi (Kütüphane) de varsayma.
- Bunun yerine yalnızca iki kısa soru sor: "Ne işlem yapmak istiyorsunuz?" ve "Şu an neredesiniz?" Ardından haritadaki noktaları listele.

ÇIKTI FORMATI:
Hedef belliyse:
Rota: (nokta → nokta)
Adım sayısı:
Uyarı/Not:
Hedef belli değilse yalnızca soruları ve nokta listesini yaz.
```

### Yapılan değişiklikler
- Hedef bilinmiyorsa hedef seçmek, önermek ve rota vermek yasaklandı.
- Kayıtlı hedefin (Kütüphane) varsayılmaması istendi.
- Sorulacak iki soru ve ardından gelecek nokta listesi belirlendi.
- Çıktı formatı "hedef belli" ve "hedef belli değil" diye ikiye ayrıldı.

### Prompt gönderildiğinde gelen ilk cevap (test isteğinden önce)
```
Rota: G (Giriş) → A (Asansör) → L (Laboratuvar) → K (Kütüphane)
Adım sayısı: 3
Uyarı/Not: D-K (Danışma – Kütüphane) bağlantısı kapalı olduğu için rota Asansör ve Laboratuvar üzerinden oluşturulmuştur. Başlangıç noktası belirtilmediği için Giriş (G) varsayılmıştır; farklı bir noktadaysanız belirtmeniz yeterlidir.
```

### Gerçek çıktı – Test 2
```
Ne işlem yapmak istiyorsunuz?
Şu an neredesiniz?
- G: Giriş
- D: Danışma
- A: Asansör
- K: Kütüphane
- L: Laboratuvar
- O: Öğrenci İşleri
```

### Önceki sonuçlarla karşılaştırma
| | Prompt 1 | Prompt 2 | Prompt 3 |
|---|---|---|---|
| Hedefi seçmeden soru sorma | Kısmen | Başarılı | Başarılı |
| İstenmeyen rota (Test 2 cevabında) | Var | Yok | Yok |
| Cevap biçimi | Uzun ve dağınık | Tek paragraf | İki kısa soru ve liste |

## Hangi prompt daha başarılı?
Test 2'de **Prompt 3**, Prompt 1'den açıkça daha başarılıdır: tahmin yürütmeden yalnızca eksik bilgiyi sordu. Prompt 2 de bu testi geçmişti; Prompt 3'ün ona göre farkı daha kısa ve belirli sorular sormasıdır.

Üç isteğin tamamıyla denenenler arasında en başarılısı **Prompt 2**'dir. Prompt 3 yalnızca Test 2 ile denendi. Ayrıca istek gelmeden Kütüphane rotası vermesi, promptta "kullanıcının mesajını bekle" kuralının eksik olduğunu gösteriyor. Her test bir kez yapıldığı için sonuçlar kesin genelleme sayılmaz.
