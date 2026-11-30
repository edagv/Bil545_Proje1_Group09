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
**GitHub deposu:**  https://github.com/edagv/Bil545_Proje1_Group09  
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
| | |
|---|---|
| **Veri kümesi** | Bank Account Fraud Dataset (Base.csv) |
| **Kaynak** | https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022 (Jesus vd., 2022, NeurIPS Datasets and Benchmarks) |
| **Lisans** | CC BY-NC-SA 4.0 |
| **Boyut** | 1.000.000 × 32; çalışmada `month` ve `fraud_bool` kırılımına göre tabakalı 50.000 × 32 örneklem (`random_state=42`) |
| **Hedef değişken** | `fraud_bool`: başvurunun dolandırıcılık olarak etiketlenmesi (1) ya da olmaması (0); pozitif oran ≈ %1,10 |

**Verinin indirilmesi:** Veri bu depoda yoktur. Defterin "Veriyi yükleme" hücresi `kagglehub.dataset_download("sgpjesus/bank-account-fraud-dataset-neurips-2022")` ile `Base.csv` dosyasını indirir  

## Sunum videosu

(https://drive.google.com/drive/folders/1s1gBgaXTTdzcsMyDYjjwbdQe5xaYvPlg?usp=drive_link) (bağlantıya sahip olan herkes görüntüleyebilir). Her üye kendi bölümünü anlatır.  

## Depo yapısı
.
├── README.md  
├── proje1/  
│   ├── BIL545_Proje1_Group09.ipynb  
│   ├── weka_kontrol.csv           (1.7 Weka girdisi: ilk 5.000 satır)  
│   ├── baf_b3.arff                (3.4 Weka girdisi: ayrıklaştırılmış tablo)  
│   └── weka_apriori_cikti.txt     (3.4 Weka ham çıktısı)  
└── proje2/  
    └── BIL545_Proje2_Group09.ipynb   (Proje 2 teslimine  eklenecek)  


## Çalıştırma  

1. Defteri Colab'da açın: [Proje 1 Colab bağlantısı] · [Proje 2 Colab bağlantısı]
2. Veriyi yukarıdaki adımlarla yükleyin.
3. **Çalışma Zamanı → Tümünü çalıştır.** Kütüphane sürümleri defterin ilk hücresinde yazdırılır. Bölüm 3'te `mlxtend==0.25.0` kurulur; sürüm farklı görünürse oturumu yeniden başlatıp tümünü yeniden çalıştırın. Tam çalışma yaklaşık 10–20 dakika sürer (2.1 ve 2.3 en uzun hücrelerdir).

## Sonuç özeti

### Proje 1 (vize)
- **Baseline:** `DummyClassifier(prior)`: PR-AUC 0,0110, ROC-AUC 0,5000 (taban = pozitif oran). Weka ZeroR (ilk 5.000 satır): doğruluk %98,94, dolandırıcıların hiçbiri yakalanmadı.
- **En iyi model:** `HistGradientBoostingClassifier`, PR-AUC 0,147 ± 0,026 (5×3 tekrarlı katmanlı ÇD, `month` modelde yok). Rastgele ormandan (0,124 ± 0,023) farkı McNemar (p = 0,94) ve 5×2 ÇD t-testiyle (p = 0,32) anlamlı bulunmadı; model, 2.1'de önceden belirlenen "en yüksek ortalama PR-AUC" kuralıyla seçildi.
- **Sızıntı deneyi:** Ön işleme tüm veride yapıldığında PR-AUC 0,1189 ± 0,0224, `Pipeline` içinde 0,1189 ± 0,0223; bu veride ve bu adımlarla sızıntı ölçülebilir bir iyimserlik yaratmadı (hedefe bağlı adımlar için bunu genellemiyoruz).
- **Önemli bulgular:**
  - Doğruluk bu veride yanıltıcıdır; ana ölçüt PR-AUC. Yanlış alarm oranı %5'e ayarlandığında HistGB dolandırıcıların yaklaşık %47'sini yakalar, ancak uyarıların yaklaşık %9'u gerçek dolandırıcılıktır.
  - Genişleyen pencereli zamansal doğrulamada rastgele ÇD'nin iyimser olduğuna dair kanıt bulunmadı (beş test ayıyla sınırlı, veri sentetik).
  - Birliktelik analizinde en güçlü kurallar `device_os=windows` ve `housing_status=BA` etrafında toplandı (ör. `windows ∧ BA ∧ phone_home_valid=0`: lift 8,2); aynı iki öznitelik modelin permütasyon önemi sıralamasında da ilk ikidedir. Weka kontrolü yalnızca kesişen 4 kuralda hesabı doğruladı.


## Katkı beyanı  

Bu çalışmada GitHub deposundaki defterin (`.ipynb`) yüklenmesi, dosya düzeni ve sürüm yönetimi **Eda Güvenç** tarafından gerçekleştirilmiştir. Bununla birlikte ödevin analiz, kodlama, deneysel değerlendirme ve raporlama süreçlerindeki ilgili bölümlere tüm grup üyeleri eşit ve aktif katkı sağlamıştır.

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| Eda Güvenç | P1 Bölüm 1 (1.1–1.7): veri künyesi, keşifsel analiz, eksiklik analizi, kategorik kodlama, sızıntı deneyi, baseline ve lojistik regresyon, Weka kontrolü (ZeroR/J48); Kaufman okuma notu; Bölüm 1 yorumları | 1.5 Sızıntı deneyi |
| Yasin Öztürk | P1 Bölüm 2 (2.1–2.5): model karşılaştırması ve zamansal doğrulama, karar ağacı yorumu, iç içe ÇD, McNemar ve 5×2 testi, Proje 2 çıktılarının kaydı; Dietterich okuma notu; Bölüm 2 yorumları | 2.3 İç içe çapraz doğrulama ve iyimser yanlılık |
| İslam Işık | P1 Bölüm 3 (3.1–3.4): veri küpü ve Simpson kontrolü, ayrıklaştırma, hedefe yönelik birliktelik kuralları (lift, Kulczynski, IR), model önemiyle karşılaştırma, Weka kontrolü; Wu–Chen–Han okuma notu; Bölüm 3 yorumları | 3.3 Kurallar ve ilgi ölçütleri |


## Kaynaklar

**Veri kaynağı**
- Jesus, S., Pombal, J., Alves, D., Cruz, A., Saleiro, P., Ribeiro, R. P., Gama, J. ve Bizarro, P. (2022). *Turning the tables: Biased, imbalanced, dynamic tabular datasets for ML evaluation (Bank Account Fraud Dataset Suite)*. Kaggle. https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022 (Lisans: CC BY-NC-SA 4.0).

**Proje 1'de kullanılan akademik kaynaklar ve ders kitabı**
- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance. *ACM Transactions on Knowledge Discovery from Data (TKDD)*, 6(4), Article 15, 1–21. https://doi.org/10.1145/2382577.2382579
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms. *Neural Computation*, 10(7), 1895–1923. https://doi.org/10.1162/089976698300017197
- Wu, T., Chen, Y. ve Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework. *Data Mining and Knowledge Discovery*, 21(3), 371–397. https://doi.org/10.1007/s10618-009-0161-2
- Han, J., Kamber, M. ve Pei, J. (2012). *Data Mining: Concepts and Techniques* (3. baskı). Morgan Kaufmann.

**Yapay Zeka Kullanım Beyanı**

Bu projede Claude (Anthropic) yapay zekâ asistanı kullanıldı.Bölüm 1, Bölüm 2 ve Bölüm 3 için kod iskeletleri ve yorum/metin taslakları ile okuma notu taslakları Claude ile hazırlandı. Kodlar Colab'da ve Weka'da grup üyeleri tarafından gerçek veriyle çalıştırıldı ve yorumlar bu çıktılara göre yazıldı; Claude kodu yalnızca yapay (sentetik) veriyle sınadı. 
