<h1 align="center">
 🕹️⋆˚࿔ Projek UAS  Pemrograman Berorientasi Objek
</h1>

<div align="center">
<h2>Nama Project: Game pixel berjudul Monster Island</h2>

![Kelompok](https://img.shields.io/badge/Kelompok-2-1E3A8A?style=for-the-badge)
![Kelas](https://img.shields.io/badge/Kelas-TIC%202025-1E3A8A?style=for-the-badge)



</div>

---

## ⚔⊹ ࣪ ˖ Deskripsi Project
<div align="justify">

Game ini merupakan game pixel art dengan tema survival dan farming.
Pada awal game MC akan spawn di sebuah pulau kosong dan bertemu
dengan NPC. Saat awal NPC akan memberikan tutorial menanam tanaman
yang akan digunakan dalam mode bertempur, menambang di gua untuk
mendapatkan item dan membeli benih untuk ditanam.
MC dapat menanam biji yang didapat dari NPC ataupun yang
didapatkan dari gua atau saat selesai mode pertempuran. MC wajib menyiram
tanaman agar tanaman dapat tumbuh dan digunakan untuk mode
pertempuran. Ada sistem cuaca yang dapat mempengaruhi tanaman dan
tanaman dapat bermutasi.
MC bisa menentukan waktu bertempurnya, jika MC melewatkan satu
hari tampa mode bertempur maka akan game over. Mode bertempur seperti
Plant VS Zombie. MC menggunakan tanaman yang didapatkan dari farming
untuk mode bertempur. MC juga bisa menambang dan mendapatkan item
secara acak di salahsatu gua.
</div>


---

## ᯤ⁹⁹⁹⁺ Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | **Dhika Karya Prasetya** | 25051204086 | 
| 2 | **Bintang Atsal Faros** | 25051204139 | 
| 3 | **Febriana Regina Artanti** | 25051204148 |
| 4 | **Maulana dwi febrian arajak** | 25051204186 | 


---

## ִ🎮🎧 Fitur Utamaִֶָ

- Spawn
- Jual beli benih di NPC
- Menanam tanaman
- Battle mode
- Mining
- Inventory
  
---


## ᯓ★ Cara Menjalankan Program
### Kebutuhan
- Git (opsional jika unduh zip)
- Python


1. Download Zip & ekstrak, atau
2. Clone repo ini
```bash
git clone https://github.com/BintangAF/python_game_Luna-Island.git
cd python_game_Luna-Island
```
3. Setup Virtual Environment & Unduh dependensi
```bash
python -m venv .venv
source .venv/bin/activate          # Windows (CMD): .venv\Scripts\activate.bat
pip install -r REQUIREMENT.md
```
6. Jalankan file `main.py` di terminal
```bash
python main.py
```

---

## 👾 Penjelasan implementasi OOP ˖ ݁𖥔 ݁˖
<div align ="justify">
 <ul>
<li><b>Encapsulation :</b> Setiap objek dalam game direpresentasikan sebagai class yang memiliki atribut dan method masing-masing. Contohnya: Player menyimpan data <i>inventory</i>, <i>plant</i> menyimpan informasi tumbuhan tanaman, monster menyimpan atribut <i>damage</i> dan HP, <i>inventory</i> menyimpan kumpulan item yang dimiliki pemain</li>
<li><b>Inheritance :</b> Dalam game ada beberapa class yang mewarisi class lain seperti: Player dan NPC mewarisi <i>Character</i>, <i>sedds</i>, <i>food item</i>, dan <i>tools</i> mewarisi class item, slime dan zommbie mewarisi class monster</li>
<li><b>Polymorphism :</b> Polymorphism diterapkan melalui pewarisan class. Contohnya: Method use() pada class Item dapat memiliki implementasi berbeda pada <i>Seed</i>, <i>FoodItem</i>, dan <i>Tool.</i> Method attack() pada class Monster dapat dijalankan berbeda oleh Slime maupun Zombie. </li>
<li><b>Abstraction :</b>  Abstraksi diterapkan dengan memisahkan sistem game menjadi beberapa komponen utama, antara lain: Sistem karakter (Character, Player, NPC), Sistem item (Item, Seed, FoodItem, Tool), Sistem pertanian (Farm, Plant), Sistem pertarungan (Monster, Slime, Zombie),  Sistem <i>world</i> (Map, Cave, DaySystem, WeatherSystem)</li>
</ul>
 </div>
 
---
## ⚔️ Screenshot tampilan program

<h3>☰ Halaman Main Menu</h3> 
<img width="1283" height="722" alt="WhatsApp Image 2026-06-05 at 07 54 32" src="https://github.com/user-attachments/assets/69daafa9-1942-45d3-876d-66ad9ed11881" />
<br><br>
 
<h3>ִ ࣪𖤐 Halaman Tutorial</h3>
<img width="1283" height="722" alt="WhatsApp Image 2026-06-05 at 07 26 14" src="https://github.com/user-attachments/assets/0d450e69-994b-4c9d-8166-1fd8db86e518" />
<br><br>

<h3>˚ ༘⋆🤖｡˚Halaman Interaksi Dengan NPC</h3>
<img width="1283" height="722" alt="belanja di npc" src="https://github.com/user-attachments/assets/a92e99b8-5bca-4322-b579-4c5106cdeb32" />
<br><br>

<h3>🛒🛍️ Halaman Beli</h3>
<img width="1283" height="722" alt="penjual biji tanaman" src="https://github.com/user-attachments/assets/79919559-7b03-47b2-845f-25a916fcb842" />
<br><br>

<h3>💵 Halaman Jual</h3>
 <img width="1283" height="722" alt="penjual plant" src="https://github.com/user-attachments/assets/d20e8616-71d4-4c48-9df6-c506606c66f2" />
<br><br>

<h3>🛠️ Halaman Crafting</h3>
<img width="1283" height="722" alt="penjual craft" src="https://github.com/user-attachments/assets/e206a456-80a0-408d-a9be-593cc27d39dc" />
<br><br>

<h3>🧰🛠 Halaman Inventory</h3>
<img width="1602" height="940" alt="inventory" src="https://github.com/user-attachments/assets/01760cfc-9f3f-49c0-aad3-54fc1cb37808" />
<br><br>

<h3>˚˖𓍢ִ໋🍃˚Halaman Cave.⛰️⋆☁️</h3>
<img width="1602" height="940" alt="goa" src="https://github.com/user-attachments/assets/51563c8f-b535-468e-8e8e-9c58d7e12b54" />
<br><br>

<h3>𓃽𓃽𓀚 Halaman Farm</h3>h3>
 <img width="1602" height="940" alt="farm" src="https://github.com/user-attachments/assets/2bc8aaf6-0379-49ab-bc51-d7c563bc18d3" />
<br><br>

<h3>🏠︎ Halaman Home</h3>
<img width="1602" height="940" alt="rumah" src="https://github.com/user-attachments/assets/e252b2a0-75ed-458b-a6fd-525272017c4b" />
<br><br>

<h3>⚔︎ Halaman Battle</h3>
<img width="1602" height="940" alt="battle_scene" src="https://github.com/user-attachments/assets/4a49b705-afcb-4c58-8501-c26cdd7293c1" />
