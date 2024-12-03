Berikut adalah struktur kelas, properti, method, dan cara jalan build pertama proyek:

### Class Main; tempat mulai jalan program
* Do: Instansi window program
* Do: Mendengar input mouse dari window
* Do: Instansi ScenePlayer
* Do: Suplai Configuration.STARTING_SCENE ke scene ScenePlayer.
* Do: Jalankan ScenePlayer

### Class Configuration; konfigurasi jalan program
* Properti STARTING_SCENE; scene mulai

### Input
* Class MouseListener; mendengar apakah mouse di-click

### Scene
#### Class Scene; menampung data-data scene
* Properti name; scene name
* Properti events; list berurutan peristiwa peristiwa dalam scene
* Class DefinedScenes; scene-scene terdefinisi
#### Class SceneEvent; peristiwa dalam scene
* Property waitForUser = false; bendera untuk ScenePlayer untuk tunggu input dari user
##### Class SceneEventEnd; bendera yang mengakhirkan scene
##### Class SceneEventJump; seperti instruksi jump dalam bahasa pemrograman C, digunakan untuk membuat percabangan kondisi dalam scene
* Properti eventIndex; index dalam properti events class Scene untuk lompat ke
##### Class SceneEventDialog; dialog untuk sebuah karakter
* Properti text; teks dialog
* Properti character; karakter yang berbicara
##### Class SceneEventChoice; memberi pilihan kepada user
* Property waitForUser = true
##### Class SceneEventAddCharacter; menambah karakter dalam scene
* Property character; objek karakter untuk ditambah
* Property id; string unik untuk identifikasi karakter dalam scene, jika null default value adalah nama dari 
##### Class SceneEventRemoveCharacter; menghapus karakter dari scene
* Property characterId; karakter untuk dihapus dari idnya
##### Class SceneEventMoveCharacter; memindah karakter ke posisi tertentu
* Property characterId
* Property position; posisi dalam window akan dipindahkan
* Property pixelsPerSecond = 0; kecepatan perpindahan
#### Class ScenePlayer; memainkan scene, berdependency pada MouseListener dan DialogBox (lakukan Dependency Injection)
* Properti mouseListener; 
* Properti dialogBox;
* Properti scene; scene yang dimainkan
* Properti eventIndex; index current dalam properti events
* Properti isPlaying = false; bendera jika ScenePlayer sedang menjalankan scene
* Metode start(); memulai scene player
* Metode parse(); menjalankan event scene.events di posisi eventIndex
* Method next(); memainkan event berikutnya, memanggil parse() dengan event barunya
* Method jump(); lompat ke index event tertentu, memanggil parse() dengan event barunya

### Character
#### Class Character; data untuk karakter
* Properti nama; nama untuk karakter
* Properti sprites; dictionary gambar-gambar karakter
#### Class DefinedCharacters; karakter-karakter terdefinisi, digunakan untuk membuat penggunaan karakter dalam scene lebih ringan dalam memori dan komputasi
* …; dari cerita

### Dialog
#### DialogBox; manipulasi box dialog
* Method talk(); menulis ke dialog box sebagai suatu karakter

