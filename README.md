# Banka Hesabı Açılışında Dolandırıcılık

BIL545 – Veri Madenciliğinde İleri Konular  
Üsküdar Üniversitesi · 2026–2027 Güz · Grup 09  
Konu: 9.15 – Banka hesabı açılışında dolandırıcılık  
Depo: https://github.com/edagv/Bil545_Proje1_Group09  

# Grup Bilgileri
| | Ad Soyad | Öğrenci no |
|---|---|---|
| Üye 1 | Eda Güvenç | 264327011 |
| Üye 2 | Yasin Öztürk | 264327004 |
| Üye 3 | İslam Işık | 264327001 |

**Grup adı:** Ödev
**GitHub deposu:** [GitHub Repo URL]  
**Seçilen konu:** 9.15 (Banka hesabı açılışında dolandırıcılık - Bank Account Fraud Dataset, NeurIPS 2022)  
**Grup tipi:** 1–3 kişi (Temel kapsam: Bölüm 1, Bölüm 2, Bölüm 3)  
**İletişim Sorumlusu:** Eda Güvenç -eda.guvenc@st.uskudar.edu.tr  
**Sunum ve Teslim:** Dersin proje yönergelerine göre iletilmiştir

## Araştırma sorusu
Bank Account Fraud (Base.csv) verisinde, başvuru anında bilinen özelliklerle
dolandırıcılık başvuruları dürüst bir değerlendirmeyle ayırt edilebilir mi?
Çalışma model başarımından çok değerlendirmenin doğruluğuna odaklanır:
sızıntısız Pipeline, tekrarlı katmanlı ve iç içe çapraz doğrulama, modeller
arası istatistiksel test ve hedefe yönelik birliktelik kuralları.
Sınıflar dengesiz olduğu için (≈%1,1) doğruluk yerine PR-AUC kullanılır.

## Veri kümesi ve lisansı
- Ad: Bank Account Fraud Dataset Suite (NeurIPS 2022), dosya: Base.csv
- Kaynak: Kaggle, sgpjesus/bank-account-fraud-dataset-neurips-2022
- Boyut: 1.000.000 satır, 32 sütun; hedef: fraud_bool
- Not: veri sentetik ama gerçek veriden türetilmiştir; hedef bir vekildir
  (bankanın yakaladığı dolandırıcılık).
- Lisans: CC BY-NC-SA 4.0
- Çalışma örneklemi: 50.000 satır, month ve fraud_bool'a göre tabakalı.

##  Veriyi indirme
Veri depoya konmuştur ancak defterdeki yükleme hücresi kagglehub ile indirir:
`kagglehub.dataset_download("sgpjesus/bank-account-fraud-dataset-neurips-2022")`. Alternatif: Base.csv Kaggle'dan indirilip
github reposu içerisine yüklenmiştir.

##  Defteri çalıştırma
1. `BIL545_Proje1_Group09.ipynb` dosyasını Colab'da açın.
2. Çalışma Zamanı → Tümünü çalıştır. Toplam süre: yaklaşık [...] dk.
3. Sürümler ilk hücrede yazdırılır; tohum SEED = 42.

## Proje 1 sonuçlarının özeti

### Sınıflandırma modelleri
Sonuçlar 5 katlı, [3] tekrarlı katmanlı çapraz doğrulamada ortalama ± standart
sapmadır. Sınıflar dengesiz olduğu için (dolandırıcılık ≈ %1,1) ana ölçüt
PR-AUC'dir; doğruluk kullanılmamıştır. Rastgele bir sınıflayıcının PR-AUC değeri
pozitif oranına (≈ 0,011) eşittir.

| Model | PR-AUC | ROC-AUC | Yakalama @%5 yanlış alarm |
|---|---|---|---|
| Baseline (DummyClassifier) | [...] | [...] | [...] |
| Karar ağacı | [...] | [...] | [...] |
| k-NN (k=50) | [...] | [...] | [...] |
| Rastgele orman | [...] | [...] | [...] |
| Gradyan artırma (HistGB) | [...] | [...] | [...] |

Lojistik regresyon (1.6, 5×5 ÇD): PR-AUC 0,128 ± 0,023, ROC-AUC 0,874 ± 0,014;
baseline PR-AUC 0,011.

Nihai tercih: [model]. [En iyi iki model arasındaki farkın nasıl yorumlandığı.]
İstatistiksel test ([McNemar / 5×2cv t-testi]): p = [...]. [Fark anlamlı çıkmadıysa:
"Bu fark istatistiksel olarak kanıtlanmış bir üstünlük değildir."]

Zamansal doğrulama (2.1b, geçmişle eğit, sonraki ayı tahmin et): [...].
Optimist yanlılık (2.3): GridSearchCV.best_score_ = [...]; iç içe ÇD
[...] ± [...]; iyimserlik (iç − dış) = [...] ± [...].

Kaydedilen [dosya adı], 2.5'te [tanımı] Pipeline'dır; [2.3'ün sonucu mudur,
değil midir].

