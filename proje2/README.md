# BIL545 – Veri Madenciliğinde İleri Konular

**Üsküdar Üniversitesi – Bilgisayar Mühendisliği Yüksek Lisans Programı**  
**2026–2027 Güz Dönemi · Proje 2 Final Teslimi**

Bu klasör, **9.16 COMPAS – Yeniden tutuklanma risk skorları** konusu için hazırlanan bireysel Proje 2 çalışmasını içerir.

Sunum videosu (Google Drive): Proje 2 sunum kaydını izle — paylaşım erişimi “Bağlantıya sahip olan herkes görüntüleyebilir” olarak ayarlanmalıdır.

## 1. Öğrenci bilgileri

| Bilgi | Açıklama |
|---|---|
| Öğrenci | Murat Sağlam |
| Öğrenci numarası | 264327008 |
| Çalışma biçimi | Tek kişilik bireysel çalışma |
| Ders | BIL545 – Veri Madenciliğinde İleri Konular |
| Üniversite | Üsküdar Üniversitesi |
| Proje konusu | 9.16 – COMPAS |

## 2. Projenin amacı ve kapsamı

Proje 2, Proje 1'de hazırlanan temiz COMPAS verisini, veri künyesini, değerlendirme hattını ve Gradient Boosting modelini devralır. Üç ana bölümden oluşur:

1. **Kümeleme:** Hopkins istatistiği, düzgün-rastgele referans karşılaştırması, ölçekleme etkisi, dirsek ve bootstrap kararlılığı, K-Means, DBSCAN ve OPTICS.
2. **Aykırı gözlem:** Isolation Forest ve Local Outlier Factor (LOF), sıralama uyumu, ilk 20 kaydın ayrı ayrı incelenmesi ve aykırı kayıtların model performansına etkisi.
3. **Alt grup analizi ve algoritmik adillik:** Gradient Boosting ve orijinal COMPAS sonuçlarının ırk, cinsiyet ve yaş grupları üzerinden karşılaştırılması.

Ayrıca Proje 1 geri bildirimine göre kontrollü sızıntı deneyi, tez araştırma yönü, model kartı, varsayım defteri, sonuçlar ve etik sınırlılıklar notebook içinde yer alır.

## 3. Veri kümesi, kaynak ve kullanım koşulları

