# Cikgu Praktikum — RPG Fantasi (Demo Hari 1)

Demo web game **first-person POV** yang membawa Cikgu Praktikum ke sebuah akademi sihir. Ini vertical slice Hari 1: **Pagi → Kucing dalam kelas → Laporan**.

## Main sekarang

**https://jackthegiantslayer96.github.io/cikgu-praktikum-rpg/**

## Apa yang dah berfungsi

- 3 skrin bersambung: Pagi, Kucing dalam kelas, Laporan.
- 4 stat: **Ilmu, Disiplin, Kepercayaan, Tenaga**.
- Setiap pilihan mengubah stat dan dikira semula; XP dan bar stat ikut berubah.
- Keputusan disimpan dalam `localStorage`.
- Solo, single-page, HTML + CSS + SVG + JavaScript; tiada install, tiada build, tiada backend.

## Run sendiri

Buka `index.html` terus dalam Chrome/Edge, atau:

```bash
python -m http.server 8088
# buka http://localhost:8088/index.html
```

Di Windows, boleh double-click `RUN_GAME.bat`.

## Nota

Ini **demo vertical slice Hari 1**, bukan lagi loop 5 hari penuh. Quest 02 masih placeholder. Font Google digunakan untuk rupa penuh; tanpa internet, fallback serif digunakan.

Dibina untuk projek game Cikgu Praktikum.
