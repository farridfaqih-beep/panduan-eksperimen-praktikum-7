# Modul Panduan Kerja Kelompok — Praktikum 7 Rekayasa API

**Repository:** `https://github.com/farridfaqih-beep/api-wisata-sulteng-7`
**Status File Dasar:** `openapi.yaml` (bagian C.1–C.4) sudah ada di `main` dan siap dilanjutkan ke 4 Eksperimen.

---

## Pembagian Tugas 4 Anggota Kelompok

| Urutan | Nama Lengkap | Stambuk | Tugas Utama |
| --- | --- | --- | --- |
| **Tahap 0, 4 & 5** | **Muhammad Fariid Faqih** | `F5512510007` | Siapkan branch Git, **Eksperimen 4** (5 test case Postman), gabungkan (*merge*) hasil akhir, buat tag `v2.2.0`, Tabel Kesesuaian, Analisis & Lampiran |
| **Tahap 1** | **Muhamad Algifahri** | `F5512510008` | **Eksperimen 1:** Lengkapi dokumentasi `v2` (`PUT /v2/destinations/{id}`, `/v2/regions`, `/v2/regions/{id}`) & schema `Region` |
| **Tahap 2** | **Selli Selvianti** | `F5512510023` | **Eksperimen 2:** Lengkapi dokumentasi `v1` (`/v1/destinations` & `/v1/destinations/{id}`) bertanda `deprecated` + schema `v1` |
| **Tahap 3** | **Fivian Dwi Intan** | `F5512510025` | **Eksperimen 3:** Tambah endpoint publik `GET /openapi.yaml` di `server.js` (tanpa API key) |

> **Aturan Kerja Tim (Wajib Baca Sebelum Mulai):**
>
> 1. Kerjakan **berurutan dari Tahap 0 → 1 → 2 → 3 → 4 → 5** agar tidak bentrok (*conflict*) di Git. Jangan mulai sebelum dikabari oleh orang di tahap sebelumnya.
> 2. Semua orang bekerja di **satu branch yang sama: `eksperimen-praktikum7`**, dan **satu eksperimen = satu commit**. Jangan bekerja langsung di `main`.
> 3. Sebelum mulai mengedit, selalu jalankan `git pull`. Setelah selesai, wajib `git commit` dan `git push`.
> 4. Di file `openapi.yaml`, **DILARANG memakai tombol `Tab`**. Gunakan **spasi** dan pastikan rata kiri-kanan persis seperti contoh di bawah. Jangan menjalankan *Format Document*.
> 5. **Jangan memakai `git add .`**. Tambahkan file satu per satu sesuai nama (yang ditunjukkan di tiap tahap).
> 6. Jangan pernah meng-commit `.env`, `data/api-keys.json`, dan `data/users.json`. Ketiganya sudah masuk `.gitignore`.
> 7. Jangan memakai `git push --force`. Bila `git push` ditolak, jalankan `git pull` lalu `git push` lagi.

---

## Panduan Singkat Menggunakan Swagger Editor

Setiap kali selesai mengedit `openapi.yaml`, cek hasilnya di Swagger Editor:

1. Buka browser dan kunjungi **`https://editor.swagger.io`**.
2. Buka file `openapi.yaml` di VS Code → tekan `Ctrl + A` → `Ctrl + C`.
3. Klik panel sebelah **kiri** Swagger Editor → `Ctrl + A` → `Backspace` (hapus contoh bawaan) → `Ctrl + V`.
4. Lihat panel sebelah **kanan**:
   - Jika muncul kotak merah bertuliskan **Errors**, periksa nomor barisnya (biasanya kelebihan atau kekurangan 1 spasi). Perbaiki di VS Code lalu tempel ulang.
   - Jika **tidak ada kotak merah**, klik endpoint yang baru ditambahkan untuk memastikan detailnya muncul, lalu **Screenshot** untuk laporan.

---

## TAHAP 0: Persiapan Branch (Fariid)

**Penanggung Jawab:** **Muhammad Fariid Faqih (`F5512510007`)**

### Langkah 1: Bersihkan working tree

Pada salinan project yang diperiksa, `git status` melaporkan puluhan file berubah, kebanyakan hanya karena perbedaan format baris baru (CRLF dan LF) serta file Postman. Periksa dulu:

```
git status --short
git diff --ignore-space-at-eol --stat
```

