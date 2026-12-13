# georadar
# GeoRadar Canlı — Küresel Deprem & Uluslararası Uzay İstasyonu (ISS) Radarı

Dünya genelindeki son 24 saatlik sismik hareketleri ve Uluslararası Uzay İstasyonu'nun (ISS) canlı yörünge konumunu özel radar haritası üzerinde gerçek zamanlı görselleştiren tek dosyalık web uygulaması.

## Özellikler
- **3 Saniyelik Canlı ISS Yörünge Takibi:** Uluslararası Uzay İstasyonu'nun anlık enlem/boylam koordinatlarını, irtifasını, hızını ve dünya üzerindeki hareket izini gerçek zamanlı çizer.
- **Canlı Deprem Radarı & Akışı:** Son 24 saatte meydana gelen depremleri büyüklüklerine göre renk kodlu sismik halkalarla haritada gösterir ve sağ panelde kronolojik olarak listeler.
- **Akıllı Bölge ve Şiddet Filtreleri:** Tek tıkla tüm dünya, **Türkiye ve yakın çevresi** veya **M4.5+ şiddetli depremler** arasında geçiş sağlar.
- **Sıfır Harici Kütüphane & API Anahtarsız:** Harita motoru saf HTML5 Canvas ile kodlanmıştır; ücretsiz ve CORS destekli **USGS Earthquake GeoJSON** ve **Where The ISS At API** kaynaklarını kullanır.

## GitHub Pages Üzerinde Yayınlama
1. GitHub hesabınızda yeni bir **Public** repository (depo) oluşturun.
2. İndirdiğiniz `index.html` dosyasını bu depoya yükleyin.
3. Depo ayarlarından **Settings > Pages** sekmesine gidin.
4. **Source** kısmından `Deploy from a branch`, dal olarak `main` seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde siteniz ücretsiz olarak yayına alınacaktır.
