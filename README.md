# task2_pm

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

# Simple To-Do App (Flutter)

# Deskripsi
Aplikasi Flutter sederhana untuk mengelola daftar To-Do.  
Fitur utama:
- Menambah to-do
- Menandai selesai atau belum
- Menghapus to-do
- Dua layar (`HomePage` dan `AddTodoPage`)

# Tujuan
- Memahami perbedaan `StatelessWidget` dan `StatefulWidget`.
- Menerapkan `setState` untuk state management.
- Membuat widget tree yang rapi dan mudah dibaca.

# Widget Tree Singkat

MaterialApp
└── HomePage (StatefulWidget)
├── AppBar
├── ListView (TodoItem)
└── FloatingActionButton → AddTodoPage


# Pendekatan State Management
- **`setState` (ephemeral/widget-local state)** digunakan untuk memperbarui daftar to-do.
- Alasan: sederhana, bawaan Flutter, cocok untuk aplikasi kecil.

# Screenshot / Rekaman
1. ![homepage](image.png)
2. ![Menambah To-do](image-1.png)
3. ![Menandai sudah selesai](image-2.png)
4. <video controls src="Simple To-Do App - Google Chrome 2025-09-07 12-46-27.mp4" title="Menghapus list"></video>
  -> Testing menghapus list screenrecord (https://drive.google.com/drive/folders/1s1HgizqOwkkyFtrU-sDaJSDyYboyN0Bn?usp=sharing)

