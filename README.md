# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış, tek sayfalık etkileşimli **Makine Öğrenmesi** ders materyali ve tarayıcı içinde çalışan **Teachable Machine** parmak sayısı tanıma uygulaması.

## İçerik ve Özellikler

1. **Kural mı, Örnek mi?**: Geleneksel (kural temelli) programlama ile makine öğrenmesi (örnek temelli) yaklaşımını atık ayrıştırma örneği üzerinden karşılaştırır.
2. **Dört Soru, Dört Problem Türü**: Sınıflandırma, Regresyon, Kümeleme ve Boyut Azaltma kavramlarını günlük hayat örnekleriyle açıklar.
3. **Mini Test**: Anlık geri bildirim veren ve puanı hesaplayan 3 soruluk etkileşimli değerlendirme testi içerir.
4. **Modelim (Canlı Kamera ve Görsel Tahmini)**: `model/` klasöründeki Teachable Machine görüntü modelini (`1–5` açık parmak sayısı) doğrudan tarayıcıda çalıştırır.
   - Web kamerası üzerinden anlık tahmin
   - Kamera olmayan cihazlar için **Görsel yükle** desteği
   - Tüm sınıflar için canlı olasılık çubukları

> **Gizlilik:** Kamera görüntüsü ve yüklenen fotoğraflar hiçbir sunucuya gönderilmez; tüm tahmin işlemleri TensorFlow.js ile kullanıcının kendi tarayıcısında çalışır.

## Proje Yapısı

```text
ml-sayfam/
├── index.html          # Ders içeriği, stiller, mini test ve Teachable Machine arayüzü
├── model/
│   ├── metadata.json   # Model sınıf etiketleri (1–5) ve Teachable Machine yapılandırması
│   ├── model.json      # TensorFlow.js model topolojisi ve ağırlık manifesti
│   └── weights.bin     # Eğitilmiş model ağırlıkları
├── .gitignore          # Git tarafından yoksayılacak sistem/editör dosyaları
├── .nojekyll           # GitHub Pages üzerinde Jekyll derlemesini devre dışı bırakır
├── LICENSE             # MIT Lisansı
└── README.md           # Proje dokümantasyonu
```

## Yerel Bilgisayarda Çalıştırma

Tarayıcı güvenlik kuralları (`file://` protokolünde `fetch` ve kamera erişimi kısıtları) nedeniyle `index.html` dosyasını doğrudan çift tıklayarak açmak yerine bir yerel HTTP sunucusu üzerinden çalıştırın:

### Python ile

```bash
python -m http.server 8000
```

Ardından tarayıcıda `http://localhost:8000` adresini açın.

### VS Code Live Server ile

Klasörü VS Code ile açıp **Go Live** (Live Server) eklentisiyle `index.html` dosyasını başlatın.

## GitHub ve GitHub Pages Üzerinde Yayınlama

1. GitHub'da yeni bir depo (ör. `ml-sayfam`) oluşturun.
2. Bu klasördeki tüm dosyaları (`index.html`, `model/`, `README.md`, `.gitignore`, `.nojekyll`, `LICENSE`) depoya yükleyin veya `git` ile gönderin:
   ```bash
   git init
   git add .
   git commit -m "İlk sürüm: Makine Nasıl Öğrenir ders sayfası"
   git branch -M main
   git remote add origin https://github.com/<kullanici-adiniz>/<depo-adiniz>.git
   git push -u origin main
   ```
3. Depo sayfasında **Settings → Pages** bölümüne gidin.
4. **Build and deployment → Source** altında **Deploy from a branch** seçeneğini seçin, dal olarak `main` ve klasör olarak `/ (root)` belirleyip **Save** düğmesine tıklayın.
5. Yayınlanan `https://<kullanici-adiniz>.github.io/<depo-adiniz>/` bağlantısı HTTPS üzerinden çalıştığı için kamera ve model doğrudan çalışacaktır.

## Kendi Modelinizle Değiştirme

1. [Teachable Machine](https://teachablemachine.withgoogle.com/) üzerinde bir **Image Project** (veya **Pose Project**) eğitin.
2. **Export Model → TensorFlow.js → Download my model** adımlarını izleyin.
3. İndirilen `model.json`, `metadata.json` ve `weights.bin` dosyalarını `model/` klasörünün içine kopyalayıp mevcut dosyaların üzerine yazın.
4. Sayfa `metadata.json` içindeki etiketleri otomatik olarak okur ve olasılık çubuklarını yeni modelinize göre günceller.

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
