# Modul 12 - Inheritance Python

Repositori ini berisi contoh program Python untuk mempelajari konsep **inheritance (pewarisan)** pada Pemrograman Berorientasi Objek.

## Materi yang Dipelajari

1. **Multiple inheritance** - satu kelas bisa mewarisi lebih dari satu kelas induk.
2. **Multilevel inheritance** - pewarisan dilakukan melalui beberapa tingkatan kelas.
3. **Method Resolution Order (MRO)** - urutan pencarian metode saat menggunakan inheritance.
4. **Penerapan inheritance** - contoh penggunaan inheritance dalam program sederhana.

## Daftar File

| Nama File | Penjelasan |
| --- | --- |
| `KonsepMultipleInheritance.py` | Contoh dasar multiple inheritance |
| `Latihan.py` | Contoh inheritance pada kelas Animal, Bird, Fish, dan Penguin |
| `MethodResolutionOrder.py` | Contoh penggunaan MRO pada beberapa kelas |
| `MultiLevelInheritancePadaPython.py` | Contoh pewarisan bertingkat |
| `StudiKasus.py` | Contoh gabungan logger dan authenticator dalam aplikasi |
| `Tugas.py` | Contoh perangkat dengan inheritance multiple |

## Persyaratan

- Python versi 3
- Terminal atau command prompt
- Teks editor, misalnya Visual Studio Code

Untuk memastikan Python sudah terpasang, buka terminal dan jalankan:

```bash
python --version
```

## Cara Menjalankan

1. Unduh atau clone repositori ini:

   ```bash
   git clone https://github.com/20252010025-maker/modul12-pemograman-lanjutan_azril.git
   ```

2. Masuk ke folder project:

   ```bash
   cd modul12-pemograman-lanjutan_azril
   ```

3. Jalankan salah satu file Python:

   ```bash
   python KonsepMultipleInheritance.py
   ```

   Ganti nama file sesuai contoh yang ingin dijalankan, misalnya:

   ```bash
   python Latihan.py
   python Tugas.py
   ```

## Contoh Materi

Multiple inheritance berarti sebuah kelas dapat mewarisi dari dua atau lebih kelas induk.

```python
class A:
    def show(self):
        print("Ini dari kelas A")

class B:
    def display(self):
        print("Ini dari kelas B")

class C(A, B):
    pass

obj = C()
obj.show()
obj.display()
```

Pada contoh di atas, objek `C` dapat memakai metode milik `A` maupun `B`.

## Tentang MRO

**MRO** atau *Method Resolution Order* adalah urutan pencarian metode yang digunakan Python ketika sebuah kelas memiliki beberapa kelas induk.

Untuk melihat MRO suatu kelas, gunakan:

```python
print(NamaKelas.mro())
```