- Jika kebanyakan hanya beda baris baru: `git config core.autocrlf true`, lalu `git status` lagi.
- Perubahan yang memang ingin disimpan (misalnya README atau file Postman): `git add NAMA-FILE` lalu `git commit` di `main`.
- Perubahan yang tidak diinginkan: `git restore NAMA-FILE` (per file, hati-hati).

Tujuannya satu: `git status` menampilkan *nothing to commit, working tree clean*.

### Langkah 2: Pastikan `main` di GitHub sudah terbaru, lalu buat branch kerja

`openapi.yaml` dari bagian C.1–C.4 sudah ada di `main`. Pastikan itu juga sudah ada di GitHub, lalu buat branch khusus untuk 4 eksperimen:

```
# 1. Pastikan berada di main dan sudah terkirim ke GitHub
git switch main
git push origin main

# 2. Buat branch baru khusus untuk 4 eksperimen lalu kirim ke GitHub
git switch -c eksperimen-praktikum7
git push -u origin eksperimen-praktikum7
```

*(Buka halaman repository di GitHub. Commit teratas di `main` harus "Tambah dokumentasi OpenAPI untuk v2 dan login", dan branch `eksperimen-praktikum7` harus muncul.)*

*(Setelah itu kabari **Algifahri** untuk mulai Tahap 1).*

---

## TAHAP 1: Eksperimen 1 — Melengkapi Dokumentasi `v2` (Algifahri)

**Penanggung Jawab:** **Muhamad Algifahri (`F5512510008`)**
**File yang diubah:** hanya `openapi.yaml`

> **Info hasil uji server:**
>
> | Operasi | Pengaman | Response |
> | --- | --- | --- |
> | `PUT /v2/destinations/{id}` | API key dan Bearer token (role apa pun yang sudah login) | `200`, `400` body tidak lengkap, `401`, `404` id tidak ada |
> | `GET /v2/regions` | API key saja | `200` array region, `401` |
> | `GET /v2/regions/{id}` | API key saja | `200`, `401`, `404` |

### Langkah 1: Ambil Kode Terbaru

```
git fetch origin
git switch eksperimen-praktikum7
git pull
```

### Langkah 2: Edit File `openapi.yaml`

Buka `openapi.yaml` di VS Code, lakukan **4 penambahan** berikut:

**A. Cari bagian `tags:` di atas, tambahkan `- name: Regions` tepat di bawah `- name: Destinations`:**

```yaml
  - name: Regions
```

**B. Cari blok `/v2/destinations/{id}:`. Di dalamnya ada `get:` lalu `delete:`. Sisipkan `put:` berikut DI ANTARA blok `get:` dan baris `    delete:` (indentasi 4 spasi, sejajar dengan `get:` dan `delete:`):**

```yaml
    put:
      tags: [Destinations]
      summary: Mengubah seluruh data satu destinasi
      description: >-
        Mengganti name, category, dan regionId. Ketiga field wajib dikirim.
        Role apa pun yang sudah login boleh memakainya.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DestinationInput'
      responses:
        '200':
          description: Destinasi berhasil diubah
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Destination'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
```

**C. Sisipkan dua alamat region berikut TEPAT DI ATAS baris `  /v2/destinations/{id}:` (indentasi 2 spasi, sejajar dengan alamat lain):**

```yaml
  /v2/regions:
    get:
      tags: [Regions]
      summary: Membaca daftar region
      responses:
        '200':
          description: Daftar region
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Region'
        '401':
          $ref: '#/components/responses/TidakDikenali'
  /v2/regions/{id}:
    parameters:
      - name: id
        in: path
        required: true
        description: Nomor id region
        schema:
          type: integer
          example: 1
    get:
      tags: [Regions]
      summary: Membaca satu region
      responses:
        '200':
          description: Data region
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Region'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
```

**D. Cari bagian `components:` → `schemas:`, lalu sisipkan schema `Region:` TEPAT DI ATAS baris `    DestinationInput:` (indentasi 4 spasi):**

```yaml
    Region:
      type: object
      properties:
        id:
          type: integer
          example: 1
        name:
          type: string
          example: Palu
        latitude:
          type: number
          example: -0.89
        longitude:
          type: number
          example: 119.87
```

### Langkah 3: Cek di Swagger Editor & Screenshot

