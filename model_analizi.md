# Görev 2 – Model Sonuçlarının Analizi

## 1. Doğru ve yanlış tahminler
| Örnek | Gerçek | Tahmin | Güven | Sonuç | İşlem (%80 eşiği) |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | Yanlış | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## 2. Accuracy (doğruluk)
Accuracy = Doğru tahmin sayısı / Toplam örnek = 3 / 6 = **%50**

## 3. Precision (hedef sınıf: K)
Precision = TP / (TP + FP)
- Modelin K dediği örnekler: 1, 2, 6
- TP (K dedi, gerçekten K): Örnek 1 → 1
- FP (K dedi, aslında K değil): Örnek 2 ve 6 → 2

Precision = 1 / (1 + 2) = 1/3 ≈ **%33,3**

Yani model "Kütüphane" dediğinde bu örneklerde üç seferden yalnızca birinde haklıdır.

## 4. İnsan kontrolüne gönderilecekler
**Örnek 4 (%55) ve Örnek 6 (%52).**

## 5. Yüksek güvenli yanlış tahmin
**Örnek 2:** Gerçek sınıf L, tahmin K, güven %84. Eşiğin üzerinde olduğu için otomatik kabul edilir ve kullanıcı Laboratuvar tabelası için Kütüphane bilgisi alır.

## 6. Yüksek güven neden doğruluk garantisi değildir?
Güven skoru, modelin kendi tahminine verdiği puandır; tahminin gerçekle karşılaştırılmış hali değildir. Model benzer görünen tabelaları karıştırabilir, az ya da tek tip veriyle eğitilmiş olabilir, kötü ışık, açı veya bulanıklık yüzünden yanılabilir. Bu durumlarda yanlış cevaba da yüksek puan verebilir.

Bu test setinde otomatik kabul edilen 4 tahminin 1'i yanlıştır. Eşik tek başına yeterli değildir; otomatik kabul edilenlerden de ara ara örnek kontrol edilmelidir. Ayrıca 6 örnek, modelin genel başarısı hakkında kesin yargı için çok azdır.
