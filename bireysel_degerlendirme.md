# Görev 4 – Bireysel Değerlendirme

**1. Tabela tanıma için hangi makine öğrenmesi türü kullanılabilir?**
Denetimli öğrenme ile görüntü sınıflandırma. Her tabela fotoğrafı doğru sınıfıyla (K, L, O gibi) etiketlenir ve model bu örneklerden öğrenir.

**2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?**
CNN, görüntüdeki kenar, şekil ve harf gibi özellikleri katman katman öğrenir. Aktarımlı öğrenmede ImageNet gibi büyük bir veriyle önceden eğitilmiş bir model (ör. MobileNet, ResNet) alınır, ilk katmanları dondurulur, son katmanı kampüs tabelalarının sınıflarına göre yeniden eğitilir. Böylece az sayıda fotoğrafla daha iyi sonuç alınabilir. Farklı ışık ve açılardan fotoğraflar eklemek de yardımcı olur.

**3. ELIZA (1966) ile büyük dil modelleri arasındaki temel fark nedir?**
ELIZA, elle yazılmış kalıp eşleştirme kurallarıyla cümleleri dönüştürüp cevap veriyordu; veriden öğrenmiyordu. Büyük dil modelleri çok büyük metin verisinden öğrenir, bağlama göre yeni cevap üretir. Buna rağmen yanlış bilgi de üretebilirler.

**4. Hangi durumlarda kural tabanlı sistem tercih edilebilir?**
Cevabın kesin ve tutarlı olması gereken durumlarda: kapalı bağlantı, engelli erişimi, acil çıkış, hedef belirtilmemesi. Kurallar açıklanabilir ve kolay denetlenir.

**5. Yanlış yönlendirme nasıl önlenebilir?**
Rota dil modeline bırakılmadan harita üzerinde BFS ile hesaplanmalı, kapanmalar güncel tutulmalı, haritada olmayan yerler için "bilgim yok" denmeli, eksik bilgide soru sorulmalı, düşük güvenli tanımalar insana gönderilmeli ve sistem düzenli test edilmelidir.

**6. Kişisel veriler nasıl korunmalı?**
Yalnızca gerekli veri toplanmalı; konum ve görüntüler mümkünse saklanmamalı; fotoğraflardaki yüzler bulanıklaştırılmalı; kullanıcı bilgilendirilip onayı alınmalı; veriler şifrelenmeli, erişim sınırlanmalı, süresi dolunca silinmeli ve KVKK'ya uyulmalıdır.

**7. Deneylerde karşılaşılan en önemli hata nedir?**
Prompt 1 ile yapılan Test 2'de Gemini, hedefimi bilmeden Danışma'yı seçip rota verdi ve Kütüphane'ye geçmiş olabileceğimi varsaydı. Gerçek bir kampüste bu, ziyaretçiyi yanlış yere yönlendirebilir. Prompt 2 ve 3'te "hedef belli değilse önce sor" kuralı eklenince bu davranış görülmedi.

**8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?**
Tabela tanıma güveni %80'in altındaysa, hiçbir açık rota yoksa, kapanma bilgisi çelişkiliyse, kullanıcı yanlış yönlendirildiğini bildirirse veya acil durum ve erişilebilirlik ihtiyacı varsa. Yüksek güvenli tahminler de (Örnek 2'deki gibi) yanlış olabileceği için ara ara denetlenmelidir.