1. Salin seluruh `openapi.yaml` ke `editor.swagger.io`.
2. Pastikan **tanpa error**, ada tiga kelompok (Login, Destinations, Regions), dan ada **9 operasi**.
3. Klik `PUT /v2/destinations/{id}`, `GET /v2/regions`, dan `GET /v2/regions/{id}`, lalu **ambil Screenshot** tampilan panel kanan (termasuk schema `Region` di bagian Schemas) untuk laporan (Bagian 4.c).

### Langkah 4: Commit & Push ke GitHub

```
git status
git add openapi.yaml
git commit -m "Eksperimen 1: lengkapi dokumentasi v2 (PUT destinasi, regions, schema Region)"
git push
```

*(Kabari **Selli** bahwa Tahap 1 sudah selesai).*

---

## TAHAP 2: Eksperimen 2 — Dokumentasi Versi Lama `v1` (Selli)

**Penanggung Jawab:** **Selli Selvianti (`F5512510023`)**
**File yang diubah:** hanya `openapi.yaml`

> **Info hasil uji server:** Pada `v1`, server melayani `GET` dan `POST` di `/v1/destinations`, serta `GET`, `PUT`, `DELETE` di `/v1/destinations/{id}`. Data `v1` memakai field **`region`** (nama daerah berupa teks, misalnya `"Poso"`), bukan `regionId`. Body `POST` dan `PUT` juga memakai `region` berupa nama. Semua response `v1` membawa header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT`. `DELETE` hanya untuk admin (`403` bagi editor).

### Langkah 1: Ambil Update dari Algifahri

```
git fetch origin
git switch eksperimen-praktikum7
git pull
```

### Langkah 2: Edit File `openapi.yaml`

Buka `openapi.yaml`, lakukan **3 perubahan** berikut:

**A. Di bagian `paths:`, blok `/v1/destinations:` yang sekarang hanya berisi satu `get:` dan merupakan blok terakhir sebelum baris `components:`. HAPUS seluruh blok itu (dari baris `  /v1/destinations:` sampai baris tepat sebelum `components:`), lalu GANTI dengan kode lengkap berikut (sudah termasuk `/v1/destinations/{id}`):**

```yaml
  /v1/destinations:
    get:
      tags: [Destinations]
      summary: Membaca daftar destinasi (versi lama)
      description: Dilayani sampai 30 Juni 2027. Gunakan /v2/destinations.
      deprecated: true
      parameters:
        - name: category
          in: query
          required: false
          description: Menyaring destinasi berdasarkan kategori
          schema:
            type: string
            example: pantai
      responses:
        '200':
          description: Daftar destinasi dengan field region berisi nama daerah
          headers:
            Sunset:
              $ref: '#/components/headers/Sunset'
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/DestinationV1'
        '401':
          $ref: '#/components/responses/TidakDikenali'
    post:
      tags: [Destinations]
      summary: Menambah destinasi baru (versi lama)
      description: Region dikirim berupa nama daerah, bukan regionId.
      deprecated: true
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DestinationV1Input'
      responses:
        '201':
          description: Destinasi berhasil ditambahkan
          headers:
            Location:
              description: Alamat destinasi yang baru dibuat
              schema:
                type: string
            Sunset:
              $ref: '#/components/headers/Sunset'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DestinationV1'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
  /v1/destinations/{id}:
    parameters:
      - name: id
        in: path
        required: true
        description: Nomor id destinasi
        schema:
          type: integer
          example: 1
    get:
      tags: [Destinations]
      summary: Membaca satu destinasi (versi lama)
      description: Dilayani sampai 30 Juni 2027. Gunakan /v2/destinations/{id}.
      deprecated: true
      responses:
        '200':
          description: Data destinasi dengan field region berisi nama daerah
          headers:
            Sunset:
              $ref: '#/components/headers/Sunset'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DestinationV1'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    put:
      tags: [Destinations]
      summary: Mengubah seluruh data satu destinasi (versi lama)
      description: Region dikirim berupa nama daerah, bukan regionId.
      deprecated: true
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DestinationV1Input'
      responses:
        '200':
          description: Destinasi berhasil diubah
          headers:
            Sunset:
              $ref: '#/components/headers/Sunset'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DestinationV1'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    delete:
      tags: [Destinations]
      summary: Menghapus destinasi (versi lama, hanya admin)
      deprecated: true
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      responses:
        '204':
          description: Destinasi berhasil dihapus, tanpa body
          headers:
            Sunset:
              $ref: '#/components/headers/Sunset'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
