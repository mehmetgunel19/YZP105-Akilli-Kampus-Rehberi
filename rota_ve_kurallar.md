# Görev 1 – Rota ve Karar Kuralları

Senaryo: Başlangıç G (Giriş), hedef K (Kütüphane), kapalı bağlantı D – K. Her bağlantı 1 adımdır ve çift yönlüdür.

| Nokta | Komşuları |
|---|---|
| G | D, A |
| D | G, K, O |
| A | G, L, O |
| K | D, L |
| L | A, K |
| O | D, A |

## 1. Tüm bağlantılar açıkken
**G → D → K = 2 adım**

## 2. D – K kapalıyken
**G → A → L → K = 3 adım**

Kapanma rotayı 1 adım uzatır.

## 3. BFS ve DFS karşılaştırması
**BFS (genişlik öncelikli)** noktaları başlangıca uzaklık sırasıyla, katman katman gezer. D – K kapalıyken:

| Katman (adım) | Yeni bulunan noktalar |
|---|---|
| 0 | G |
| 1 | D, A |
| 2 | O (D'den), L (A'dan) |
| 3 | K (L'den) |

**DFS (derinlik öncelikli)** bir yolu sonuna kadar izler, tıkanınca geri döner. Bulduğu rota komşuları hangi sırayla denediğine bağlıdır. D – K kapalıyken önce D denenirse:

**G → D → O → A → L → K = 5 adım**

Tüm bağlantılar açıkken önce A denenirse DFS, G → A → L → K (3 adım) rotasını bulur; oysa en kısası 2 adımdır.

**Sonuç:** Bu problem için BFS daha uygundur. Bütün bağlantıların maliyeti eşit (1 adım) olduğu için BFS hedefe ilk ulaştığında en kısa rotayı bulmuş olur. DFS en kısa rotayı garanti etmez.

## 4. IF–THEN karar kuralları
**Kural 1 – Kapalı bağlantı**

    EĞER rotada kullanılabilecek bir bağlantı kapalıysa
    O HALDE o bağlantıyı haritadan çıkar, BFS ile rotayı yeniden hesapla ve kullanıcıya kapanmayı bildir.
    Hiç rota kalmıyorsa kullanıcıyı görevliye yönlendir.

**Kural 2 – Hedef belirtilmemesi**

    EĞER kullanıcı hedefini belirtmemişse
    O HALDE rota üretme, "Nereye gitmek istiyorsunuz? (Danışma, Asansör, Kütüphane, Laboratuvar, Öğrenci İşleri)" diye sor.

## 5. Kuralların senaryomda çalışması
- **Kural 1:** Kullanıcı Girişten Kütüphaneye gitmek ister. D – K kapalı olduğu için sistem G → D → K rotasını önermez, G → A → L → K (3 adım) rotasını verir.
- **Kural 2:** Kullanıcı "Bir yere gitmem gerekiyor" derse sistem tahmin yürütmez, önce hedefi sorar. "Kütüphane" cevabı gelince Kural 1'i de uygulayarak rotayı verir.
