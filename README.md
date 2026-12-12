# Rahmad — eksperimen global output mix

Eksperimen Android untuk mencoba memasang `DynamicsProcessing` dan `LoudnessEnhancer` pada audio session 0, serta memantau aktivitas playback melalui `AudioPlaybackCallback`.

## Batas teknis

- `AudioPlaybackCallback` hanya memberi informasi status pemutaran; callback tidak memberikan isi audio.
- Tidak menggunakan `AudioRecord` dan tidak membuat jalur tangkap-putar ulang.
- Pemasangan efek pada session 0 bergantung pada implementasi Android/OEM dan dapat ditolak oleh perangkat.
- Status "terpasang" berarti objek efek berhasil dibuat, bukan bukti bahwa semua aplikasi pasti terdengar terproses.
- `DynamicsProcessing` tersedia mulai Android API 28. Pada API 26–27, aplikasi hanya mencoba `LoudnessEnhancer`.

## Build

GitHub Actions memakai Java 17 dan Gradle 8.7. Jalankan workflow **Build APK** dari tab Actions. APK debug akan tersedia sebagai artifact bernama `Rahmad-debug-apk`.
