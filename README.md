# Data diri

Nama  : Cindy Revalina Simanullang

NIM   : 312410417

Kelas : TI.24.A.3  

Mata Kuliah : Pemrograman Web 1  

---

## Deskripsi
Repository ini berisi latihan lanjutan HTML, mencakup pembuatan **List**, **Table**, dan **Form**.  
Setiap bagian dilengkapi dengan contoh kode HTML untuk memahami struktur dan implementasinya.

---
## Ordered List
```html
<ol>
  <li>Pemrograman Web</li>
  <li>Jaringan Komputer</li>
  <li>Artificial Intelligence</li>
</ol>

<ul type="circle">
  <li>Perpustakaan</li>
  <li>Laboratorium Komputer</li>
  <li>Lapangan Olahraga</li>
</ul>

<dl>
  <dt>Fakultas Sains & Teknologi</dt>
  <dd>Teknik Informatika</dd>
  <dd>Sistem Informasi</dd>
  <dd>Bioteknologi</dd>

  <dt>Fakultas Ilmu Sosial</dt>
  <dd>Ilmu Komunikasi</dd>
  <dd>Psikologi</dd>
</dl>

<table>
  <thead>
    <tr>
      <th>No</th>
      <th>Nama</th>
      <th>Kelas</th>
      <th>Prodi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.</td>
      <td>Aulia Rahman</td>
      <td>TI.24.A.1</td>
      <td>Teknik Informatika</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>Cindy Revalina</td>
      <td>TI.24.A.3</td>
      <td>Sistem Informasi</td>
    </tr>
    <tr>
      <td>3.</td>
      <td>Safitri Eka</td>
      <td>TI.24.A.2</td>
      <td>Teknik Informatika</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th>No</th>
      <th>Fakultas</th>
      <th>Program Studi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1.</td>
      <td rowspan="2">Sains & Teknologi</td>
      <td>Teknik Informatika</td>
    </tr>
    <tr>
      <td>2.</td>
      <td>Sistem Informasi</td>
    </tr>
  </tbody>
</table>

<form action="proses.php" method="post">
  <fieldset>
    <legend>Data Peminjaman</legend>

    <p>
      <label for="nama">Nama Peminjam</label>
      <input type="text" id="nama" name="nama" required>
    </p>

    <p>
      <label for="judul">Judul Buku</label>
      <select id="judul" name="judul" required>
        <option value="">-- Pilih Buku --</option>
        <option value="Pemrograman Web">Pemrograman Web</option>
        <option value="Jaringan Komputer">Jaringan Komputer</option>
        <option value="Kecerdasan Buatan">Kecerdasan Buatan</option>
        <option value="Basis Data">Basis Data</option>
      </select>
    </p>

    <p>
      <label for="alamat">Alamat</label>
      <textarea id="alamat" name="alamat" rows="3" required></textarea>
    </p>

    <p>
      <label>Jenis Kelamin</label>
      <input type="radio" id="jk_l" name="gender" value="Laki-laki" required>
      <label for="jk_l">Laki-laki</label>
      <input type="radio" id="jk_p" name="gender" value="Perempuan" required>
      <label for="jk_p">Perempuan</label>
    </p>

    <p>
      <input type="submit" value="Kirim Data">
    </p>
  </fieldset>
</form>