- **Kaynak:** [ProPublica – COMPAS Analysis](https://github.com/propublica/compas-analysis)
- **Kaynak dosya:** `compas-scores-two-years.csv`
- **Temiz veri:** 6.172 satır × 13 sütun
- **Hedef:** `two_year_recid`

Veri, Broward County, Florida'da 2013–2014 dönemindeki tarihsel COMPAS kayıtlarını kapsar. `two_year_recid`, gerçek suç işleme değil, iki yıl içinde yeniden tutuklanma kaydının vekilidir.

ProPublica deposunda veri dosyası için ayrı ve açık bir lisans metni bulunmadığından bu projede veri için ayrıca bir açık kaynak lisansı iddia edilmemektedir. Ham veya temiz veri dosyaları GitHub deposuna yüklenmemiştir; veri kaynağına atıf yapılmıştır. Yeniden kullanım ve yeniden dağıtım koşulları için kaynağın koşulları ayrıca kontrol edilmelidir.

## 4. Çalıştırma ve gerekli girdiler

Notebook, Proje 1 sonunda üretilen şu üç dosyayla çalışır:

- `compas_project1_clean.csv` – temizlenmiş veri
- `compas_project1_best_model.joblib` – Gradient Boosting Pipeline
- `compas_project1_metadata.json` – öğrenci, hedef, özellik, korunan alan, model ve tohum bilgileri

Bu aktarım dosyaları GitHub deposuna eklenmez. Proje 1 notebook'u Colab'da çalıştırılarak oluşturulup indirilir; ardından Proje 2 notebook'unun dosya yükleme hücresinde üçü birlikte seçilir.

Notebook:
1. `scikit-learn==1.9.1` sürümünü kurar. Kaydedilmiş model bu sürümle uyumludur.
2. Tohum olarak `264327008` kullanır.
3. Veri boyutunu (`6.172 × 13`), hedefi ve Gradient Boosting modelini kontrol eder.
4. **Çalışma Zamanı → Tümünü çalıştır** ile baştan sona yürütülür.

## 5. Yöntemler ve sonuç özeti

### 5.1 Proje 1'den devralınanlar ve kontrollü sızıntı düzeltmesi

Gradient Boosting modeli, Proje 2'de bağımsız bir stratified %80/%20 holdout bölmesinde yeniden eğitilmiştir.

| Ölçüt | Holdout sonucu |
|---|---:|
| Eğitim gözlemi | 4.937 |
| Test gözlemi | 1.235 |
| Balanced Accuracy | 0.6753 |
| F1 | 0.6302 |
| ROC AUC | 0.7340 |

Proje 1 geri bildirimindeki hedef kodlama sızıntısı karşılaştırması aynı dış katlar, aynı sayısal ve `c_charge_degree` ön işlemesi ve aynı lojistik regresyon korunarak yeniden kurulmuştur. Yalnızca hedef kodlayıcının öğrenme zamanı değiştirilmiştir.

| Kurulum | Balanced Accuracy | F1 | ROC AUC |
|---|---:|---:|---:|
| Sızıntılı: hedef kodlama CV öncesinde | 0.6955 ± 0.0124 | 0.6714 ± 0.0126 | 0.7680 ± 0.0142 |
| Düzeltilmiş: hedef kodlama eğitim katında | 0.6739 ± 0.0148 | 0.6460 ± 0.0155 | 0.7298 ± 0.0165 |
| Sızıntılı eksi düzeltilmiş fark | +0.0217 | +0.0255 | +0.0382 |

Sızıntılı kurulumdaki yüksek skorlar gerçek genelleme başarısı olarak yorumlanmaz; doğrulama katlarının hedef bilgisinin özellik üretimine taşınmasının iyimser etkisini gösterir.

### 5.2 Kümeleme

**Hopkins karşılaştırması:** Kullanılan tanım `H = U / (U + W)` şeklindedir. Gerçek verinin Hopkins değeri **0.9967**, aynı min–max aralığında üretilen 30 düzgün-rastgele veri setinin ortalaması **0.4984 ± 0.0035** bulunmuştur. Sayım değişkenlerinin kesikli ve sıfır ağırlıklı yapısı nedeniyle yüksek Hopkins değeri tek başına doğal kümelerin kanıtı sayılmamıştır.

**Ölçekleme etkisi (aynı `k=3`, aynı kategorik kodlama ve tohum):**

| Kurulum | Silhouette | Küme büyüklükleri |
|---|---:|---|
| Sayısal özellikler standartlaştırıldı | 0.3174 | 1.885 / 3.942 / 345 |
| Sayısal özellikler ham ölçekte bırakıldı | 0.4548 | 1.942 / 1.196 / 3.034 |

İki bölümlemenin ARI uyumu **0.4021**'dir. Silhouette değerleri farklı uzaklık uzaylarında hesaplandığından doğrudan üstünlük karşılaştırması olarak kullanılmamıştır.

- Bootstrap kararlılığında en yüksek ARI ortalaması `k=3` için **0.9643 ± 0.0191** olmuştur.
- En yüksek Silhouette `k=2` için **0.5489** olsa da bu çözümün kararlılık sapması yüksektir (**0.7570 ± 0.1972**).
- Dirsek grafiğinde keskin bir kırılma görülmemiştir.
- DBSCAN `min_samples=20` için 20. komşu uzaklığı grafiği incelenmiştir. 95. yüzdelik uzaklık **1.721**, 97. yüzdelik **2.205** olduğundan `eps=2.0` bu yükseliş bölgesine yakın bir aday olarak değerlendirilmiştir.
- DBSCAN `eps=2.0` ile 6 küme, 262 gürültü gözlemi (**%4.24**) ve gürültüsüz Silhouette **0.3614** üretmiştir.
- OPTICS 7 küme, 2.721 gürültü gözlemi (**%44.09**) ve gürültüsüz Silhouette **-0.0350** üretmiş; sıfıra bölme uyarısı vermiştir.

Kümeler doğal insan tipleri olarak değil, seçilen değişken ve uzaklık tanımının ürettiği istatistiksel bölümler olarak yorumlanmıştır.

### 5.3 Aykırı gözlem ve model etkisi

Isolation Forest ve LOF sıralamaları arasındaki Spearman korelasyonu **0.4269** (`p ≈ 7.10 × 10⁻²⁷²`) bulunmuştur. İki yöntemin ilk 20 listesindeki ortak kayıt sayısı **0/20**'dir. LOF, tekrarlanan uzaklık değerleri nedeniyle teknik uyarı üretmiştir.

Isolation Forest ilk 20 kaydın her biri notebook içinde ayrı bir satırla incelenmiştir. Mevcut sayısal alanlarda negatif/tamsayı dışı sayım veya 18 yaş altı gözlem görülmediğinden kayıtlar **“gerçek ama olağandışı – geçici değerlendirme”** olarak işaretlenmiştir. Bu sınıflandırma yalnızca tablodaki alanların iç tutarlılığına dayanır; özgün kaynak belgeler bağımsız olarak doğrulanmamıştır. Bu nedenle kayıtların kesin olarak hatasız olduğu iddia edilmemiştir.

Tek holdout deneyinde eğitim katındaki en aykırı 20 kayıt çıkarıldığında:

| Koşul | Balanced Accuracy | F1 | ROC AUC |
|---|---:|---:|---:|
| Tam eğitim verisi | 0.6753 | 0.6302 | 0.7340 |
| Eğitimden en aykırı 20 çıkarıldı | 0.6726 | 0.6263 | 0.7337 |

Ayrıca etki deneyi 5 kat × 3 tekrarlı dış CV içinde tekrarlanmış; Isolation Forest her dış eğitim katında yeniden fit edilmiş ve doğrulama katı değiştirilmemiştir.

| Koşul | Balanced Accuracy | F1 | ROC AUC |
|---|---:|---:|---:|
| Tam eğitim katı | 0.6810 ± 0.0120 | 0.6367 ± 0.0157 | 0.7420 ± 0.0094 |
| Eğitim katından en aykırı 20 çıkarıldı | 0.6805 ± 0.0111 | 0.6359 ± 0.0146 | 0.7419 ± 0.0095 |
| Eşleştirilmiş fark (çıkarılmış − tam) | -0.0005 ± 0.0030 | -0.0008 ± 0.0039 | -0.0001 ± 0.0012 |

Aykırı kayıtları çıkarmak bu deneylerde anlamlı bir performans artışı sağlamamıştır. Farkların standart sapmaları katlar arası değişkenliği gösterir; güven aralığı değildir.

### 5.4 Alt grup analizi ve algoritmik adillik

Gradient Boosting'in bağımsız test kümesindeki grup tablolarında her grup için `n`, taban oranı, TN/FP/FN/TP, seçim oranı, TPR, FPR, FNR ve PPV raporlanmıştır. Örnek olarak:

| Grup | n | Taban oranı | TN | FP | FN | TP | Selection rate | TPR | FPR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| African-American | 671 | 0.513 | 214 | 113 | 106 | 238 | 0.523 | 0.692 | 0.346 |
| Caucasian | 395 | 0.413 | 196 | 36 | 87 | 76 | 0.284 | 0.466 | 0.155 |
| Hispanic | 93 | 0.280 | 58 | 9 | 22 | 4 | 0.140 | 0.154 | 0.134 |
| Female | 226 | 0.381 | 118 | 22 | 38 | 48 | 0.310 | 0.558 | 0.157 |
| Male | 1.009 | 0.472 | 391 | 142 | 190 | 286 | 0.424 | 0.601 | 0.266 |

Modelin tekrarlı OOF grup ölçütleri de ortalama ± standart sapma olarak raporlanmıştır. Öne çıkan örnekler:

| Grup | n | Taban oranı | Selection rate | TPR | FPR | FNR | PPV |
|---|---:|---:|---:|---:|---:|---:|---:|
| African-American | 3.175 | 0.523 | 0.515 ± 0.002 | 0.693 ± 0.002 | 0.321 ± 0.005 | 0.307 ± 0.002 | 0.703 ± 0.004 |
| Caucasian | 2.103 | 0.391 | 0.292 ± 0.002 | 0.467 ± 0.009 | 0.179 ± 0.002 | 0.533 ± 0.009 | 0.626 ± 0.007 |
| Female | 1.175 | 0.351 | 0.282 ± 0.006 | 0.489 ± 0.002 | 0.169 ± 0.010 | 0.511 ± 0.002 | 0.610 ± 0.015 |
| Male | 4.997 | 0.479 | 0.432 ± 0.002 | 0.620 ± 0.003 | 0.259 ± 0.003 | 0.380 ± 0.003 | 0.688 ± 0.003 |

Orijinal COMPAS aynı holdout test kayıtlarında `decile_score >= 5` eşiğiyle ayrıca karşılaştırılmıştır. Bu eşik, Gradient Boosting'in 0.5 olasılık eşiğiyle aynı karar kuralı değildir; sonuçlar doğrudan “hangisi daha iyi” kıyası olarak yorumlanmamıştır.

Küçük gruplar (`Asian` ve `Native American`) için örneklem belirsizliği yüksektir. `two_year_recid` gerçek suç işleme değil, yeniden tutuklanma kaydının vekilidir.

### 5.5 Genel performans ve model kartı

Gradient Boosting'in 5 kat × 3 tekrarlı OOF performansı:

| Ölçüt | Ortalama ± standart sapma |
|---|---:|
| Balanced Accuracy | **0.6810 ± 0.0008** |
| F1 | **0.6368 ± 0.0013** |
| ROC AUC | **0.7413 ± 0.0007** |

Model kartı; veri kapsamını, hedef değişkenin vekil niteliğini, alt grup sonuçlarını, modelin amaçlanan ve uygun olmayan kullanım alanlarını notebook içinde belirtir.

## 6. Sınırlılıklar ve etik kullanım

- Veri, Broward County, Florida'nın tarihsel 2013–2014 kayıtlarıyla sınırlıdır; başka bölgelere veya günümüze doğrudan genellenemez.
- `two_year_recid` yeniden tutuklanma kaydını temsil eder; gerçek suç işleme ile eşit değildir.
- Kümeleme sonuçları değişken seçimi, ölçekleme ve algoritma parametrelerine duyarlıdır.
- LOF ve OPTICS teknik uyarıları mevcut veri yapısı ve parametreler altında değerlendirilmiştir.
- Aykırı kayıtların kaynak sistemdeki doğruluğu bağımsız olarak teyit edilmemiştir.
- Tekrarlı CV'deki standart sapmalar bölme değişkenliğini özetler; güven aralığı veya dış doğrulama değildir.
- Küçük demografik gruplardaki metrikler yüksek belirsizlik taşır.

**Etik sınır:** Bu çalışma yalnızca tarihsel veri üzerinde akademik yöntem incelemesi içindir. Gerçek kişiler hakkında risk puanlama, tutuklama, tahliye, ceza veya gözetim kararı vermek için kullanılmamalıdır.

## 7. Katkı ve sunum beyanı

**Murat Sağlam (264327008):** Tek kişilik bireysel çalışma kapsamında ortak bölüm **4.1** (Proje 1'den devralınanlar, geri bildirim düzeltmeleri, tez araştırma yönü ve model kartı), **4.2 Kümeleme**, **4.3 Aykırı gözlem** ve **4.4 Alt grup analizi ve adillik** alt başlıklarının tamamından sorumludur. Veri hazırlığı, kodlama, deneylerin yürütülmesi, sonuçların yorumlanması ve dokümantasyon bu çalışma kapsamında yürütülmüştür.

**Sunum beyanı:** Murat Sağlam sunum videosunda 4.1, 4.2, 4.3 ve 4.4 bölümlerini kendisi anlatacaktır. İlgili notebook kodu, tablo ve grafikler anlatım sırasında ekranda gösterilecektir.

**Sunum videosu (Google Drive):** [Proje 2 sunum kaydını izle](https://drive.google.com/file/d/1imC4iG7xxSSQYUTO_Sd4U4RhjGcDhcjy/view) — paylaşım erişimi “Bağlantıya sahip olan herkes görüntüleyebilir” olarak ayarlanmalıdır.

## 8. Yapay zekâ kullanım beyanı

Bu çalışma hazırlanırken ChatGPT; proje yönergesinin çözümlenmesi, analiz akışının planlanması, kod taslaklarının hazırlanması, hata ayıklama ve sonuçların yazılı yorumlarının gözden geçirilmesi aşamalarında yardımcı araç olarak kullanılmıştır. Kod hücreleri Google Colab ortamında `scikit-learn 1.9.1` ile çalıştırılmıştır. Nihai yöntem seçimleri, sonuçların değerlendirilmesi ve çalışmanın akademik sorumluluğu öğrenciye aittir.

## 9. Kaynaklar

1. Larson, J., Mattu, S., Kirchner, L., & Angwin, J. (2016). [*How We Analyzed the COMPAS Recidivism Algorithm*](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm). ProPublica.
2. ProPublica. [*compas-analysis: Data and analysis for “Machine Bias”*](https://github.com/propublica/compas-analysis).
3. Ben-Hur, A., Elisseeff, A., & Guyon, I. (2002). A stability based method for discovering structure in clustered data. *Pacific Symposium on Biocomputing*, 7, 6–17. [Bağlantı](https://psb.stanford.edu/psb-online/proceedings/psb02/abstracts/p6.html).
4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *2008 Eighth IEEE International Conference on Data Mining*, 413–422. [DOI](https://doi.org/10.1109/ICDM.2008.17).
5. Mehrabi, N., Morstatter, F., Saxena, N., Lerman, K., & Galstyan, A. (2021). A survey on bias and fairness in machine learning. *ACM Computing Surveys, 54*(6), Article 115. [DOI](https://doi.org/10.1145/3457607).
6. Kaufman, S., Rosset, S., Perlich, C., & Stitelman, O. (2012). Leakage in Data Mining: Formulation, Detection, and Avoidance. *ACM Transactions on Knowledge Discovery from Data, 6*(4).
7. Bao, M. et al. (2021). It's COMPASlicated: The Messy Relationship between RAI Datasets and Algorithmic Fairness Benchmarks. *NeurIPS Datasets and Benchmarks*.

---

**Teslim kuralı:** Yeni yönergeye göre teslim, GitHub deposunun `main` dalındaki `proje2/` klasörüne yapılır; STIX'e ayrıca yükleme yapılmaz. Son teslim zamanı son GitHub commit zamanına göre belirlenir. Sunum videosu Google Drive bağlantısı ana depo README'sine de eklenecektir.
