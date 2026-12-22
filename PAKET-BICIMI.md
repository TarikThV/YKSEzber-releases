# Paket biçimi (formatVersion 2)

Uygulamaya "Paketler → Paket yükle" ile yüklenen `.json` dosyalarının biçimi. Uygulama hatalı dosyayı Türkçe mesajla (kart kimliği ile) reddeder. Birden çok dosya aynı anda seçilebilir; her dosya ayrı doğrulanır.

## Üst yapı

```json
{
  "format": "yksezber-pack",
  "formatVersion": 2,
  "packId": "kimya-bulmaca",
  "contentVersion": 1,
  "subject": "kimya",
  "mode": "flashcard | mcq | cloze | crossword | match",
  "title": "Kimya bulmaca",
  "description": "isteğe bağlı",
  "topics": [ { "id": "kimya.tyt.atom", "exam": "TYT", "grade": 9, "title": "Atom", "order": 1, "cards": [ ... ] } ]
}
```

- `packId`: küçük harf, rakam, tire (`kimya-bulmaca`). `contentVersion`: pozitif tam sayı; aynı `packId` daha yüksek sürümle yüklenince güncellenir, ilerleme korunur. Bir paket tek moddadır, mod sonradan değişmez.
- `subject`: küçük harfli ASCII (`kimya`). `title` boş olamaz.
- Konu `id`: `ders.tyt|ayt.ad` (`kimya.tyt.atom`). `exam`: `TYT` ya da `AYT`; `grade`: 9–12; `order`: tam sayı. Her konuda en az bir kart.
- Kart `id`: `<konu id>.NNN` (üç hane, `kimya.tyt.atom.001`). Tüm `id`ler (paket, konu, kart) başka yüklü pakette de bulunamaz.
- Her kartta isteğe bağlı `"removed": true` (kart kaldırılmış sayılır, içeriği eksik olabilir). Dosya en çok 25 MB. Birden çok paket `{"format":"yksezber-bundle","formatVersion":1,"packs":[...]}` demetinde verilebilir (en çok 100).
- Ezber, çoktan seçmeli ve boşluk kartlarında isteğe bağlı `image` (`data:image/png|jpeg|webp;base64,...`, çözülmüş en çok 400 KB) ve `imageAlt`.

## Modlar

### flashcard (ezber kartı)
`front`, `back` zorunlu; `extra` isteğe bağlı not.
```json
{ "id": "kimya.tyt.atom.001", "front": "Atomun merkezi?", "back": "Çekirdek", "extra": "Proton ve nötron içerir" }
```

### mcq (çoktan seçmeli)
`question`, tam 5 farklı `choices`, `answer` (0–4), isteğe bağlı `explanation`.
```json
{ "id": "kimya.tyt.atom.002", "question": "Eksi yüklü tanecik?", "choices": ["Proton","Nötron","Elektron","Kuark","Foton"], "answer": 2 }
```

### cloze (boşluk doldurma)
`text` içinde 1–3 boşluk `{{cevap}}` ya da `{{cevap1|cevap2}}`; isteğe bağlı `extra`. Boşluk yalnız noktalamadan oluşamaz.
```json
{ "id": "kimya.tyt.atom.003", "text": "Atomun merkezine {{çekirdek}} denir." }
```

### crossword (bulmaca) — aralıklı tekrar değildir
`answer` kırpıldıktan sonra 3–12 harf (Türkçe harfler serbest; boşluk, rakam, noktalama yok), `clue` boş olamaz; isteğe bağlı `extra`. Uygulama içinde `front`=ipucu, `back`=cevaptır. Bulmaca bir konudan en çok 10 kelimeyle, en çok 13×13 ızgarada üretilir; bu yüzden bir konuda en az 4 (tercihen 8+) kelime ve kelimelerin birbirini kesen harfler paylaşması iyidir. İngilizce klavyeyle yazım ("s" → "ş") doğru sayılır.
```json
{ "id": "kimya.tyt.atom.004", "answer": "ELEKTRON", "clue": "Eksi yüklü atom altı tanecik" }
```

### match (eşleştirme) — aralıklı tekrar değildir
`term` (en çok 60 karakter) ve `definition` boş olamaz; isteğe bağlı `extra`. Oyun 5'er çiftlik turlarla oynanır; bir konuda en az 5 çift olmalı.
```json
{ "id": "kimya.tyt.atom.005", "term": "İzotop", "definition": "Proton sayısı aynı, nötron sayısı farklı atomlar" }
```

Not: bulmaca ve eşleştirme modları günlük kart sayısı, hatırlatma, "Yanlışlarım" ve istatistiğe girmez.
