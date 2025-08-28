# Work Shoe Detection — YOLOv11 Raporu

**Tarih:** 2025-08-28 13:47 UTC

## 1) Veri Seti
- Kaynak: Roboflow (`work-shoes-2`)
- Sınıflar: 1 (`work_shoe`)
- Görsel sayıları: **train=64**, **val=18**, **test=9**

## 2) Eğitim Yapılandırması
- imgsz=512, epochs=30, batch=8, seed=42
- Modeller: `yolo11n`, `yolo11s` (pretrained)
- Augment: default (mosaic/HSV/flip vb.)
- Donanım: Colab (CPU) — GPU'da FPS ve eğitim süresi belirgin iyileşir.

## 3) Sonuçlar (test split)
| model   |   params_M |   map50-95 |    map50 |   precision |   recall |
|:--------|-----------:|-----------:|---------:|------------:|---------:|
| yolo11n |       2.58 |   0.605753 | 0.942876 |    1        | 0.88232  |
| yolo11s |       9.41 |   0.604568 | 0.88588  |    0.934477 | 0.888889 |

## 4) Model Boyutu vs Doğruluk (Trade-off)
- `yolo11n`: küçük ve hızlı, mAP50-95 ≈ 0.606
- `yolo11s`: doğrulukta benzer (~±0.01), fakat parametre sayısı ve gecikme daha yüksek
- **Öneri:** Edge/gerçek zaman dağıtım için `yolo11n` tercih edilebilir.

## 5) Örnek Çıkarım
- Üretilen örnekler: `/content/work-shoe-yolo11/outputs/inference_examples/`
- Değerlendirme grafikleri ve etiket dağılımı: `/content/work-shoe-yolo11/outputs/runs/*/`

## 6) ONNX Dışa Aktarım
- ONNX dosyaları: `/content/work-shoe-yolo11/outputs/onnx/` (dynamic axes, opset=12)
- Dağıtım notu: onnxruntime ile CPU/GPU inference yapılabilir.

## 7) Zorluklar ve Notlar
- Küçük veri (64 train / 18 val / 9 test) → metrikler dalgalanabilir.
- Roboflow export uyarısı (boxes vs segments) detection için kritik değil; maskeler yok sayıldı.