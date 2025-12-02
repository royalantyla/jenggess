# Changelog - Jengges Multiplayer

## [Update] - Fitur Khusus As

### Fitur Baru
- **Fitur Khusus Pengambilan As dari Discard**: Jika pemain belum pernah meld, memiliki 3 As di tangan, dan ada As di pembuangan, maka pemain dapat langsung mengambil As tersebut untuk membuat Set As.

### Perubahan Teknis

#### 1. Fungsi Baru: `canTakeAceForSpecialCase(hand, takenCards)`
- **Lokasi**: `jengges.html` (sebelum fungsi `drawDeck`)
- **Fungsi**: Mengecek apakah kondisi khusus terpenuhi
- **Parameter**:
  - `hand`: Array kartu di tangan pemain
  - `takenCards`: Array kartu yang diambil dari discard
- **Return**: `true` jika punya ≥3 As di tangan dan ada As di kartu yang diambil

#### 2. Modifikasi Fungsi: `takeDiscard(n)`
- **Perubahan**: Menambahkan validasi khusus untuk kasus As
- **Logic**:
  ```javascript
  const specialAceCase = !me.hasMelded && canTakeAceForSpecialCase(me.hand, take);
  ```
- **Efek**: Jika kondisi khusus terpenuhi, parameter `allowAceSet` di `existsNumberRunUsing` akan menjadi `true`

#### 3. Modifikasi Fungsi: `botTakeOption(hand)`
- **Perubahan**: Bot juga dapat menggunakan fitur khusus As
- **Logic**: Sama seperti pemain manusia, bot akan mengecek kondisi khusus sebelum mengambil kartu

#### 4. Update Pesan: `MSG` Object
- **Penambahan**: Pesan baru `specialAceAllowed` untuk memberikan feedback kepada pemain

#### 5. Logging
- **Penambahan**: Log khusus ketika pemain menggunakan fitur ini:
  ```
  "[Nama Pemain] menggunakan fitur khusus: 3 As di tangan + ambil As dari discard!"
  ```

### Testing
- File test tersedia di `test-ace-feature.html`
- Buka file tersebut di browser untuk melihat hasil test otomatis
- 5 test cases mencakup berbagai skenario:
  1. Kondisi valid (3 As + ambil As) ✓
  2. Tidak cukup As di tangan (2 As) ✗
  3. Tidak ambil As dari discard ✗
  4. Lebih dari 3 As di tangan ✓
  5. Ambil multiple kartu termasuk As ✓

### Dokumentasi
- README.md telah diupdate dengan penjelasan fitur baru
- Aturan khusus ditambahkan di bagian "Aturan Permainan"

### Kompatibilitas
- ✓ Multiplayer mode
- ✓ Bot AI
- ✓ Semua browser modern
- ✓ Backward compatible dengan game state yang ada

### Cara Menggunakan Fitur
1. Pastikan Anda belum pernah meld di ronde ini
2. Kumpulkan 3 As di tangan Anda
3. Tunggu hingga ada As muncul di discard pile
4. Klik tombol "Ambil" pada As di discard
5. Sistem akan otomatis mengizinkan pengambilan
6. Lakukan meld Set As seperti biasa

### Catatan Penting
- Fitur ini HANYA berlaku jika pemain **belum pernah meld** di ronde tersebut
- Setelah meld pertama, aturan normal berlaku (Set As dari discard hanya jika sudah pernah meld)
- Bot AI juga dapat menggunakan fitur ini secara otomatis

### Files Modified
1. `jengges.html` - Game logic utama
2. `README.md` - Dokumentasi
3. `CHANGELOG.md` - File ini (baru)
4. `test-ace-feature.html` - File test (baru)

---

## [Update] - Timer & Auto-Play System (v2.1.0)

### Fitur Baru
- **15 Detik Countdown Timer**: Setiap giliran pemain dibatasi 15 detik
- **Visual Progress Bar**: Progress bar dengan color coding (blue → yellow → red)
- **Pulse Animation**: Warning animation saat waktu < 5 detik
- **Auto-Play Cerdas**: Sistem otomatis memilih aksi terbaik jika timeout

### Auto-Play Features
1. **Smart Draw**: Evaluasi discard pile, ambil yang terbaik atau dari deck
2. **Optimal Meld**: Prioritas number runs (longest) → JQK → Ace sets
3. **Best Discard**: Buang kartu terburuk yang tidak bisa di-meld
4. **Rule Compliance**: Mengikuti semua aturan game (no wild discard, dll)

### Technical Changes
- Timer duration: 60s → 15s
- Removed penalty system
- Added `autoPlayBestMove()` function
- Added `evaluateBestDiscardTake()` function
- Added `findBestMeld()` function
- Added `findWorstCard()` function
- Added `canCardBeInAnyMeld()` function
- Visual progress bar with smooth animation
- Color-coded timer states

### User Experience
- Game lebih cepat dan dinamis
- Tidak ada stuck/waiting
- Visual feedback yang jelas
- Fair untuk semua pemain

### Files Modified
1. `jengges.html` - Timer & auto-play system
2. `TIMER-FEATURE.md` - Dokumentasi lengkap (baru)
3. `CHANGELOG.md` - Update log

---

**Tested by**: Automated test suite
**Status**: ✓ Ready for production
**Version**: 2.1.0
