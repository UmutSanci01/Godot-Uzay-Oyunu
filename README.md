# Alfa-gardened

**Alfa-gardened**, Godot Engine ile geliştirilmiş Türkçe arayüze sahip, 650×650 sabit ekranlı bir uzay atış oyunudur. Oyuncu, yukarıdan gelen düşmanlara ateş eder; seviyeleri tamamladıkça düşman sayısını ve zorluk hızını artırır.

![Oyun simgesi](icon.png)

## Özellikler

- A ve D tuşları veya yön tuşlarıyla yatay hareket
- Space tuşuyla tekli veya sürekli ateş
- Artan seviyelerde daha fazla düşman
- Can, hız ve isabet (accuracy) güçlendirmeleri
- Düşmanlara çarpma ve ateş etmeye karşı sağlık sistemi
- Skor ve seviye bilgisi gösteren HUD
- Patlama, ıska ve hasar animasyonları
- Arka plan müziği ve ses efektleri
- Ana menü, yeniden başlatma ve oyun sonu ekranları

## Kontroller

| Eylem | Tuş |
| --- | --- |
| Sola hareket | `A` veya `Sol Ok` |
| Sağa hareket | `D` veya `Sağ Ok` |
| Ateş | `Space` |
| Ana menüye dön | `Esc` |

## Hemen Oyna

Depoda hazır derlenmiş sürümler bulunmaktadır:

- **Linux:** [`uzay oyunu2.1.x86_64`](uzay%20oyunu2.1.x86_64)
- **Windows:** [`arcade space2.1.exe`](arcade%20space2.1.exe)

Linux sürümünü terminalden çalıştırmak için:

```bash
chmod +x "uzay oyunu2.1.x86_64"
./"uzay oyunu2.1.x86_64"
```

Windows sürümünü doğrudan `arcade space2.1.exe` dosyasından çalıştırabilirsiniz.

## Kaynaktan Çalıştırma

Bu proje **Godot 3** formatındadır (`config_version=4`).

1. [Godot Engine 3.x](https://godotengine.org/download) sürümünü yükleyin.
2. Depoyu klonlayın:

   ```bash
   git clone https://github.com/Umut-Umut/Godot-Uzay-Oyunu.git
   cd Godot-Uzay-Oyunu
   ```

3. Godot'ta **Import** seçeneğiyle `project.godot` dosyasını açın.
4. Ana sahneyi çalıştırmak için Godot editöründe **Play** butonuna basın veya `F6` tuşunu kullanın.

## Proje Yapısı

```text
.
├── animations/       Efekt animasyon kaynakları
├── fonts/            Oyun yazı tipi ve HUD stili
├── images/           Arka plan, düşman ve güçlendirme görselleri
├── scenes/           Godot sahne dosyaları (.tscn)
├── scripts/          Oyun mekaniği ve yönetici GDScript dosyaları
├── sounds/           Müzik ve ses efektleri
├── project.godot     Godot proje yapılandırması
└── export_presets.cfg Windows ve Linux dışa aktarma ayarları
```

## Kurulum ve Çalıştırma Notları

- Oyun, 650×650 piksel sabit pencere boyutunda çalışır.
- Pencere yeniden boyutlandırılamaz.
- Dışa aktarma ayarları Windows Desktop ve Linux/X11 hedeflerini içerir.
- Kaynak dosyalar ve `.import` çıktıları projeyle birlikte bulunur.

## Katkıda Bulunma

Hata bildirimleri ve geliştirme önerileri için GitHub Issues kullanılabilir. Değişikliklerden önce yeni bir dal oluşturmanız önerilir:

```bash
git checkout -b ozellik/yeni-gelistirme
```

## Lisans

Bu depo için şu anda lisans bilgisi belirtilmemiştir.
