# Detektor Kematangan Buah Sawit YOLO11 (TFLite)

Aplikasi Streamlit untuk mendeteksi kematangan buah kelapa sawit secara real-time dari kamera (streamlit-webrtc) atau video, memakai model YOLO11 dalam format TFLite. Kodenya sama dengan [QCBuahSSM](https://github.com/denizseptalian/QCBuahSSM); yang berbeda adalah file modelnya.

## Isi repositori

- `app.py`: aplikasi Streamlit
- `best_model.tflite`: model deteksi TFLite
- `requirements.txt, packages.txt`: daftar paket

## Menjalankan secara lokal

```bash
pip install -r requirements.txt
streamlit run app.py
```

Untuk Streamlit Community Cloud, `requirements.txt` berisi paket Python dan `packages.txt` berisi paket sistem (apt) yang dibutuhkan.
