# Timer & Auto-Play Feature

## Overview
Sistem timer telah diperbarui menjadi **15 detik per turn** dengan **auto-play cerdas** yang akan mengambil alih jika pemain tidak melakukan aksi.

## Fitur Utama

### ⏱️ Countdown Timer (15 Detik)
- **Durasi**: 15 detik per giliran
- **Visual**: Progress bar dengan color coding
- **Update**: Real-time setiap 100ms untuk smooth animation

### 🎨 Visual Indicators

#### Time Remaining Colors
1. **15-11 detik**: 
   - Background: Blue gradient
   - Icon: ⏱️
   - Status: Normal

2. **10-6 detik**: 
   - Background: Yellow gradient
   - Icon: ⏱️
   - Status: Warning

3. **5-0 detik**: 
   - Background: Red gradient
   - Icon: ⏰
   - Status: Critical (dengan pulse animation)

### 🤖 Auto-Play System

Ketika timer habis, sistem akan otomatis melakukan aksi terbaik:

#### Step 1: Draw Card
```
1. Evaluasi kartu di Discard Pile
2. Jika ada kombinasi bagus → Ambil dari Discard
3. Jika tidak → Ambil dari Deck
```

#### Step 2: Meld Cards (Maksimal 3x)
```
Priority:
1. Number Runs (6 kartu → 3 kartu)
2. JQK Runs
3. Ace Sets (4 kartu → 3 kartu)

Validasi:
- Tidak boleh habis kartu jika ambil dari Deck
- Harus sisakan minimal 2 kartu jika ambil dari Deck
- Tidak boleh langsung habis jika ambil dari Discard
```

#### Step 3: Discard Card
```
Strategi:
1. Buang kartu yang tidak bisa di-meld
2. Prioritas kartu dengan nilai terendah
3. Jangan buang As jika belum pernah meld
4. Jangan buang Wild card
```

## Algoritma Auto-Play

### 1. Evaluasi Discard Pile
```javascript
evaluateBestDiscardTake(player)
- Cek 3 kartu teratas
- Cek 2 kartu teratas
- Cek 1 kartu teratas
- Return: Jumlah kartu terbaik untuk diambil (0-3)
```

### 2. Find Best Meld
```javascript
findBestMeld(hand)
Priority:
1. Number runs (longest first: 6→5→4→3)
2. JQK runs (exactly 3)
3. Ace sets (4→3)
Return: {type, cards, meld} atau null
```

### 3. Find Worst Card
```javascript
findWorstCard(hand, hasMelded)
Strategy:
1. Filter kartu yang tidak bisa di-meld
2. Sort by base value (lowest first)
3. Avoid As jika belum meld
4. Avoid Wild cards
Return: Card object
```

### 4. Can Card Be In Any Meld
```javascript
canCardBeInAnyMeld(card, hand)
Check:
1. Number runs (3-6 cards)
2. JQK runs (3 cards)
3. Ace sets (3-4 cards)
Return: boolean
```

## Technical Details

### Timer Implementation
```javascript
// Start timer
turnDeadline = Date.now() + 15000; // 15 seconds

// Update every 100ms
setInterval(tick, 100);

// Calculate progress
const progress = (ms / 15000) * 100;
```

### Visual Progress Bar
```html
<div style="width: ${progress}%; background: rgba(255,255,255,0.3)">
```

### Auto-Play Trigger
```javascript
if(ms <= 0) {
  onTurnTimeout();
  autoPlayBestMove();
}
```

## User Experience

### Visual Feedback
1. **Progress Bar**: Menunjukkan waktu tersisa secara visual
2. **Color Coding**: Mudah melihat status waktu
3. **Pulse Animation**: Warning saat waktu hampir habis
4. **Auto-Play Log**: Sistem mencatat semua aksi otomatis

### Logging
```
"[Player] timeout! Sistem mengambil alih..."
"[Player] (AUTO) ambil dari Deck"
"[Player] (AUTO) meld: number-run"
"[Player] (AUTO) buang 5♠"
```

## Benefits

### Untuk Pemain
- ✅ Game lebih cepat dan dinamis
- ✅ Tidak perlu khawatir AFK
- ✅ Sistem memilih aksi terbaik
- ✅ Visual feedback yang jelas

### Untuk Game Flow
- ✅ Tidak ada stuck/waiting forever
- ✅ Multiplayer lebih smooth
- ✅ Konsisten 15 detik per turn
- ✅ Fair untuk semua pemain

## Configuration

### Timer Duration
```javascript
// Ubah di fungsi startTurnTimer()
turnDeadline = Date.now() + 15000; // 15 detik
```

### Max Melds Per Turn
```javascript
// Ubah di fungsi autoPlayBestMove()
let maxMelds = 3; // Maksimal 3 meld
```

### Update Frequency
```javascript
// Ubah di fungsi startTurnTimer()
setInterval(tick, 100); // 100ms = smooth
```

## Testing

### Test Scenarios
1. ✓ Timer countdown dari 15 ke 0
2. ✓ Color changes at 10s and 5s
3. ✓ Pulse animation at 5s
4. ✓ Auto-draw from deck
5. ✓ Auto-draw from discard (if beneficial)
6. ✓ Auto-meld (multiple times)
7. ✓ Auto-discard worst card
8. ✓ Respect game rules (no wild discard, etc)

### Edge Cases
- ✓ No cards in deck → Skip draw
- ✓ No valid melds → Skip meld
- ✓ All cards are wild → Discard lowest value
- ✓ Round already over → Skip auto-play

## Performance

- **Timer Update**: 100ms interval (smooth)
- **Auto-Play**: Async with delays for visual feedback
- **Meld Search**: Optimized with early exit
- **Memory**: No memory leaks (proper cleanup)

## Compatibility

- ✓ Multiplayer mode
- ✓ Single player mode
- ✓ Bot players
- ✓ All browsers
- ✓ Mobile responsive

---

**Version**: 2.1.0
**Date**: December 2024
**Status**: ✓ Production Ready