```

**B. Di bagian `components:` → `schemas:`, tambahkan 2 schema baru TEPAT DI ATAS baris `  responses:` yang berada di bawah `components:` (indentasi 2 spasi; BUKAN `responses:` yang ada di dalam `paths:`), yaitu tepat di bawah schema `Error:`:**

```yaml
    DestinationV1:
      type: object
      properties:
        id:
          type: integer
          example: 1
        name:
          type: string
          example: Danau Poso
        region:
          type: string
          example: Poso
        category:
          type: string
          example: danau
    DestinationV1Input:
      type: object
      required: [name, category, region]
      properties:
        name:
          type: string
          example: Air Terjun Wera
        category:
          type: string
          example: alam
        region:
          type: string
          example: Sigi
```

**C. Pergi ke BARIS PALING AKHIR file. Pastikan kursor berada di baris kosong baru (tekan `Enter` bila perlu), lalu tempel definisi header `Sunset` ini (indentasi 2 spasi karena masih bagian dari `components:`):**

```yaml
  headers:
    Sunset:
      description: Tanggal v1 berhenti dilayani (format HTTP-date)
      schema:
        type: string
        example: Wed, 30 Jun 2027 00:00:00 GMT
```

### Langkah 3: Cek di Swagger Editor & Screenshot

1. Salin seluruh `openapi.yaml` ke `editor.swagger.io`.
2. Pastikan **tanpa error**, ada **10 operasi**, dan kelima endpoint `/v1/...` tampil **pudar/tercoret** (*deprecated*).
3. **Ambil Screenshot** untuk laporan (Bagian 4.c): kelima operasi v1, satu operasi v1 yang dibuka (terlihat header `Sunset`), serta schema `DestinationV1` dan `DestinationV1Input`.

### Langkah 4: Commit & Push ke GitHub

```
git status
git add openapi.yaml
git commit -m "Eksperimen 2: dokumentasikan seluruh operasi v1 (deprecated) dengan schema region"
git push
```

*(Kabari **Fivian** bahwa Tahap 2 sudah selesai).*

---

## TAHAP 3: Eksperimen 3 — Endpoint Publik `GET /openapi.yaml` (Fivian)

**Penanggung Jawab:** **Fivian Dwi Intan (`F5512510025`)**
**File yang diubah:** hanya `server.js`

### Langkah 1: Ambil Update dari Selli

```
git fetch origin
git switch eksperimen-praktikum7
git pull
```

### Langkah 2: Edit File `server.js`

Buka `server.js`, cari fungsi `router`. Di dalamnya ada baris `const aplikasi = await periksaApiKey(req);`. Sisipkan blok berikut **TEPAT SEBELUM** baris itu, supaya endpoint ini dilayani sebelum pengecekan API key:

```js
  // Eksperimen 3: dokumentasi boleh dibaca siapa saja, dilayani sebelum cek API key
  if (req.method === 'GET' && url.pathname === '/openapi.yaml') {
    const isi = await fs.readFile(path.join(__dirname, 'openapi.yaml'), 'utf8');
    res.writeHead(200, {
      'Content-Type': 'text/yaml',
      'Content-Length': Buffer.byteLength(isi)
    });
    return res.end(isi);
  }

  const aplikasi = await periksaApiKey(req);
```

Baris `const aplikasi` hanya penanda letak, jangan ditulis dua kali. `fs` di `server.js` sudah `fs/promises` dan `path` sudah diimpor, jadi tidak perlu impor tambahan. `Buffer.byteLength` dipakai karena `Content-Length` harus dalam byte.

### Langkah 3: Uji Coba & Salin Kode untuk Laporan

Server dengan `--watch` otomatis restart setelah file disimpan. Jalankan tiga uji:

```
curl.exe -i http://localhost:3000/openapi.yaml
curl.exe -i http://localhost:3000/v2/destinations
curl.exe -i -H "x-api-key: ISI_API_KEY_ANDA" http://localhost:3000/v2/destinations
```

Hasil yang benar:

1. Perintah pertama (**tanpa** API key) menjawab `200 OK` dengan `Content-Type: text/yaml` dan menampilkan isi `openapi.yaml`.
2. Perintah kedua tetap menjawab `401` (endpoint lain tetap wajib API key).
3. Perintah ketiga menjawab `200`.

Anda juga bisa membuka `http://localhost:3000/openapi.yaml` di browser. **Ambil Screenshot** keluaran perintah pertama dan kedua, dan **salin potongan kode di atas sebagai teks** untuk laporan (Bagian 4.c).

