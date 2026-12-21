# Yapay Sinir Ağları: Çalışma Mantığı ve Model Mimarileri

Bu yazı konuya sıfırdan başlayanlar için hazırlandı. Önceden bir şey bilmen gerekmiyor.

## 1. Yapay sinir ağı nedir?

Yapay sinir ağı, örneklere bakarak öğrenen bir bilgisayar modelidir.

Normal bir programda kuralları insan yazar. Sinir ağında ise biz örnekleri veririz, kuralı ağ kendisi bulur. Mesela kediyi tanıması için "kulağı üçgense kedidir" gibi kurallar yazmayız. Ona üzerinde "kedi" yazan binlerce fotoğraf gösteririz.

Ağ, yapay nöron denen küçük parçalardan oluşur. Bu fikir beyinden alınmıştır. Ama yapay nöron gerçek bir beyin hücresi gibi çalışmaz, sadece küçük bir matematik işlemi yapar.

Fotoğraf tanıma, ses tanıma, çeviri ve yazı üretme gibi işlerde kullanılır. İki zor yanı vardır: çok veri ister ve neden o kararı verdiğini anlamak kolay değildir.

## 2. Yapay nöron nasıl çalışır?

Bir nöronda beş şey vardır:

- **Girdi:** Nörona giren sayılar. Ev fiyatı tahmin ediyorsak metrekare ve oda sayısı girdidir.
- **Ağırlık:** Her girdinin ne kadar önemli olduğunu söyleyen sayı.
- **Bias:** Toplama eklenen sabit bir sayı.
- **Aktivasyon fonksiyonu:** Toplamı çıktıya çeviren kural. ReLU adlı kural, negatif sayıları sıfır yapar.
- **Çıktı:** Nöronun verdiği sonuç.

![Yapay nöronun çalışma şeması](resimler/noron.png)

Küçük bir örnek yapalım. İki girdimiz olsun:

| | Girdi | Ağırlık | Çarpım |
|---|---|---|---|
| 1. girdi | 2 | 3 | 6 |
| 2. girdi | 1 | -1 | -1 |

1. Çarpımları topla: 6 - 1 = 5
2. Bias ekle, bias 1 olsun: 5 + 1 = 6
3. ReLU uygula: 6 negatif değil, aynen kalır.

Nöronun çıktısı 6 oldu. Bir nöronun yaptığı iş bu kadar.

## 3. Katmanlar

Nöronlar tek başına değil, katmanlar hâlinde çalışır:

- **Giriş katmanı** veriyi alır.
- **Gizli katmanlar** veriyi işler ve işe yarayan bilgileri bulur.
- **Çıkış katmanı** sonucu verir.

![İki gizli katmanlı bir ağ](resimler/katmanlar.png)

Yüz tanıyan bir ağ düşünelim. İlk katmanlar çizgileri ve kenarları bulabilir. Sonrakiler göz ve burun gibi parçaları, en sondakiler de yüzün tamamını yakalayabilir.

Birden fazla gizli katmanı olan ağlara genellikle derin ağ denir. "Derin öğrenme" adı da buradan gelir.

## 4. Ağ nasıl öğrenir?

Başta ağırlıklar rastgeledir, bu yüzden ağ kötü tahminler yapar. Sonra şu dört adımı defalarca tekrarlar:

1. **Tahmin et.** Veri girişten çıkışa gider ve bir tahmin çıkar. Buna ileri yayılım denir.
2. **Hatayı ölç.** Tahmin, doğru cevapla karşılaştırılır.
3. **Geri dön.** Hatada hangi ağırlığın ne kadar payı olduğu bulunur. Buna geri yayılım denir.
4. **Düzelt.** Ağırlıklar, hata azalacak şekilde biraz değiştirilir.

Basket atmaya benzer. Iskalarsın, açını biraz düzeltirsin, tekrar atarsın.

Bazen ağ örnekleri öğrenmek yerine ezberler. O zaman yeni örneklerde başarısız olur. Buna aşırı öğrenme denir. Bunu anlamak için ağı daha önce görmediği verilerle test ederiz.

## 5. MLP: en temel ağ

MLP, çok katmanlı algılayıcı demektir. Her nöron, sonraki katmandaki bütün nöronlara bağlıdır. Veri hep ileri gider, geri dönmez.

**Nerede iyi:** Excel tablosu gibi satır ve sütunlu verilerde. Ev fiyatı tahmini buna örnektir.

