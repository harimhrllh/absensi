<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Absensi Sekolah</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #4CAF50;
            color: white;
            text-align: center;
            padding: 1rem;
        }
        .container {
            max-width: 800px;
            margin: 2rem auto;
            padding: 1rem;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        h2 {
            color: #333;
        }
        form {
            margin-bottom: 2rem;
        }
        label {
            display: block;
            margin-bottom: 0.5rem;
        }
        input, select, button {
            width: 100%;
            padding: 0.5rem;
            margin-bottom: 1rem;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button {
            background-color: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 2rem;
        }
        th, td {
            padding: 0.5rem;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        th {
            background-color: #f2f2f2;
        }
        .guru-section {
            display: none;
        }
        .toggle-btn {
            margin-bottom: 1rem;
            background-color: #2196F3;
        }
        .toggle-btn:hover {
            background-color: #0b7dda;
        }
    </style>
</head>
<body>
    <header>
        <h1>Sistem Absensi Sekolah</h1>
    </header>
    <div class="container">
        <h2>Absensi Siswa</h2>
        <form id="absensiForm">
            <label for="nama">Nama Siswa:</label>
            <input type="text" id="nama" required>
            
            <label for="kelas">Kelas:</label>
            <input type="text" id="kelas" required>
            
            <label for="status">Status Absensi:</label>
            <select id="status" required>
                <option value="">Pilih Status</option>
                <option value="Hadir">Hadir</option>
                <option value="Izin">Izin</option>
                <option value="Sakit">Sakit</option>
                <option value="Alfa">Alfa</option>
            </select>
            
            <button type="submit">Absen</button>
        </form>
        
        <button class="toggle-btn" id="toggleGuru">Pantau Absensi (Untuk Guru)</button>
        
        <div class="guru-section" id="guruSection">
            <h2>Daftar Absensi Hari Ini</h2>
            <table id="absensiTable">
                <thead>
                    <tr>
                        <th>Nama</th>
                        <th>Kelas</th>
                        <th>Status</th>
                        <th>Waktu</th>
                    </tr>
                </thead>
                <tbody id="absensiBody">
                    <!-- Data akan diisi oleh JavaScript -->
                </tbody>
            </table>
        </div>
    </div>

    <script>
        // Fungsi untuk menyimpan data absensi ke localStorage
        function saveAbsensi(data) {
            let absensi = JSON.parse(localStorage.getItem('absensi')) || [];
            absensi.push(data);
            localStorage.setItem('absensi', JSON.stringify(absensi));
        }

        // Fungsi untuk memuat data absensi dari localStorage
        function loadAbsensi() {
            let absensi = JSON.parse(localStorage.getItem('absensi')) || [];
            const tbody = document.getElementById('absensiBody');
            tbody.innerHTML = '';
            absensi.forEach(item => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${item.nama}</td>
                    <td>${item.kelas}</td>
                    <td>${item.status}</td>
                    <td>${item.waktu}</td>
                `;
                tbody.appendChild(row);
            });
        }

        // Event listener untuk form absensi
        document.getElementById('absensiForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const nama = document.getElementById('nama').value;
            const kelas = document.getElementById('kelas').value;
            const status = document.getElementById('status').value;
            const waktu = new Date().toLocaleString();
            
            const data = { nama, kelas, status, waktu };
            saveAbsensi(data);
            loadAbsensi(); // Update tabel setelah absen
            
            // Reset form
            document.getElementById('nama').value = '';
            document.getElementById('kelas').value = '';
            document.getElementById('status').value = '';
            
            alert('Absensi berhasil dicatat!');
        });

        // Toggle untuk bagian guru
        document.getElementById('toggleGuru').addEventListener('click', function() {
            const section = document.getElementById('guruSection');
            if (section.style.display === 'none' || section.style.display === '') {
                section.style.display = 'block';
                loadAbsensi(); // Muat data saat dibuka
            } else {
                section.style.display = 'none';
            }
        });

        // Muat data saat halaman dimuat
        window.addEventListener('load', loadAbsensi);
    </script>
</body>
</html>
