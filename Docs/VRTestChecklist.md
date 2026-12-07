# VR Test Kontrol Listesi

Tuş adları Quest (Oculus Touch) içindir; Index/PICO karşılıkları parantezde. Her maddeyi **sağ ve sol el** için ayrı dene. Bir madde başarısızsa yanına ne olduğunu yaz (ne bastın, ne bekledin, ne oldu).

## 0. Hazırlık
- [ ] Editörü yeniden başlat (ini değişikliği kalıcı olsun).
- [ ] `L_Warehouse`'u aç (varsayılan harita hâlâ `L_XRTemplate`).
- [ ] Play → **VR Preview** ile başlat.
- [ ] Output Log'u açık tut; kırmızı satır ya da "Accessed None" görürsen not al.

## 1. Başlangıç ve kafa takibi
- [ ] Oyun VR modunda açılıyor: nişangâh yok, eller kameraya yapışık değil, kontrolcülerle hareket ediyor.
- [ ] Kafayı sağa/sola/yukarı çevirince görüntü takılmadan, sarsılmadan dönüyor.
- [ ] Masadaki mouse'u oynatınca görüş **dönmüyor**.
- [ ] Göz yüksekliği gerçek boyuna yakın (yerin içinde/havada değilsin).
- [ ] Fiziksel olarak yürüyünce hareket ediyorsun; kafayı duvara sokunca ekran kararıyor, çekince açılıyor.

## 2. El animasyonu
- [ ] Grip'i sıkınca el yumruk oluyor, bırakınca açılıyor.
- [ ] Tetiğe parmağı koyunca/sıkınca işaret parmağı kıvrılıyor.
- [ ] Başparmağı A/B'den kaldırınca "başparmak yukarı" pozu oluşuyor.

## 3. Tutma ve fırlatma (Grip)
- [ ] Yakındaki kasaya elini sokup Grip → kasa elde.
- [ ] Kolu sallayıp Grip bırak → kasa el yönü ve hızıyla gidiyor (kamera yönüne değil).
- [ ] Hafif sallama = kısa atış, sert sallama = uzun atış.
- [ ] Kasa havadayken zaman yavaşlıyor; yere oturunca normale dönüyor.
- [ ] İki elle aynı anda iki ayrı kasa tutulabiliyor.
- [ ] Bıçak eldeyken o elle Grip → bıçak bele gidiyor; kasayı atınca bıçak geri geliyor.

## 4. Lazer (Tetik)
- [ ] Tetik basılıyken lazer görünüyor, bırakınca kayboluyor.
- [ ] **Tetik basınca menü/widget açılmıyor**, başka bir şey olmuyor.
- [ ] Lazer yerdeki kasaya yapışıyor (küre kasanın yüzeyinde).
- [ ] Lazer kasadayken Grip → kasa ele uçuyor.
- [ ] Lazer düşmandayken tetiği bırak → düşmanla yer değiştiriyorsun (kısa kararma).
- [ ] Lazer havadaki kasaya **kilitlenmiyor** (beklenen: `LaserTeleportToWood` kapalı).

## 5. Işınlanma (Thumbstick'e bas)
- [ ] Kasa fırlat, havadayken thumbstick'e bas → kasanın altındaki zemine ışınlanıyorsun.
- [ ] Sağ ve sol thumbstick ikisi de çalışıyor.
- [ ] **Thumbstick'e basınca menü açılmıyor** (özellikle Index).
- [ ] Raf/konteyner üstündeki kasaya ışınlanınca üstüne çıkıyorsun, düşmüyorsun.
- [ ] Varış noktasındaki düşman ölüyor.
- [ ] Kasa yere oturduktan sonra basınca hiçbir şey olmuyor.

## 6. Bıçak (B sağ / Y sol — Index: B)
- [ ] ~0.15 sn basılı tutunca bıçak o ele geliyor.
- [ ] Kısa dokunuşta bir şey olmuyor.
- [ ] Tekrar basılı tutunca bıçak bele dönüyor.
- [ ] **B/Y basınca menü açılmıyor.**
- [ ] Bıçağı düşmana değdirince düşman ölüyor.

## 7. Shuriken (A sağ / X sol — Index: A)
- [ ] Basınca shuriken ele geliyor; sayaç 2 → 1.
- [ ] Basılı tutup savurup bırakınca hızlıca fırlıyor.
- [ ] Yavaş bırakınca cebe geri dönüyor (sayaç düşmüyor).
- [ ] Duvara saplanan shuriken'e Grip ile dokununca geri geliyor.
- [ ] Düşmana isabet edince düşman ölüyor.

## 8. Dönüş (Sol thumbstick sağ/sol)
- [ ] Snap turn çalışıyor, her itişte bir kez dönüyor.
- [ ] Sağ thumbstick ileri/geri hiçbir şey yapmıyor (bilerek).

## 9. Zaman ve düşmanlar
- [ ] Hiç kıpırdamayınca dünya yavaşlıyor, hareket edince hızlanıyor.
- [ ] Düşman mermileri yavaş zamanda yavaşlıyor ve kaçılabiliyor.
- [ ] Işınlanma/yer değiştirme sonrası düşmanlar kısa süre ateş etmiyor.
- [ ] Vurulunca ekran kırmızı kararıyor, kontrolcüler titriyor, bölüm yeniden başlıyor.

## 10. Konfor
- [ ] Işınlanma kararması kısa ve rahatsız etmiyor.
- [ ] Yavaşlama/hızlanma geçişleri mide bulandırmıyor.
- [ ] Kare hızı akıcı (takılma/titreme yok).

## Bilinen sınırlamalar (hata değil)
- Vive kontrolcüsünde bıçak/shuriken tuşu yok.
- Sol el lazeri yalnız VR'da var.
- Menü (`ToggleMenu`) hiçbir tuşa bağlı değil.
