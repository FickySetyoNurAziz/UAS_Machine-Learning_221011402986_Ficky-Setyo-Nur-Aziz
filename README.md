# Tugas UAS Machine Learning

Implementasi algoritma **K-Means Clustering**, **Principal Component Analysis (PCA)**, dan **Q-Learning (Reinforcement Learning)** dari nol menggunakan **NumPy**, **Pandas**, dan **Matplotlib** (tanpa `scikit-learn` pada bagian utama A–D). Library `scikit-learn` hanya digunakan khusus pada bagian **Bonus** sebagai pembanding validasi.

## Identitas
- **Nama:** Ficky Setyo Nur Aziz
- **NIM:** 221011402986
- **`RANDOM_STATE`:** `86` (dua digit terakhir NIM)
- **Kernel Jupyter:** `uas-ml`

---

## Struktur File
Pastikan seluruh file dataset berada di folder yang sama dengan notebook:
- `tugas_UAS.ipynb` — Notebook utama berisi implementasi dan analisis Bagian A, B, C, D, dan Bonus
- `Kopi_Data.csv` — Dataset untuk Bagian A (K-Means Clustering)
- `Smartphone_Data.csv` — Dataset untuk Bagian B (PCA + K-Means Clustering)
- `Maze_Map.csv` — Peta labirin 7×9 untuk Bagian C (Q-Learning GridWorld)
- `README.md` — Dokumentasi proyek ini

---

## Instalasi & Cara Menjalankan

1. **Aktifkan virtual environment** (PowerShell di VS Code):
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```
   *(Jika belum ada, buat dengan `python -m venv .venv` lalu aktifkan.)*

2. **Pasang dependensi yang diperlukan:**
   ```powershell
   pip install numpy pandas matplotlib jupyter scikit-learn
   ```
   *(Catatan: `scikit-learn` hanya dibutuhkan untuk menjalankan sel **Bonus**.)*

3. **Daftarkan kernel Jupyter (jika belum terdaftar):**
   ```powershell
   python -m ipykernel install --user --name uas-ml --display-name "uas-ml"
   ```

4. **Jalankan Notebook:**
   - Buka `tugas_UAS.ipynb` di VS Code.
   - Pilih kernel **`uas-ml`** di pojok kanan atas.
   - Klik **Run All** agar seluruh sel berjalan berurutan dari atas ke bawah (import $\rightarrow$ definisi class $\rightarrow$ Bagian A $\rightarrow$ Bagian B $\rightarrow$ Bagian C $\rightarrow$ Bagian D $\rightarrow$ Bonus) dan menghindari `NameError`.

---

## Ringkasan Implementasi

### 1. Bagian A — K-Means Clustering (`Kopi_Data.csv`)
- Preprocessing menggunakan custom `StandardScaler`.
- Clustering menggunakan custom `KMeans` (`n_clusters=4`, `RANDOM_STATE=86`).
- Evaluasi menggunakan custom **Silhouette Score** dan **Inertia**.

### 2. Bagian B — PCA & K-Means (`Smartphone_Data.csv`)
- Standarisasi fitur dengan custom `StandardScaler`.
- Reduksi dimensi menggunakan custom `PCA` (2 komponen utama, menangkap sekitar `78.95%` variansi total).
- Perbandingan hasil clustering antara fitur penuh (`km_b_full`) dan ruang PCA (`km_b_pca`) menggunakan penyelarasan permutasi label (`itertools.permutations`).

### 3. Bagian C — Q-Learning (`Maze_Map.csv`)
- Custom environment `GridWorld` dengan tipe sel: `.` (biasa), `S` (start), `G` (goal, `+20`), `H` (hole, `-20`), `W` (wall), dan `M` (lumpur, `mud_reward` dapat diubah).
- Custom agent `QLearning` dengan kebijakan $\epsilon$-greedy (`alpha=0.1`, `gamma=0.9`, `epsilon=1.0`, `epsilon_decay=0.99`, `epsilon_min=0.05`, `500` episode).
- Eksperimen **C5** menguji pengaruh nilai `mud_reward` (`-1`, `-2`, `-5`, `-10`, serta titik imbang teoritis `-3`).
- Visualisasi grid, kebijakan (policy), dan jalur optimal menggunakan `draw_grid`.

### 4. Bagian Bonus — Validasi dengan `scikit-learn`
- Membandingkan hasil implementasi custom NumPy terhadap `StandardScaler`, `PCA`, `KMeans`, dan `silhouette_score` dari `scikit-learn`.
- **Bagian A (`K=4`):** Inertia identik (`23.6910`), Silhouette identik (`0.6325`), pemetaan cluster 1-ke-1 (`120/120` cocok).
- **Bagian B (`PCA 2 komponen`, `K=3`):** Inertia identik (`160.9882`), Silhouette identik (`0.6183`), kecocokan label `120/120`, dan magnitudo loading PCA sama persis.

---

## Catatan Troubleshooting
- **`NameError` (mis. `pd`, `permutations`, `GridWorld`, `QLearning`, `draw_grid`, `K_B`, `km_b_full`):** Pastikan seluruh sel dijalankan secara berurutan dari atas menggunakan **Run All**.
- **`ModuleNotFoundError: No module named 'sklearn'`:** Jalankan `pip install scikit-learn` pada environment aktif, lalu restart kernel sebelum menjalankan sel Bonus.