**Nerede zayıf:** Fotoğraflarda. Hangi pikselin hangisinin yanında olduğunu hesaba katmaz. Ayrıca çok fazla ağırlık gerekir. 200×200 renkli bir fotoğrafta tek bir nöron için bile 120.000 ağırlık lazımdır.

## 6. CNN: görüntüler için

CNN, evrişimli sinir ağı demektir. Fotoğrafın tamamına birden bakmaz, küçük bir pencereyi fotoğrafın üzerinde gezdirir. Bu pencereye filtre denir.

Her filtre bir şey arar. Biri dikey çizgileri, bir başkası renk geçişlerini bulabilir. Neyi arayacaklarını biz söylemeyiz, ağ bunu eğitim sırasında öğrenir.

![Basit bir CNN'in aşamaları](resimler/cnn.png)

**Nerede kullanılır:** Yüz tanıma, tıbbi görüntüler, sürücü destek sistemleri ve fabrikalarda hatalı ürün bulma.

## 7. RNN: sıralı veriler için

Bazı verilerde sıra önemlidir. "Köpek adamı ısırdı" ile "Adam köpeği ısırdı" aynı şey değildir.

RNN, tekrarlayan sinir ağı demektir. Veriyi sırayla, adım adım okur ve önceki adımları küçük bir bellekte tutar.

Sorunu şudur: metin uzadıkça baştaki bilgileri unutabilir. LSTM adlı RNN türü bu sorunu azaltmak için 1997'de önerildi. Neyi silip neyi saklayacağına kendisi karar verir.

**Nerede kullanılır:** Konuşma tanıma, el yazısı tanıma ve sıcaklık gibi zamanla değişen verilerde tahmin.

## 8. Transformer: sohbet robotlarının temeli

Transformer 2017'de çeviri yapmak için tanıtıldı. RNN gibi kelimeleri tek tek beklemez, eğitimde hepsine aynı anda bakabilir. Bu yüzden eğitimi daha hızlıdır.

En önemli parçası dikkat mekanizmasıdır. Bir kelimeyi işlerken diğer kelimelerden hangisinin önemli olduğunu hesaplar. "Kedi sütü içti çünkü acıkmıştı" cümlesinde "acıkmıştı" kelimesini "kedi" ile bağlayabilir.

![RNN ile Transformer'da bilginin akışı](resimler/rnn-transformer.png)

**Nerede kullanılır:** Sohbet robotları, çeviri ve konuşmayı yazıya çevirme. Görüntüler için de Vision Transformer adlı bir türü vardır.

## 9. Hepsini karşılaştıralım

| | MLP | CNN | RNN / LSTM | Transformer |
|---|---|---|---|---|
| Nasıl çalışır | Her nöron sonrakilere bağlı | Küçük filtreler gezdirir | Sırayla okur | Hepsine birden bakar |
| Hangi veri | Tablo | Görüntü | Metin, ses, zaman serisi | Metin, ses, görüntü |
| İyi yanı | Basit | Az ağırlıkla desen bulur | Sırayı dikkate alır | Uzak kelimeleri bağlar |
| Zayıf yanı | Sırayı ve komşuluğu bilmez | Uzak bölgeleri bağlamakta zorlanabilir | Yavaş, unutabilir | Çok veri ve güç ister |

## 10. Hangisini seçmeliyim?

| Yapmak istediğim | Başlangıç için |
|---|---|
| El yazısı rakam tanıma | CNN |
| Ev fiyatı tahmini | MLP |
| Konuşmayı yazıya çevirme | Transformer |
| Diller arası çeviri | Transformer |
| Sensör verisinden tahmin | LSTM |
| Fotoğrafta nesne bulma | CNN |
| Mikroçipte hata bulma | CNN |

Bunlar tek doğru cevap değil. En iyisi birkaç modeli aynı veride denemek ve işini gören en basit olanı seçmektir.

## Kaynakça

- https://www.deeplearningbook.org
- https://doi.org/10.1038/nature14539
- https://doi.org/10.1109/5.726791
- https://doi.org/10.1162/neco.1997.9.8.1735
- https://arxiv.org/abs/1706.03762
- https://arxiv.org/abs/2010.11929
- https://arxiv.org/abs/2212.04356
- https://d2l.ai
- https://doi.org/10.1038/323533a0
- https://doi.org/10.1109/TSM.2018.2795466
