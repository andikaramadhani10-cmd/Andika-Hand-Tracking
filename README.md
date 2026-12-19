# Andika Hand Tracking

Aplikasi Hand Tracking berbasis Python menggunakan MediaPipe dan OpenCV.

## Fitur
- Deteksi gerakan tangan.
- Mendukung hingga dua tangan.
- Pemilihan kamera otomatis.
- Mendukung kamera laptop dan webcam eksternal.
- Berbagai efek filter visual.
- Efek portal interaktif berbasis gerakan jari.
- Efek background Galaxy menggunakan segmentasi gambar.

## Teknologi
- Python
- OpenCV
- MediaPipe
- NumPy

## Instalasi

Pastikan Python sudah terinstal.

Jalankan perintah:

```bash
python -m pip install -r requirements.txt
```

## Menjalankan Aplikasi

Pastikan file model berikut berada dalam folder yang sama dengan `main.py`:
- hand_landmarker.task
- selfie_segmenter.tflite

Jalankan:

```bash
python main.py
```

Tekan tombol `Q` untuk keluar dari aplikasi.

## Struktur Folder

```text
Andika-Hand-Tracking/
├── main.py
├── hand_landmarker.task
├── selfie_segmenter.tflite
├── requirements.txt
└── README.md
```

## Credits

Developed and modified as the Andika Hand Tracking project. Please retain the original source attribution and applicable licenses for reused code and model assets.