### Langkah 4: Commit & Push ke GitHub

```
git status
git add server.js
git commit -m "Eksperimen 3: sajikan openapi.yaml lewat GET /openapi.yaml tanpa API key"
git push
```

*(Kabari **Fariid** bahwa Tahap 3 sudah selesai).*

---

## TAHAP 4: Eksperimen 4 — Tambah 5 Test Case Postman (Fariid)

**Penanggung Jawab:** **Muhammad Fariid Faqih (`F5512510007`)**

### Langkah 1: Ambil Update & Jalankan Server

```
git fetch origin
git switch eksperimen-praktikum7
git pull
node --watch --env-file=.env server.js
```

*(Biarkan terminal server tetap menyala selama pengujian di Postman).* Jalankan dulu folder **Praktikum 7** di Collection Runner untuk memastikan kondisi awal: 8 request, 13 pemeriksaan lolos.

### Langkah 2: Buat 5 Request Baru di Folder `Praktikum 7`

Buka Postman → Collection **Praktikum Rekayasa API** → Folder **Praktikum 7** (yang sudah berisi `TC1`–`TC8`). Header `x-api-key` tidak perlu ditambahkan karena sudah diurus script folder.

#### 1. `TC9 Ubah dengan token`

- **Method & URL:** `PUT {{local_url}}/v2/destinations/{{id_baru}}`
- **Authorization:** Bearer Token → `{{token_editor}}`
- **Body (`raw` → `JSON`):**

  ```json
  { "name": "Air Terjun Wera (Diperbarui)", "category": "alam", "regionId": 5 }
  ```

- **Scripts (`Post-response`):**

  ```js
  pm.test('Status 200', function () {
    pm.response.to.have.status(200);
  });
  pm.test('Data berubah sesuai kiriman dan id tetap', function () {
    const data = pm.response.json();
    pm.expect(data.id).to.eql(Number(pm.collectionVariables.get('id_baru')));
    pm.expect(data.name).to.eql('Air Terjun Wera (Diperbarui)');
    pm.expect(data.regionId).to.eql(5);
  });
  ```

#### 2. `TC10 Tambah data tidak lengkap`

- **Method & URL:** `POST {{local_url}}/v2/destinations`
- **Authorization:** Bearer Token → `{{token_editor}}`
- **Body (`raw` → `JSON`)**, sengaja tanpa field `name`:

  ```json
  { "category": "alam", "regionId": 5 }
  ```

- **Scripts (`Post-response`):**

  ```js
  pm.test('Status 400 karena field name tidak ada', function () {
    pm.response.to.have.status(400);
  });
  pm.test('Body memuat field error yang menyebut name', function () {
    const data = pm.response.json();
    pm.expect(data).to.have.property('error');
    pm.expect(data.error).to.include('name');
  });
  ```

#### 3. `TC11 Daftar destinasi v1`

- **Method & URL:** `GET {{local_url}}/v1/destinations`
- **Authorization:** No Auth
- **Scripts (`Post-response`):**

  ```js
  pm.test('Status 200 dan ada header Sunset', function () {
    pm.response.to.have.status(200);
    pm.response.to.have.header('Sunset');
  });
  pm.test('Nilai Sunset sesuai tanggal berakhir v1', function () {
    pm.expect(pm.response.headers.get('Sunset')).to.eql('Wed, 30 Jun 2027 00:00:00 GMT');
  });
  pm.test('Bentuk data v1 memakai field region', function () {
    const data = pm.response.json();
    pm.expect(data[0]).to.have.all.keys('id', 'name', 'region', 'category');
  });
  ```

#### 4. `TC12 Daftar region`

- **Method & URL:** `GET {{local_url}}/v2/regions`
- **Authorization:** No Auth
- **Scripts (`Post-response`):**

  ```js
  pm.test('Status 200', function () {
    pm.response.to.have.status(200);
  });
  pm.test('Body array region dengan field lengkap', function () {
    const data = pm.response.json();
    pm.expect(data).to.be.an('array').that.is.not.empty;
    pm.expect(data[0]).to.have.all.keys('id', 'name', 'latitude', 'longitude');
  });
  ```

#### 5. `TC13 Dokumentasi tanpa API key`

