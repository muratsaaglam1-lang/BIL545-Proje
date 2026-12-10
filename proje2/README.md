# BIL545 – Veri Madenciliğinde İleri Konular

**Üsküdar Üniversitesi – Bilgisayar Mühendisliği Yüksek Lisans Programı**  
**2026–2027 Güz Dönemi – Final Projesi**

Bu klasör, BIL545 Veri Madenciliğinde İleri Konular dersi kapsamında gerçekleştirilen **Proje 2 – COMPAS: Kümeleme, Aykırı Gözlem ve Algoritmik Adillik** çalışmasını içerir.

## 1. Öğrenci Bilgileri

| Bilgi | Açıklama |
|---|---|
| Öğrenci | Murat Sağlam |
| Öğrenci No | 264327008 |
| Çalışma biçimi | Tek kişilik bireysel proje |
| Ders | BIL545 – Veri Madenciliğinde İleri Konular |
| Üniversite | Üsküdar Üniversitesi |
| Proje konusu | 9.16 – Yeniden suç işleme risk skorları (COMPAS) |

## 2. Projenin Amacı ve Kapsamı

Proje 2, Proje 1'de hazırlanan COMPAS veri seti, temizleme süreci, değerlendirme hattı ve seçilen Gradient Boosting modelini devralarak vizeden sonra işlenen yöntemleri uygulamayı amaçlamaktadır.

Çalışma üç ana bölümden oluşmaktadır:

1. **Kümeleme:** Kümeleme eğiliminin Hopkins istatistiğiyle incelenmesi; dirsek yöntemi, bootstrap kararlılığı ve Silhouette ölçütleriyle küme sayısının değerlendirilmesi; K-Means, DBSCAN ve OPTICS sonuçlarının karşılaştırılması.
2. **Aykırı gözlem:** Isolation Forest ve Local Outlier Factor (LOF) yöntemleriyle aykırı gözlemlerin belirlenmesi; yöntemlerin sıralamalarının karşılaştırılması ve aykırı kayıtların model performansına etkisinin incelenmesi.
3. **Alt grup analizi ve algoritmik adillik:** Gradient Boosting modeli ile orijinal COMPAS skorunun ırk, cinsiyet ve yaş gruplarındaki seçim oranı, TPR, FPR ve FNR değerleri üzerinden değerlendirilmesi.

Ayrıca Proje 1'den devralınanların açıklanması, model kartı, tez/araştırma yönü, varsayım defteri, sonuçlar ve sınırlılıklar notebook içerisinde yer almaktadır.

## 3. Veri Kümesi, Kaynak ve Kullanım Koşulları

