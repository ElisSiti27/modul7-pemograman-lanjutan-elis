# Modul 7 - Inheritance dan Overriding Python

Repository ini berisi latihan dan tugas mata kuliah Pemrograman Lanjutan untuk Modul 7. Materi utamanya adalah **inheritance** (pewarisan) dan **overriding** (penimpaan metode) menggunakan bahasa pemrograman Python.

Project ini dibuat untuk pemula yang ingin memahami cara membuat class induk, class anak, dan penggunaan ulang metode dalam pemrograman berorientasi objek.

## Materi yang Dipelajari

### 1. Inheritance atau Pewarisan

Inheritance memungkinkan sebuah class anak menggunakan atribut atau metode dari class induk.

Contoh:

```python
class Animal:
    def speak(self):
        print("Animal is speaking")

class Dog(Animal):
    pass

dog = Dog()
dog.speak()
```

Pada contoh di atas, class `Dog` mewarisi metode `speak()` dari class `Animal`.

### 2. Overriding atau Penimpaan Metode

Overriding dilakukan ketika class anak membuat metode yang namanya sama dengan metode class induk, tetapi memiliki perilaku yang berbeda.

```python
class Animal:
    def sound(self):
        print("Hewan mengeluarkan suara")

class Dog(Animal):
    def sound(self):
        print("Anjing menggonggong")
```

### 3. Penggunaan `super()`

Fungsi `super()` digunakan untuk memanggil metode atau konstruktor milik class induk dari class anak.

```python
class Book(Product):
    def __init__(self, name, price, author):
        super().__init__(name, price)
        self.author = author
```

## Daftar File

| File | Pembahasan |
|---|---|
| `KonsepInheritance.py` | Konsep dasar inheritance |
| `KonsepOverriding.py` | Konsep dasar overriding |
| `LatihanInheritance.py` | Latihan inheritance |
| `LatihanOverriding.py` | Latihan overriding |
| `MetodeSuper().py` | Penggunaan metode `super()` |
| `OverloadingTidakDidukungPython.py` | Contoh bahwa Python tidak mendukung overloading seperti beberapa bahasa lain |
| `OverridingMetode.py` | Contoh penimpaan metode |
| `PewarisanBertingkat.py` | Pewarisan dari beberapa tingkatan class |
| `SingleInheritance.py` | Satu class anak mewarisi satu class induk |
| `StudiKasusOverriding.py` | Studi kasus overriding |
| `SubclassdariSuperclass.py` | Membuat subclass dari superclass |
| `TokoOnlineInheritance.py` | Studi kasus inheritance pada toko online |
| `TugasBankAccountOverriding.py` | Perhitungan bunga rekening dengan overriding |
| `TugasInheritance.py` | Tugas inheritance pada class produk |

## Persyaratan

- Python versi 3.10 atau lebih baru
- Terminal atau command prompt
- Visual Studio Code, terminal bawaan Python, atau IDE lain

## Cara Menjalankan Program

1. Pastikan Python sudah terpasang:

   ```bash
   python --version
   ```

2. Masuk ke folder project:

   ```bash
   cd Modul7_Elis
   ```

3. Jalankan salah satu file Python:

   ```bash
   python KonsepInheritance.py
   ```

4. Ganti nama file sesuai program yang ingin dijalankan.

Contoh lain:

```bash
python TugasBankAccountOverriding.py
python TugasInheritance.py
```

## Cara Menggunakan Repository

### Kloning Repository

```bash
git clone https://github.com/ElisSiti27/modul7-pemograman-lanjutan-elis.git
cd modul7-pemograman-lanjutan-elis
```

### Menjalankan dari Terminal

```bash
python NamaFile.py
```

## Tujuan Pembelajaran

Setelah mempelajari project ini, diharapkan dapat:

- Membuat class induk dan class anak
- Memahami cara kerja inheritance
- Menggunakan kembali metode dari class induk
- Membuat overriding pada class anak
- Menggunakan `super()` untuk memanggil class induk
- Membuat studi kasus sederhana menggunakan konsep OOP