### Veri sızıntısının etkisi
Ön işlemenin (imputer, ölçekleyici, OHE) tüm veride yapıldığı yanlış kurulumla
Pipeline içindeki doğru kurulum karşılaştırıldı (5×5 ÇD, PR-AUC):
- Yanlış kurulum: 0,1189 ± 0,0224
- Doğru kurulum: 0,1189 ± 0,0223

Yorum: Bu kurulumda fark görülmedi. Medyan, ölçek ve OHE kategorileri gibi
etiket kullanmayan ön işleme adımlarının sızdırdığı bilgi çok azdır; sızıntı asıl
olarak hedefi kullanan adımlarda (hedef kodlama, öznitelik seçimi) beklenir.
[1.4'teki hedef kodlama karşılaştırmasının sonucu: yanlış [...] vs doğru [...]
ve bunun yorumu.] Ana analizlerde bütün ön işleme Pipeline içinde yapılır.

### Eksiklik, veri küpü ve birliktelik kuralları
- Eksiklik: en çok eksiği olan sütunlar intended_balcon_amount (%74,1),
  prev_address_months_count (%71,6) ve bank_months_count (%25,0). add_indicator
  etkisi (5×2 ÇD, PR-AUC): göstergesiz 0,117 ± 0,024, göstergeli 0,126 ± 0,021.
  [Eksiklik mekanizması yorumu: MCAR / MAR / MNAR.]
- Veri küpü: örneklemde genel dolandırıcılık oranı %1,10 (551 / 50.000);
  [ay / yaş grubu / kanal kırılımı ve Simpson paradoksu bulgusu].
- Birliktelik (Seçenek B, tablo ayrıklaştırılarak işleme çevrildi):
  [sık öğe kümesi sayısı, min_support, max_len]; fraud_bool = 1 hedefli
  [N] kural çıkarıldı. En dikkat çekici kural: [öncül] ⇒ dolandırıcılık
  (güven [...], lift [...], Kulczynski [...]). Bu ilişkiler nedensellik göstermez.
- Weka [sürüm] Apriori karşılaştırması: [Python ile eşleşen kural sayısı ve
  farklar].

Sınırlılıklar: hedef bir vekildir (bankanın yakaladığı dolandırıcılık); veri
sentetik ve anonimleştirilmiştir; çalışma 50.000 satırlık örneklemle yapılmıştır.

##Repo yapısı ve dosyalar
.
├── README.md  
├── Proje1/  
│   ├── [Defter adı].ipynb  
│   └── [2.5'te üretilen dosyalar, varsa: *.joblib, *.json]  
└── Proje2/            (final teslimiyle eklenecek)  

| Dosya | Açıklama |
|---|---|
| proje1/[defter].ipynb | Kodlar, çıktılar, grafikler, okuma notları, yorumlar, Weka karşılaştırmaları ve beyanlar |
| [diğer dosyalar] | [defterin 2.5 bölümünde gerçekten ürettikleriniz] |

Veri paylaşımı: Base.csv ve bundan türetilen temiz veri / OOF tahmin dosyaları
depoya konmaz.Veri defterdeki indirme hücresiyle alınır.

## Katkı beyanı
| Üye | Alt başlıklar | İş (kod / analiz / yorum / sunum) | Sunumda anlattığı |
|---|---|---|---|
| Eda Güvenç | Bölüm 1 | [...] | 1.3 |
| Yasin Öztürk | Bölüm 2 | [...] | 2.1 |
| İslam Işık | Bölüm 3 | [...] | 3.3 |  

## Kaynaklar

**Veri kaynağı**
- Jesus, S., Pombal, J., Alves, D., Cruz, A., Saleiro, P., Ribeiro, R. P., Gama, J. ve Bizarro, P. (2022). *Turning the tables: Biased, imbalanced, dynamic tabular datasets for ML evaluation (Bank Account Fraud Dataset Suite)*. Kaggle. https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022 (Lisans: CC BY-NC-SA 4.0).

**Proje 1'de kullanılan akademik kaynaklar ve ders kitabı**
- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. *ACM Transactions on Knowledge Discovery from Data (TKDD)*, 6(4), Article 15, 1–21. https://doi.org/10.1145/2382577.2382579
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation*, 10(7), 1895–1923. https://doi.org/10.1162/089976698300017197
- Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework. *Data Mining and Knowledge Discovery*, 21(3), 371–397. https://doi.org/10.1007/s10618-009-0161-2
- Han, J., Kamber, M. ve Pei, J. (2012). *Data Mining: Concepts and Techniques* (3. baskı). Morgan Kaufmann.

**Yapay Zeka Kullanım Beyanı**

- Claude (Anthropic): Proje 1 defterinin ve README'nin ders yönergesine göre gözden geçirilmesinde,defterlerin hazırlanmasında destek alınmıştır .Önerilen değişiklikler grup üyeleri tarafından kontrol edilip uygulanmıştır.
