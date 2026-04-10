# StrukturData-Q1-2501010068-GusAdi-C

# Struktur Data Quis 1 – Array dan Linked List

## Nama Repository
StrukturData-Q1-NIM-NAMA-KLS

---

## Jawaban Quis 1

### 1. Karakteristik Memori dan Akses Data

Array memiliki struktur penyimpanan data yang bersifat **kontigu (berurutan)** di dalam memori. Setiap elemen disimpan pada alamat yang bersebelahan. Oleh karena itu, untuk mengakses elemen ke-i, sistem dapat langsung menghitung alamatnya menggunakan rumus:

alamat = alamat_awal + (index × ukuran_data)

Hal ini membuat waktu akses elemen pada array adalah **O(1)** (konstan).

Sebaliknya, **Singly Linked List** menggunakan penyimpanan **non-kontigu**, di mana setiap node berada di lokasi memori yang berbeda dan dihubungkan dengan pointer. Untuk mengakses elemen tertentu, harus dilakukan penelusuran dari awal hingga node yang diinginkan.

Akibatnya, waktu akses pada linked list adalah **O(n)** (linear).

---

### 2. Analisis Efisiensi Operasi Manipulasi

Linked List lebih unggul dibandingkan array dalam kondisi:
- Penyisipan (insertion) di tengah data
- Penghapusan (deletion) elemen
- Data yang ukurannya sering berubah (dinamis)

Alasannya:
- Linked List tidak perlu menggeser elemen lain
- Hanya perlu mengubah pointer

Sedangkan pada array:
- Harus menggeser elemen setelah posisi tertentu
- Kompleksitas menjadi **O(n)**

Namun, untuk mencari posisi pada Linked List tetap membutuhkan waktu **O(n)**.

---

### 3. Konsep Doubly Linked List

Pada **Doubly Linked List**, setiap node terdiri dari:
- Data
- Pointer ke node berikutnya (next)
- Pointer ke node sebelumnya (prev)

Dampaknya:
- Kelebihan:
  - Bisa traversal dua arah (maju dan mundur)
  - Lebih fleksibel dalam manipulasi data
- Kekurangan:
  - Membutuhkan memori lebih besar
  - Struktur lebih kompleks dibanding Singly Linked List

---

### 4. Mekanisme Circular Linked List

Pada **Circular Linked List**, node terakhir tidak menunjuk ke NULL, melainkan kembali ke node pertama (head).

Hal ini membentuk struktur melingkar.

Contoh penggunaan:
- Sistem **round-robin scheduling** (penjadwalan proses bergiliran)

Keunggulannya:
- Tidak perlu kembali ke awal secara manual
- Perputaran data menjadi lebih efisien

---

### 5. Array Dinamis di Python

Python menggunakan **Dynamic Array** pada tipe data list.

Ketika kapasitas penuh saat melakukan `append`, maka:
1. Python membuat array baru dengan kapasitas lebih besar
2. Menyalin semua elemen lama ke array baru
3. Menambahkan elemen baru

Proses ini disebut **resizing**.

Walaupun resizing membutuhkan waktu **O(n)**, secara keseluruhan operasi `append` dianggap **O(1) amortized** karena tidak sering terjadi.

---

## Kesimpulan

- Array unggul dalam akses cepat (O(1)
- Linked List unggul dalam manipulasi data
- Doubly Linked List lebih fleksibel namun boros memori
- Circular Linked List cocok untuk sistem berulang
- Dynamic Array menggunakan resizing untuk efisiensi

---
