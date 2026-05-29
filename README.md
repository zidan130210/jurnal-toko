<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jurnal Umum & Laba Rugi Toko</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f4f7f6; color: #333; }
        .container { max-width: 900px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        h2, h3 { text-align: center; color: #2c3e50; }
        .flex-grid { display: flex; gap: 15px; margin-bottom: 15px; flex-wrap: wrap; }
        .form-group { flex: 1; min-width: 150px; display: flex; flex-direction: column; }
        label { font-weight: bold; margin-bottom: 5px; font-size: 14px; }
        input, select, button { padding: 10px; border: 1px solid #ccc; border-radius: 4px; font-size: 14px; }
        button { background-color: #27ae60; color: white; border: none; cursor: pointer; font-weight: bold; }
        button:hover { background-color: #219653; }
        .dashboard { display: flex; justify-content: space-between; margin: 20px 0; gap: 10px; }
        .card { flex: 1; padding: 15px; background: #ecf0f1; border-radius: 6px; text-align: center; }
        .card.untung { background-color: #d4edda; color: #155724; }
        .card.rugi { background-color: #f8d7da; color: #721c24; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: #34495e; color: white; }
        tr:nth-child(even) { background-color: #f9f9f9; }
    </style>
</head>
<body>

<div class="container">
    <h2>Jurnal Umum & Hitung Laba Rugi Otomatis</h2>
    
    <div class="flex-grid">
        <div class="form-group">
            <label>Tanggal</label>
            <input type="date" id="tanggal" required>
        </div>
        <div class="form-group">
            <label>Jenis Jurnal</label>
            <select id="jenis">
                <option value="Pendapatan">Pendapatan (Penjualan Barang)</option>
                <option value="Pengeluaran">Pengeluaran (Beli Stok / Operasional)</option>
            </select>
        </div>
        <div class="form-group">
            <label>Nama Barang / Keterangan</label>
            <input type="text" id="barang" placeholder="Contoh: Keripik Singkong" required>
        </div>
        <div class="form-group">
            <label>Total Nominal (Rp)</label>
            <input type="number" id="nominal" placeholder="Contoh: 50000" required>
        </div>
        <div class="form-group" style="justify-content: flex-end;">
            <button onclick="tambahTransaksi()">Input Transaksi</button>
        </div>
    </div>

    <div class="dashboard">
        <div class="card">
            <h4>Total Pendapatan</h4>
            <p id="totalPendapatan">Rp 0</p>
        </div>
        <div class="card">
            <h4>Total Pengeluaran</h4>
            <p id="totalPengeluaran">Rp 0</p>
        </div>
        <div class="card" id="statusLabaRugi">
            <h4>Laba / Rugi Bersih</h4>
            <p id="labaRugiBersih">Rp 0</p>
        </div>
    </div>

    <h3>Riwayat Jurnal Umum</h3>
    <table>
        <thead>
            <tr>
                <th>Tanggal</th>
                <th>Jenis</th>
                <th>Barang / Keterangan</th>
                <th>Pendapatan (Debet)</th>
                <th>Pengeluaran (Kredit)</th>
            </tr>
        </thead>
        <tbody id="tabelJurnal">
            </tbody>
    </table>
</div>

<script>
    // Array untuk menyimpan data transaksi
    let dataTransaksi = [];

    // Set tanggal hari ini otomatis di form
    document.getElementById('tanggal').valueAsDate = new Date();

    function formatRupiah(angka) {
        return "Rp " + parseInt(angka).toLocaleString('id-ID');
    }

    function tambahTransaksi() {
        const tanggal = document.getElementById('tanggal').value;
        const jenis = document.getElementById('jenis').value;
        const barang = document.getElementById('barang').value;
        const nominal = parseFloat(document.getElementById('nominal').value);

        // Validasi input kosong
        if (!tanggal || !barang || isNaN(nominal) || nominal <= 0) {
            alert("Mohon isi semua data dengan benar!");
            return;
        }

        // Masukkan data ke array
        dataTransaksi.push({ tanggal, jenis, barang, nominal });

        // Reset form nama barang dan nominal setelah input
        document.getElementById('barang').value = '';
        document.getElementById('nominal').value = '';

        // Perbarui tampilan tabel dan hitung ulang keuangan
        updateSistem();
    }

    function updateSistem() {
        const tabel = document.getElementById('tabelJurnal');
        tabel.innerHTML = ''; // Kosongkan tabel sebelum diisi ulang

        let totalPendapatan = 0;
        let totalPengeluaran = 0;

        dataTransaksi.forEach(trx => {
            let debet = "-";
            let kredit = "-";

            if (trx.jenis === "Pendapatan") {
                debet = formatRupiah(trx.nominal);
                totalPendapatan += trx.nominal;
            } else {
                kredit = formatRupiah(trx.nominal);
                totalPengeluaran += trx.nominal;
            }

            // Buat baris tabel baru
            let row = `<tr>
                <td>${trx.tanggal}</td>
                <td><strong>${trx.jenis}</strong></td>
                <td>${trx.barang}</td>
                <td style="color: green;">${debet}</td>
                <td style="color: red;">${kredit}</td>
            </tr>`;
            tabel.innerHTML += row;
        });

        // Hitung Laba Rugi Bersih
        let labaRugiBersih = totalPendapatan - totalPengeluaran;

        // Update Text Dashboard
        document.getElementById('totalPendapatan').innerText = formatRupiah(totalPendapatan);
        document.getElementById('totalPengeluaran').innerText = formatRupiah(totalPengeluaran);
        document.getElementById('labaRugiBersih').innerText = formatRupiah(labaRugiBersih);

        // Update Warna Dashboard Laba/Rugi
        const cardStatus = document.getElementById('statusLabaRugi');
        if (labaRugiBersih > 0) {
            cardStatus.className = "card untung";
        } else if (labaRugiBersih < 0) {
            cardStatus.className = "card rugi";
        } else {
            cardStatus.className = "card";
        }
    }
</script>
</body>
</html>
