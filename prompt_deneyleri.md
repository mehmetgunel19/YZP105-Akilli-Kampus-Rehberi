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
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

**Test 2:**
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

**Test 3:**
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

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
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

**Test 2:**
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

**Test 3:**
> [CEVABI OLDUĞU GİBİ YAPIŞTIR]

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