- **Method & URL:** `GET {{local_url}}/openapi.yaml`
- **Authorization:** No Auth
- **Scripts (`Pre-request`) pada request TC13 sendiri** (bukan pada folder). Script folder menambahkan `x-api-key` lebih dulu, lalu script ini membuangnya kembali:

  ```js
  pm.request.headers.remove('x-api-key');
  ```

- **Scripts (`Post-response`):**

  ```js
  pm.test('Status 200 walau tanpa API key', function () {
    pm.expect(pm.request.headers.has('x-api-key')).to.be.false;
    pm.response.to.have.status(200);
  });
  pm.test('Content-Type text/yaml', function () {
    pm.expect(pm.response.headers.get('Content-Type')).to.include('text/yaml');
  });
  pm.test('Body memuat dokumen OpenAPI', function () {
    pm.expect(pm.response.text()).to.include('openapi:');
  });
  ```

### Langkah 3: Atur Urutan Request (PENTING)

Seret request agar urutan akhir folder **Praktikum 7** menjadi:

1. `TC1`, `TC2`, `TC3`, `TC4`, `TC5`
2. **`TC9`** (harus sesudah `TC5` yang membuat data dan `id_baru`, dan sebelum `TC6`–`TC8`)
3. `TC6`, `TC7`, `TC8`
4. `TC10`, `TC11`, `TC12`, `TC13`

Alasannya: `TC8` menghapus data uji, sehingga `PUT` pada data uji hanya bisa dilakukan sebelum itu.

### Langkah 4: Jalankan Collection Runner & Screenshot

1. Klik folder **Praktikum 7** → klik tombol **Run**.
2. Pastikan 13 request tercentang dengan urutan di atas, lalu klik **Run**.
3. Hasil yang benar: **13 request, 25 pemeriksaan lolos, 0 gagal**. Klik **Run Again** sedikitnya 3 kali; hasilnya harus selalu sama.
4. **Ambil Screenshot** hasil Collection Runner untuk laporan (Bagian 4.c), dan salin seluruh test script `TC9`–`TC13` sebagai teks.
5. Jalankan `git status`. Jika `data/destinations.json` ikut berubah, kembalikan: `git restore data/destinations.json`.

> **Opsional (membantu Tabel Kesesuaian):** tambahkan test dengan pola yang sama, yaitu `PUT` tanpa token → `401`, `PUT /v2/destinations/9999` → `404`, `GET /v2/regions/9999` → `404`, `GET /v1/destinations/1` → `200` + header `Sunset`, dan login dengan password salah → `401` (letakkan **di atas `TC3`**, maksimal satu kali, karena 3 kali gagal beruntun mengunci username 60 detik).

### Langkah 5: Commit & Push ke GitHub

Postman menyimpan perubahan collection sebagai file `.yaml` di folder `postman`:

```
git status
git add "postman/collections/Praktikum API/Praktikum-7"
git commit -m "Eksperimen 4: tambah test case 400, PUT, Sunset v1, regions, dan openapi.yaml"
git push
```

*(Jika folder `postman` tidak ikut berubah pada `git status`, berarti Postman Anda tidak tersambung ke folder project. Ekspor folder Praktikum 7 (format Collection v2.1), simpan sebagai `postman/praktikum-7.postman_collection.json`, lalu `git add` file itu.)*

---

## TAHAP 5: Finalisasi Git, Tagging & Laporan (Fariid)

**Penanggung Jawab:** **Muhammad Fariid Faqih (`F5512510007`)**

### Langkah 1: Pemeriksaan Akhir di `eksperimen-praktikum7`

```
git fetch origin
git switch eksperimen-praktikum7
git pull
git log --oneline main..eksperimen-praktikum7
```

Daftar log harus memuat **tepat empat commit** (Eksperimen 1, 2, 3, 4). Lalu:

1. Mulai ulang server, buka `http://localhost:3000/openapi.yaml` tanpa API key.
2. Tempel `openapi.yaml` ke Swagger Editor: harus tanpa error dan **13 operasi**.
3. Jalankan folder Praktikum 7 di Collection Runner 3 kali: harus **25 lolos, 0 gagal**.

### Langkah 2: Merge ke `main`, Buat Tag `v2.2.0`, dan Push