**Veri kaynağı:** [ProPublica – COMPAS Analysis GitHub Repository](https://github.com/propublica/compas-analysis)  
**Kaynak veri dosyası:** `compas-scores-two-years.csv`  
**Proje 1'den devralınan temiz veri:** 6.172 satır × 13 sütun  
**Hedef değişken:** `two_year_recid`

Veri, Broward County, Florida'da 2013–2014 dönemine ait tarihsel COMPAS kayıtlarını kapsamaktadır. `two_year_recid`, gerçek suç işleme olgusunu değil, iki yıl içinde yeniden tutuklanma kaydını temsil eden bir vekil değişkendir. Bu iki kavram birbirinin yerine kullanılmamıştır.

Kaynak ProPublica deposunda veri kümesi için ayrı ve açık bir lisans metni tespit edilmediğinden bu proje README'sinde veri için ayrıca bir açık kaynak lisansı ileri sürülmemektedir. Ham veya temiz veri dosyaları GitHub deposuna eklenmez; veri ProPublica kaynağından ve Proje 1 aktarım adımlarından temin edilir. Yeniden kullanım ve yeniden dağıtım koşulları için kaynağın güncel koşulları ayrıca kontrol edilmelidir.

## 4. Proje 1'den Proje 2'ye Aktarım

Notebook, Proje 1'de üretilen aşağıdaki üç dosyayı girdi olarak kullanır:

- `compas_project1_clean.csv` – temizlenmiş veri
- `compas_project1_best_model.joblib` – seçilen Gradient Boosting model hattı
- `compas_project1_metadata.json` – öğrenci, hedef, özellikler, korunan alanlar, model ve tohum bilgileri

Proje 1 aktarımında kullanılan model **Gradient Boosting** olup rastgelelik tohumu `264327008` olarak korunmuştur. Proje 2 notebook'u kaydedilmiş modelin uyumluluğu için `scikit-learn 1.9.1` sürümünü sabitler.

## 5. Projenin Çalıştırılması

1. Proje 1 notebook'unu Google Colab'da açın ve yönergelerine göre çalıştırın.
2. Proje 1 sonunda yukarıda listelenen üç aktarım dosyasını oluşturup bilgisayarınıza indirin. Bu dosyalar daha önce hazırlanmış aktarım paketinden de seçilebilir.
3. Proje 2 notebook'unu Google Colab'da açın.
4. İlk kurulum hücresini çalıştırın. Notebook gerekli kütüphaneleri kurar ve `scikit-learn` sürümünü `1.9.1` olarak sabitler.
5. Dosya yükleme hücresi açıldığında üç aktarım dosyasını birlikte seçin.
6. Veri ve metadata kontrol hücrelerinin çıktısında 6.172 × 13 veri boyutunu ve Gradient Boosting modelini doğrulayın.
7. Notebook hücrelerini **Çalışma Zamanı → Tümünü çalıştır** ile baştan sona çalıştırın.

**Not:** Aktarım CSV'si, `.joblib` model dosyası ve metadata JSON dosyası GitHub deposuna eklenmemelidir. Notebook ve bu README, gerekli girdilerin nasıl elde edileceğini açıklar.

## 6. Yöntemler ve Sonuç Özeti

### 6.1 Proje 1 modelinin bağımsız başlangıç değerlendirmesi

Gradient Boosting modeli Proje 2 içinde Proje 1'den devralınan Pipeline yapısı kullanılarak yeniden eğitilmiş ve stratified %80/%20 holdout bölmesiyle değerlendirilmiştir.

| Ölçüt | Sonuç |
|---|---:|
| Eğitim gözlemi | 4.937 |
| Bağımsız test gözlemi | 1.235 |
| Balanced Accuracy | 0.6753 |
| F1 Score | 0.6302 |
| ROC AUC | 0.7340 |

Bu değerler tek bir sabit holdout bölmesine aittir; Proje 1'deki tekrarlı çapraz doğrulama ortalamalarıyla aynı değerlendirme protokolünden gelmez.

### 6.2 Kümeleme

**Ölçekleme etkisi (aynı `k=3`, aynı kategorik kodlama ve aynı rastgelelik tohumu):**

| Kurulum | Silhouette | Küme büyüklükleri |
|---|---:|---|
| Sayısal özellikler standartlaştırıldı | 0.3174 | 1.885 / 3.942 / 345 |
| Sayısal özellikler ham ölçekte bırakıldı | 0.4548 | 1.942 / 1.196 / 3.034 |

İki bölümlemenin Adjusted Rand Index (ARI) uyumu **0.4021** bulunmuştur. Bu, ölçekleme tercihi değiştiğinde aynı kayıtların önemli ölçüde farklı kümelere atanabildiğini gösterir. İki Silhouette değeri farklı uzaklık uzaylarında hesaplandığından ham ölçekteki daha yüksek değer tek başına daha iyi kümelenme anlamına gelmez. Yaş ve `priors_count` gibi geniş aralıklı değişkenlerin ham ölçekte mesafeyi baskılamasını önlemek için nihai K-Means çözümünde standartlaştırılmış uzay kullanılmıştır.

- Hopkins istatistiği yalnızca sayısal alt uzayda **0.9967** olarak hesaplanmıştır. Ayrık sayım değişkenleri ve sürekli aralıktan üretilen referans noktaları sonucu etkileyebileceğinden bu değer tek başına doğal kümelerin kanıtı sayılmamıştır.
- Dirsek grafiği keskin ve tartışmasız bir küme sayısı göstermemiştir.
- Bootstrap küme kararlılığında en yüksek ARI ortalaması **k=3 için 0.9643 ± 0.0191** olarak elde edilmiştir. En yüksek Silhouette değeri ise **k=8 için 0.3783** olmuştur. Kararlılık ve ayrışma ölçütleri farklı adayları öne çıkardığı için başlangıç çözümü olarak k=3 seçilmiştir.
- K-Means üç kümede sırasıyla **1.885, 3.942 ve 345** gözlem oluşturmuştur. Küme 0'ın ortalama yaşı 49.23, Küme 1'in 28.13, Küme 2'nin 27.35'tir. Ortalama `priors_count` değerleri sırasıyla 4.60, 2.11 ve 8.83; `two_year_recid` ortalamaları ise 0.367, 0.471 ve 0.759'dur.
- DBSCAN'de `eps=2.0`, `min_samples=20` ayarında 6 küme, 262 gürültü gözlemi (%4.24) ve gürültüsüz gözlemler için 0.3614 Silhouette değeri elde edilmiştir.
- OPTICS mevcut parametrelerle 7 küme, 2.721 gürültü gözlemi (%44.09) ve -0.0350 Silhouette değeri üretmiştir.

### 6.3 Aykırı gözlem

- Isolation Forest ve LOF aykırılık puanı sıralamaları arasındaki Spearman korelasyonu **0.4269** (p ≈ **7.10 × 10⁻²⁷²**) olarak hesaplanmıştır. İki yöntem arasında pozitif fakat tam olmayan bir sıralama ilişkisi vardır.
- Tüm veri üzerindeki en yüksek Isolation Forest skoruna sahip 20 gözlemin hedef dağılımında `two_year_recid=1` oranı %95'tir. Bu kayıtların ortalama yaşı 29,8, ortalama `priors_count` değeri 18,9 ve en yüksek `priors_count` değeri 37'dir. Bu özellikler istatistiksel olarak uç bir profili gösterir; ancak özgün kayıt/provenans doğrulaması yapılmadığından kayıtların kesinlikle hatasız veya geçerli olduğu söylenemez.
- Model etkisi deneyi için aykırılık tespiti yalnızca eğitim bölümünde yapılmış; eğitimdeki en aykırı 20 kayıt çıkarıldıktan sonra model yeniden eğitilmiş ve aynı 1.235 gözlemli test kümesinde karşılaştırılmıştır.

| Modelleme koşulu | Balanced Accuracy | F1 | ROC AUC |
|---|---:|---:|---:|
| Tam eğitim verisi | 0.6753 | 0.6302 | 0.7340 |
| Eğitimden en aykırı 20 kayıt çıkarıldı | 0.6726 | 0.6263 | 0.7337 |

Bu deneyde aykırı 20 kaydı eğitimden çıkarmak performans artışı sağlamamıştır. Farklar küçüktür ve ayrıca istatistiksel anlamlılık testi yapılmadığından anlamlı bir performans kaybı olduğu ileri sürülmemiştir. Bu 20 kaydın kaynak sistemdeki doğruluğu veya veri giriş hatası olup olmadığı bağımsız olarak doğrulanmamıştır; aykırılık puanı hata etiketi değildir ve otomatik silme gerekçesi olarak kullanılmamalıdır.

### 6.4 Alt grup analizi ve adillik

Gradient Boosting modelinin bağımsız test kümesindeki bazı bulguları:

| Grup | n | Selection Rate | TPR | FPR | FNR |
|---|---:|---:|---:|---:|---:|
| African-American | 671 | 0.5231 | 0.6919 | 0.3456 | 0.3081 |
| Caucasian | 395 | 0.2835 | 0.4663 | 0.1552 | 0.5337 |
| Hispanic | 93 | 0.1398 | 0.1538 | 0.1343 | 0.8462 |
| Female | 226 | 0.3097 | 0.5581 | 0.1571 | 0.4419 |
| Male | 1.009 | 0.4242 | 0.6008 | 0.2664 | 0.3992 |

Orijinal COMPAS skoru da aynı test kümesinde, `decile_score >= 5` eşiğiyle ayrıca değerlendirilmiştir. Örneğin African-American grubunda FPR orijinal COMPAS için 0.4220, Gradient Boosting için 0.3456; Hispanic grubunda FNR ise sırasıyla 0.6538 ve 0.8462 olarak hesaplanmıştır. Orijinal COMPAS'ın `decile_score >= 5` eşiği ile Gradient Boosting'in 0.5 olasılık eşiği aynı karar kuralı değildir; karşılaştırma bu sınırlılık dikkate alınarak yorumlanmalıdır.

Adillik tabloları tek bir bağımsız test bölmesine dayalı betimsel sonuçlardır. Özellikle Asian grubunda yalnızca 7 test gözlemi bulunduğundan bu gruba ait oranlar genellenebilir kabul edilmemelidir. Farklar tek başına nedensellik veya ayrımcılık kanıtı olarak yorumlanmamıştır.

### 6.5 Tekrarlı çapraz doğrulama ve alt grup kararlılığı

Gradient Boosting Pipeline'ı **5 katlı × 3 tekrarlı RepeatedStratifiedKFold** ile yeniden değerlendirilmiştir. Her tekrar için 6.172 gözlemin tamamına out-of-fold tahmin üretilmiş; genel ölçütler üç tekrarın sonuçlarından ortalama ± standart sapma biçiminde hesaplanmıştır.

| Ölçüt | Ortalama ± standart sapma |
|---|---:|
| Balanced Accuracy | **0.6810 ± 0.0008** |
| F1 | **0.6368 ± 0.0013** |
| ROC AUC | **0.7413 ± 0.0007** |

Bu standart sapma üç tekrarın sonuçları arasındaki değişkenliği gösterir; güven aralığı değildir. 15 fold sonucu birbirinden bağımsız 15 deney gibi ele alınmamıştır.

Tekrarlı OOF tahminleri üzerinden grup bazlı seçim oranı, TPR, FPR, FNR ve PPV değerleri de ortalama ± standart sapma ile özetlenmiştir:

**Irk grupları**

| Grup | n | Selection rate | TPR | FPR | FNR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| African-American | 3.175 | 0.515 ± 0.002 | 0.693 ± 0.002 | 0.321 ± 0.005 | 0.307 ± 0.002 | 0.703 ± 0.004 |
| Asian | 31 | 0.204 ± 0.019 | 0.417 ± 0.072 | 0.130 ± 0.000 | 0.583 ± 0.072 | 0.524 ± 0.041 |
| Caucasian | 2.103 | 0.292 ± 0.002 | 0.467 ± 0.009 | 0.179 ± 0.002 | 0.533 ± 0.009 | 0.626 ± 0.007 |
| Hispanic | 509 | 0.272 ± 0.005 | 0.457 ± 0.008 | 0.163 ± 0.008 | 0.543 ± 0.008 | 0.624 ± 0.014 |
| Native American | 11 | 0.606 ± 0.052 | 0.933 ± 0.115 | 0.333 ± 0.000 | 0.067 ± 0.115 | 0.698 ± 0.027 |
| Other | 343 | 0.259 ± 0.011 | 0.470 ± 0.012 | 0.139 ± 0.011 | 0.530 ± 0.012 | 0.658 ± 0.011 |

**Cinsiyet grupları**

| Grup | n | Selection rate | TPR | FPR | FNR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| Female | 1.175 | 0.282 ± 0.006 | 0.489 ± 0.002 | 0.169 ± 0.010 | 0.511 ± 0.002 | 0.610 ± 0.015 |
| Male | 4.997 | 0.432 ± 0.002 | 0.620 ± 0.003 | 0.259 ± 0.003 | 0.380 ± 0.003 | 0.688 ± 0.003 |

**Yaş grupları**

| Grup | n | Selection rate | TPR | FPR | FNR | PPV |
|---|---:|---:|---:|---:|---:|---:|
| 25–45 | 3.532 | 0.411 ± 0.003 | 0.602 ± 0.004 | 0.244 ± 0.003 | 0.398 ± 0.004 | 0.681 ± 0.002 |
| Greater than 45 | 1.293 | 0.202 ± 0.005 | 0.394 ± 0.016 | 0.111 ± 0.002 | 0.606 ± 0.016 | 0.625 ± 0.012 |
| Less than 25 | 1.347 | 0.577 ± 0.006 | 0.710 ± 0.005 | 0.408 ± 0.007 | 0.290 ± 0.005 | 0.689 ± 0.003 |

Küçük örneklemli gruplar için (özellikle Native American `n=11` ve Asian `n=31`) ortalama ± standart sapma verilmiş olsa da oranlar yüksek belirsizlik taşır. Bu OOF tabloları model ve alt grup ölçütlerinin bölme tekrarları arasındaki değişkenliğini destekler; orijinal COMPAS karşılaştırması ve aykırı gözlem etkisi ise aynı kayıtları korumak için sabit holdout üzerinde ayrı tutulmuştur.

## 7. Sınırlılıklar ve Etik Kullanım

- Veri, Broward County, Florida'daki tarihsel 2013–2014 kayıtlarıyla sınırlıdır; günümüz veya başka bölgeler için doğrudan genellenemez.
- `two_year_recid` gerçek suç işleme değil, yeniden tutuklanma kaydının vekilidir.
- Kümeleme sonuçları seçilen özelliklere, ölçekleme ve algoritma parametrelerine duyarlıdır. Hopkins değeri yalnızca sayısal alt uzay için raporlanmıştır.
- OPTICS hesaplamasında sıfıra bölme uyarısı, LOF hesaplamasında ise tekrarlanan uzaklık değerleri uyarısı alınmıştır; bu sonuçlar mevcut parametreler altında dikkatli yorumlanmalıdır.
- Aykırı gözlem etkisi tek bir sabit test bölmesi üzerinde incelenmiştir.
- Orijinal COMPAS ile aynı-kayıt karşılaştırması tek bir holdout bölmesine dayanır; Gradient Boosting performansı ve alt grup ölçütleri ayrıca 5 katlı × 3 tekrarlı OOF değerlendirmesiyle ortalama ± standart sapma olarak raporlanmıştır. Bu tekrarlar dış doğrulamanın veya güven aralıklarının yerini tutmaz.

**Etik sınır:** Bu çalışma yalnızca ders kapsamında tarihsel veri üzerinde yöntemsel ve akademik inceleme amacı taşır. Gerçek kişiler hakkında risk puanı üretmek, tutuklama, tahliye, ceza veya gözetim kararı vermek için kullanılmamalıdır.

## 8. Katkı Beyanı

**Murat Sağlam (264327008):** Proje 1 çıktılarının devralınması ve kontrolü; kümeleme değişkenlerinin hazırlanması; Hopkins istatistiği, dirsek ve küme kararlılığı analizleri; DBSCAN ve OPTICS karşılaştırmaları; Isolation Forest ve LOF ile aykırı gözlem analizi; model etkisi deneyi; alt grup/adillik değerlendirmesi; 5 katlı × 3 tekrarlı OOF doğrulaması; model kartı, tez araştırma yönü ve proje dokümantasyonu.

**Çalışma biçimi:** Tek kişilik bireysel proje; analiz, kodlama, sonuçların yorumlanması ve dokümantasyon Murat Sağlam tarafından yürütülmüştür.

### Sunum beyanı

Proje sunumunu bireysel olarak Murat Sağlam gerçekleştirecektir. Sunumda problem tanımı ve `two_year_recid` hedefinin vekil niteliği; Proje 1'den devralınan veri/model hattı; kümeleme ve ölçekleme kararları; DBSCAN/OPTICS karşılaştırması; Isolation Forest–LOF bulguları ve aykırı kayıtların model etkisi; Gradient Boosting ile orijinal COMPAS'ın alt grup ölçütleri üzerinden karşılaştırılması; yöntemsel sınırlılıklar ve etik kullanım sınırları ele alınacaktır.

## 9. Yapay Zekâ Kullanım Beyanı

Bu çalışma hazırlanırken ChatGPT proje yönergesinin çözümlenmesi, analiz akışının planlanması, kod iskeletlerinin hazırlanması ve hata ayıklama desteği amacıyla; Gemini ise teslim öncesi kod–çıktı tutarlılığının denetlenmesi, şablon kalıntılarının temizlenmesi ve yorum metinlerinin gözden geçirilmesi amacıyla kullanılmıştır. Notebook hücreleri Google Colab ortamında scikit-learn 1.9.1 ile çalıştırılmış, sayısal çıktılar ve grafikler kontrol edilmiş; nihai akademik sorumluluk öğrenci tarafından üstlenilmiştir.

## 10. Kaynaklar

1. Larson, J., Mattu, S., Kirchner, L., & Angwin, J. (2016). [*How We Analyzed the COMPAS Recidivism Algorithm*](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm). ProPublica.
2. ProPublica. [*compas-analysis: Data and analysis for “Machine Bias”*](https://github.com/propublica/compas-analysis).
3. Ben-Hur, A., Elisseeff, A., & Guyon, I. (2002). A stability based method for discovering structure in clustered data. *Pacific Symposium on Biocomputing*, 7, 6–17. [Bağlantı](https://psb.stanford.edu/psb-online/proceedings/psb02/abstracts/p6.html).
4. Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *2008 Eighth IEEE International Conference on Data Mining*, 413–422. [DOI](https://doi.org/10.1109/ICDM.2008.17).
5. Mehrabi, N., Morstatter, F., Saxena, N., Lerman, K., & Galstyan, A. (2021). A survey on bias and fairness in machine learning. *ACM Computing Surveys, 54*(6), Article 115. [DOI](https://doi.org/10.1145/3457607).
6. Bao, M. et al. (2021). It's COMPASlicated: The Messy Relationship between RAI Datasets and Algorithmic Fairness Benchmarks. *NeurIPS Datasets and Benchmarks*.

---

**Teslim notu:** Ders yönergesine göre proje tek bir Colab notebook'u olarak teslim edilir; kod, çıktılar ve yazılı açıklamalar notebook içinde bulunur. Aynı nihai notebook GitHub deposundaki `proje2/` klasörüne ve STIX ödev alanına yüklenmelidir. Veri ve aktarım dosyaları GitHub deposuna eklenmemelidir.
