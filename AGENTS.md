# feature-view - Agent Guide

Alat Rust yang membaca tujuh manifest di `docs/view/` lalu menghasilkan peta fitur HTML. Ini alat workspace, bukan service: tidak punya kios, tidak punya port, dan tidak menjadi alasan mengubah kode service tanpa plan. Batas dan perintah resminya ada di `AGENTS.md` root Monoframe bagian 8 dan 16; panduan pemakaian ada di `README.md` dan `how_to_run.md`.

## Cabang dan remote

- Repo ini berdiri sendiri: `https://github.com/Iman874/feature-view.git`, branch `main`. Ini BUKAN `Iman874/photobox.git`, jadi aturan root bagian 10 tentang "satu remote untuk semua service" dan tabel cabang per service tidak berlaku di sini.
- Repo ini publik dan terbaca tanpa token. Artinya: jangan pernah menulis kredensial, nama customer, isi DB produksi, log produksi, atau objek R2 ke dalam berkas apa pun di sini. Data contoh wajib fiktif (`contoh/` sudah begitu).
- Mainline: `main`. Kerja landing ke `main`, bukan ke cabang jangka panjang kedua.
- Nama cabang tidak diubah. Kalau tracking rusak, yang diperbaiki adalah trackingnya: `git branch --set-upstream-to=origin/main main`.
- Root `Monoframe/` bukan repo git, jadi tidak ada commit yang mencakup alat ini bersama service. Commit dan push hanya dari dalam folder ini.

## Rilis dan tag

- Bentuk tag: `feature-view-<versi>`, dipasang pada commit sumber rilis sebelum perubahan diumumkan ke luar.
- SSOT versi: kunci `version` di `Cargo.toml`. Angka dibaca dari sana, bukan dari `CHANGELOG.md` dan bukan dari nama folder plan.
- Rilis lama tidak di-tag mundur (keputusan owner 2026-11-14). Repo ini terukur belum punya satu pun tag, jadi tag pertama adalah rilis berikutnya.
- `CHANGELOG.md` ikut diperbarui pada commit yang sama saat `Cargo.toml` dinaikkan; bila tidak, jangan menyebutnya rilis.
- Cabang `release/...` hanya dibuat kalau ada garis lama yang masih harus ditambal. Bentuk: `release/feature-view-<major>.x`, dan dihapus begitu garis itu berhenti dipakai.
- Repo ini punya CI di `.github/workflows/ci.yml`. Statusnya bergerak: pengukuran 2026-11-14 pada dua run terakhir justru `failure`. Jangan pernah menulis "CI hijau" tanpa run terbaru yang Anda buka sendiri, dan jangan menyimpulkan hijau dari test lokal.

## Gerbang verifikasi alat ini

- `cargo run --manifest-path tools/feature-view/Cargo.toml -- generate`, lalu `-- check` sampai exit 0, dan `-- audit` setelah manifest berubah.
- `cargo test` dan `cargo clippy --all-targets -- -D warnings` tanpa warning.
- Keluar `2` pada `generate`/`check`/`audit` berarti manifest tidak terbaca, sering karena dijalankan dari folder yang salah, bukan karena ada fitur bermasalah.
- `docs/view/index.html` adalah hasil generate di repo workspace, bukan di repo ini. Berkas itu jangan diedit manual.
- Alat ini tidak mengenal nama repo dari dalam kodenya; identitas halaman berasal dari `config.tsv` dan `public/render.js`.