```
# Kembalikan file data jika sempat berubah saat pengujian Postman
git restore data/destinations.json

# Pindah ke main dan gabungkan seluruh eksperimen
git switch main
git pull
git merge --no-ff eksperimen-praktikum7 -m "Gabungkan Eksperimen 1-4 Praktikum 7"

# Buat tag rilis v2.2.0 sesuai modul
git tag -a v2.2.0 -m "Praktikum 7: dokumentasi OpenAPI lengkap dan test case Postman"

# Kirim branch main dan tag ke GitHub
git push origin main
git push origin v2.2.0
```

Verifikasi dengan `git ls-remote --tags origin`, atau lihat tab **Tags** di halaman repository GitHub.

### Langkah 3: Screenshot Riwayat Git

Jalankan perintah berikut lalu ambil screenshot terminalnya untuk lampiran laporan (Bagian 4.g):

```
git log --oneline --decorate --graph -n 12
```

### Langkah 4: Semua Anggota Sinkron

Setelah tag terkirim, semua anggota menjalankan:

```
git switch main
git pull --tags
```

### Langkah 5: Bahan Tabel Kesesuaian (Bagian 4.d Laporan)

Setiap orang menyerahkan bahannya ke Fariid:

| Anggota | Bahan yang diserahkan |
| --- | --- |
| Algifahri | Screenshot Eksperimen 1 dan baris tabel kesesuaian untuk `PUT /v2/destinations/{id}`, `/v2/regions`, `/v2/regions/{id}` |
| Selli | Screenshot Eksperimen 2 dan baris tabel kesesuaian untuk lima operasi `v1` |
| Fivian | Kode Eksperimen 3 sebagai teks, screenshot curl, dan baris tabel untuk `/openapi.yaml` |
| Fariid | Tabel test case baru, script test, screenshot Runner, `git log`, alamat repository, isi `openapi.yaml` final |

Untuk poin **dua perilaku server yang ditemukan tetapi belum tercatat di dokumentasi**, dokumentasi di atas sengaja tidak memuat hal-hal berikut (uji dulu di Postman sebelum dilaporkan):

1. **ID bukan bilangan bulat positif** (misal `GET /v2/destinations/abc` atau `/v2/destinations/0`) → server menjawab **`400`** (`"id harus berupa bilangan bulat positif"`).
2. **Method HTTP tidak didukung** (misal `POST /v2/regions` atau `PATCH /v2/destinations/1`) → server menjawab **`405 Method Not Allowed`** beserta header `Allow`.
3. **`POST /login` tanpa `username` atau `password`** → server menjawab **`400`**.
4. **Login gagal 3 kali berturut-turut** → server menjawab **`429 Too Many Requests`** dengan header `Retry-After` (username dikunci 60 detik).
5. **`GET /v1/regions`** tidak ada → server menjawab **`404`** (`"Endpoint tidak ditemukan"`).
6. **`GET /v2/destinations?regionId=...`** menyaring data, tetapi query ini belum ada di dokumentasi.

---

## Pemecahan Masalah

| Gejala | Kemungkinan penyebab | Solusi |
| --- | --- | --- |
| Server berhenti: `TOKEN_SECRET belum diatur` | `.env` belum ada atau tidak memakai `--env-file` | Letakkan `.env` di folder utama, jalankan `node --env-file=.env server.js` |
| Semua request menjawab `401` | API key tidak dikirim atau tidak ada di `api-keys.json` | Samakan variable `api_key` di Postman dengan isi `data/api-keys.json` |
| Login `401` padahal password benar | `users.json` berbeda dari milik Fariid | Pakai `users.json` dari Fariid |
| Login `429` | 3 kali gagal untuk satu username | Tunggu 60 detik atau restart server |
| `git push` ditolak (`403`) | Undangan collaborator belum diterima | Terima undangan, lalu ulangi |
| `git push` ditolak (*rejected*) | Ada commit baru di GitHub | `git pull`, lalu `git push` lagi |
| Swagger Editor menampilkan error YAML | Indentasi meleset atau tertukar `Tab` | Baca nomor baris pada pesan error, periksa jarak dari tepi kiri |
| `git status` menampilkan puluhan file berubah | Perbedaan format baris baru (CRLF dan LF) | `git config core.autocrlf true`, jangan `git add` file yang bukan milik Anda |
| Port 3000 sudah dipakai | Server lama masih berjalan | Tutup terminal server lama (`Ctrl + C`) |
| Runner gagal di `TC9` atau `TC8` | Urutan salah atau `id_baru` kosong | Pastikan `TC5` jalan lebih dulu dan urutan sesuai Tahap 4 Langkah 3 |