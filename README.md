<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa satuan dari arus listrik?", "id": "Ampere (A) adalah satuan arus." },
  { "en": "Apa satuan dari tegangan listrik?", "id": "Volt (V) adalah satuan tegangan." },
  { "en": "Apa satuan dari hambatan listrik?", "id": "Ohm (Ω) adalah satuan hambatan." },
  { "en": "Bunyi dari Hukum Ohm?", "id": "Tegangan sebanding dengan arus dan hambatan." },
  { "en": "Rumus dasar Hukum Ohm?", "id": "V sama dengan I kali R." },
  { "en": "Apa itu arus searah (DC)?", "id": "Arus mengalir dalam satu arah saja." },
  { "en": "Apa fungsi dari resistor?", "id": "Menghambat atau membatasi aliran arus." },
  { "en": "Apa kepanjangan dari KCL?", "id": "Kirchhoff's Current Law atau Hukum Arus Kirchhoff." },
  { "en": "Bunyi Hukum I Kirchhoff (KCL)?", "id": "Arus masuk percabangan sama dengan arus keluar." },
  { "en": "Apa kepanjangan dari KVL?", "id": "Kirchhoff's Voltage Law atau Hukum Tegangan Kirchhoff." },
  { "en": "Bunyi Hukum II Kirchhoff (KVL)?", "id": "Total tegangan dalam loop tertutup nol." },
  { "en": "Bagaimana cara menghitung hambatan total seri?", "id": "Jumlahkan semua nilai hambatan seri." },
  { "en": "Bagaimana cara menghitung hambatan total paralel?", "id": "Jumlahkan kebalikan nilai semua hambatan." },
  { "en": "Pada rangkaian seri, arusnya bagaimana?", "id": "Arus sama di setiap titik." },
  { "en": "Pada rangkaian seri, tegangannya bagaimana?", "id": "Tegangan terbagi pada setiap resistor." },
  { "en": "Pada rangkaian paralel, tegangannya bagaimana?", "id": "Tegangan sama di setiap cabang." },
  { "en": "Pada rangkaian paralel, arusnya bagaimana?", "id": "Arus terbagi pada setiap cabang." },
  { "en": "Apa rumus daya listrik (P)?", "id": "Daya sama dengan V kali I." },
  { "en": "Apa satuan dari daya listrik?", "id": "Watt (W) adalah satuan daya." },
  { "en": "Apa itu node atau simpul?", "id": "Titik pertemuan dua atau lebih komponen." },
  { "en": "Apa itu loop atau lintasan tertutup?", "id": "Jalur tertutup dalam sebuah rangkaian listrik." },
  { "en": "Apa itu sumber tegangan ideal?", "id": "Tegangan konstan tanpa hambatan dalam." },
  { "en": "Apa itu sumber arus ideal?", "id": "Arus konstan tanpa hambatan dalam." },
  { "en": "Alat untuk mengukur arus listrik?", "id": "Amperemeter, dipasang secara seri." },
  { "en": "Alat untuk mengukur tegangan listrik?", "id": "Voltmeter, dipasang secara paralel." },
  { "en": "Alat untuk mengukur hambatan listrik?", "id": "Ohmmeter atau multimeter." },
  { "en": "Apa yang dimaksud dengan konduktansi (G)?", "id": "Kemampuan menghantarkan arus, kebalikan hambatan." },
  { "en": "Apa satuan dari konduktansi?", "id": "Siemens (S) atau mho." },
  { "en": "Apa itu rangkaian terbuka (open circuit)?", "id": "Rangkaian terputus, arus tidak mengalir." },
  { "en": "Apa itu rangkaian hubung singkat (short circuit)?", "id": "Hambatan nol, arus sangat besar." },
  { "en": "Apa rumus energi listrik (W)?", "id": "Energi sama dengan daya kali waktu." },
  { "en": "Apa satuan dari energi listrik?", "id": "Joule (J) atau Watt-hour." },
  { "en": "Apa yang terjadi jika resistor seri banyak?", "id": "Hambatan total semakin besar." },
  { "en": "Apa yang terjadi jika resistor paralel banyak?", "id": "Hambatan total semakin kecil." },
  { "en": "Apa itu pembagi tegangan (voltage divider)?", "id": "Rangkaian seri untuk membagi tegangan." },
  { "en": "Apa itu pembagi arus (current divider)?", "id": "Rangkaian paralel untuk membagi arus." },
  { "en": "Mengapa KVL berlaku pada loop?", "id": "Karena kekekalan energi dalam rangkaian." },
  { "en": "Mengapa KCL berlaku pada simpul?", "id": "Karena kekekalan muatan listrik." },
  { "en": "Apa definisi dari satu Volt?", "id": "Energi satu Joule per muatan Coulomb." },
  { "en": "Apa definisi dari satu Ampere?", "id": "Satu Coulomb mengalir per detik." },
  { "en": "Apa itu potensiometer?", "id": "Resistor variabel dengan tiga terminal." },
  { "en": "Apa fungsi potensiometer?", "id": "Sebagai pembagi tegangan yang dapat diatur." },
  { "en": "Bahan apa yang menghantarkan listrik?", "id": "Bahan konduktor seperti tembaga, perak." },
  { "en": "Bahan apa yang tidak menghantarkan listrik?", "id": "Bahan isolator seperti karet, plastik." },
  { "en": "Bahan apa yang semi menghantarkan listrik?", "id": "Bahan semikonduktor seperti silikon, germanium." },
  { "en": "Apa itu hambatan dalam (internal resistance)?", "id": "Hambatan yang ada di dalam sumber." },
  { "en": "Apa itu efisiensi daya?", "id": "Rasio daya keluaran terhadap daya masukan." },
  { "en": "Bagaimana hubungan daya dengan hambatan?", "id": "P sama dengan I kuadrat R." },
  { "en": "Bagaimana hubungan daya dengan tegangan?", "id": "P sama dengan V kuadrat per R." },
  { "en": "Apa itu ground atau tanah?", "id": "Titik referensi dengan tegangan nol." },
  { "en": "Sumber tegangan DC contohnya apa?", "id": "Baterai, aki, dan adaptor DC." },
  { "en": "Apa itu analisis Mesh?", "id": "Analisis rangkaian dengan menggunakan KVL." },
  { "en": "Apa itu analisis Node?", "id": "Analisis rangkaian dengan menggunakan KCL." },
  { "en": "Apa itu superposisi?", "id": "Metode analisis dengan satu sumber aktif." },
  { "en": "Syarat menggunakan teorema superposisi?", "id": "Rangkaian harus linier dan punya banyak sumber." },
  { "en": "Apa itu rangkaian linier?", "id": "Output sebanding dengan inputnya." },
  { "en": "Apa itu transfer daya maksimum?", "id": "Daya maksimal saat hambatan beban sama." },
  { "en": "Syarat transfer daya maksimum terjadi?", "id": "Hambatan beban sama dengan hambatan Thevenin." },
  { "en": "Apa itu rangkaian ekuivalen Thevenin?", "id": "Satu sumber tegangan dan satu resistor seri." },
  { "en": "Apa itu rangkaian ekuivalen Norton?", "id": "Satu sumber arus dan satu resistor paralel." },
  { "en": "Bagaimana cara mencari tegangan Thevenin (Vth)?", "id": "Ukur tegangan pada terminal beban terbuka." },
  { "en": "Bagaimana cara mencari hambatan Thevenin (Rth)?", "id": "Matikan sumber, hitung hambatan ekuivalen." },
  { "en": "Bagaimana cara mencari arus Norton (In)?", "id": "Ukur arus pada terminal beban terhubung singkat." },
  { "en": "Apa hubungan antara Rth dan Rn?", "id": "Nilai hambatan Thevenin dan Norton sama." },
  { "en": "Apa hubungan antara Vth, In, dan Rth?", "id": "Vth sama dengan In kali Rth." },
  { "en": "Apa itu transformasi sumber?", "id": "Mengubah sumber tegangan ke sumber arus." },
  { "en": "Apa itu Wheatstone bridge?", "id": "Rangkaian untuk mengukur hambatan tidak diketahui." },
  { "en": "Kondisi setimbang pada jembatan Wheatstone?", "id": "Perkalian silang hambatan nilainya sama." },
  { "en": "Apa itu supermesh?", "id": "Terjadi jika ada sumber arus antara mesh." },
  { "en": "Apa itu supernode?", "id": "Terjadi jika ada sumber tegangan antara node." },
  { "en": "Dalam KCL, arus masuk bertanda apa?", "id": "Arus masuk bertanda positif (konvensi)." },
  { "en": "Dalam KCL, arus keluar bertanda apa?", "id": "Arus keluar bertanda negatif (konvensi)." },
  { "en": "Dalam KVL, kenaikan tegangan bertanda apa?", "id": "Kenaikan tegangan bertanda positif." },
  { "en": "Dalam KVL, penurunan tegangan bertanda apa?", "id": "Penurunan tegangan bertanda negatif." },
  { "en": "Apa itu hukum Joule?", "id": "Panas timbul akibat aliran arus listrik." },
  { "en": "Apa itu sumber tegangan dependen?", "id": "Besar tegangan bergantung besaran lain." },
  { "en": "Apa itu sumber arus dependen?", "id": "Besar arus bergantung besaran lain." },
  { "en": "Elemen pasif dalam rangkaian DC?", "id": "Resistor, tidak menghasilkan energi." },
  { "en": "Elemen aktif dalam rangkaian DC?", "id": "Sumber tegangan dan arus, menghasilkan energi." },
  { "en": "Arus konvensional mengalir dari mana?", "id": "Dari potensial tinggi ke potensial rendah." },
  { "en": "Aliran elektron mengalir dari mana?", "id": "Dari potensial rendah ke potensial tinggi." },
  { "en": "Daya diserap oleh komponen apa?", "id": "Daya diserap oleh resistor (beban)." },
  { "en": "Daya disuplai oleh komponen apa?", "id": "Daya disuplai oleh sumber tegangan/arus." },
  { "en": "Kapan daya diserap bernilai positif?", "id": "Arus masuk ke terminal positif komponen." },
  { "en": "Kapan daya disuplai bernilai positif?", "id": "Arus keluar dari terminal positif sumber." },
  { "en": "Apa itu multimeter atau AVO meter?", "id": "Alat ukur Ampere, Volt, dan Ohm." },
  { "en": "Bagaimana cara membaca gelang warna resistor?", "id": "Warna menunjukkan nilai dan toleransi hambatan." },
  { "en": "Apa itu toleransi pada resistor?", "id": "Batas penyimpangan nilai hambatan sebenarnya." },
  { "en": "Rangkaian listrik sederhana terdiri dari apa?", "id": "Sumber, beban, dan kabel penghantar." },
  { "en": "Apa itu konduktor sempurna?", "id": "Bahan dengan hambatan listrik nol." },
  { "en": "Apa itu isolator sempurna?", "id": "Bahan dengan hambatan listrik tak terhingga." },
  { "en": "Apa itu tahanan jenis (resistivitas)?", "id": "Ukuran kemampuan bahan menahan arus." },
  { "en": "Satuan dari tahanan jenis?", "id": "Ohm-meter (Ω.m) adalah satuannya." },
  { "en": "Bagaimana resistivitas dipengaruhi suhu?", "id": "Pada konduktor, suhu naik resistivitas naik." },
  { "en": "Apa itu koefisien suhu hambatan?", "id": "Perubahan hambatan per derajat celcius." },
  { "en": "Apa itu voltmeter ideal?", "id": "Memiliki hambatan dalam tak terhingga." },
  { "en": "Apa itu amperemeter ideal?", "id": "Memiliki hambatan dalam sama dengan nol." },
  { "en": "Apa itu efek pembebanan (loading effect)?", "id": "Pengaruh alat ukur pada rangkaian diukur." },
  { "en": "Bagaimana cara mengurangi 'loading effect' voltmeter?", "id": "Gunakan voltmeter dengan hambatan sangat besar." },
  { "en": "Rumus hambatan kawat penghantar?", "id": "Hambatan sama dengan rho kali L/A." },
  { "en": "Apa arti 'rho' (ρ) dalam rumus kawat?", "id": "Resistivitas atau hambatan jenis bahan." },
  { "en": "Apa arti 'L' dalam rumus kawat?", "id": "Panjang kawat penghantar (meter)." },
  { "en": "Apa arti 'A' dalam rumus kawat?", "id": "Luas penampang kawat (meter persegi)." },
  { "en": "Kawat semakin panjang, hambatannya bagaimana?", "id": "Hambatannya akan semakin besar." },
  { "en": "Kawat semakin tebal, hambatannya bagaimana?", "id": "Hambatannya akan semakin kecil." },
  { "en": "Apa tujuan analisis Mesh?", "id": "Untuk mencari arus di setiap loop." },
  { "en": "Apa tujuan analisis Node?", "id": "Untuk mencari tegangan di setiap simpul." },
  { "en": "Satuan muatan listrik adalah?", "id": "Coulomb (C) adalah satuan muatan." },
  { "en": "Dalam logam, pembawa muatan adalah?", "id": "Elektron bebas yang bergerak." },
  { "en": "Apa itu tegangan jatuh (voltage drop)?", "id": "Penurunan tegangan saat melewati resistor." },
  { "en": "Berapa hambatan total dua resistor 10Ω paralel?", "id": "Hambatan totalnya menjadi 5 Ohm." },
  { "en": "Berapa hambatan total dua resistor 10Ω seri?", "id": "Hambatan totalnya menjadi 20 Ohm." },
  { "en": "Apa itu hukum kekekalan daya?", "id": "Total daya disuplai sama dengan diserap." },
  { "en": "Bagaimana cara menyederhanakan rangkaian kompleks?", "id": "Gunakan teorema Thevenin atau Norton." },
  { "en": "Kapan superposisi tidak dapat digunakan?", "id": "Jika ada elemen rangkaian non-linier." },
  { "en": "Apa itu Galvanometer?", "id": "Alat deteksi arus listrik sangat kecil." },
  { "en": "Bagaimana cara kerja sekering (fuse)?", "id": "Meleleh dan putus jika arus berlebih." },
  { "en": "Apa fungsi dari sekering (fuse)?", "id": "Melindungi rangkaian dari arus berlebih." },
  { "en": "Apa itu LED (Light Emitting Diode)?", "id": "Dioda yang memancarkan cahaya saat dialiri." },
  { "en": "Polaritas baterai yang lebih panjang?", "id": "Terminal positif pada simbol skematik." },
  { "en": "Polaritas baterai yang lebih pendek?", "id": "Terminal negatif pada simbol skematik." },
  { "en": "Apa itu 'ground' sasis (chassis ground)?", "id": "Bodi logam sebagai titik referensi nol." },
  { "en": "Mengapa burung tidak tersetrum di kabel?", "id": "Tidak ada beda potensial pada kakinya." },
  { "en": "Apa itu rangkaian Delta (Pi)?", "id": "Tiga komponen terhubung seperti segitiga." },
  { "en": "Apa itu rangkaian Wye/Star (T)?", "id": "Tiga komponen terhubung seperti huruf Y." },
  { "en": "Apa gunanya transformasi Delta-Wye?", "id": "Menyederhanakan rangkaian jembatan yang rumit." },
  { "en": "Apa itu linearitas dalam rangkaian?", "id": "Hubungan output dan inputnya linier." },
  { "en": "Resistor 1kΩ sama dengan berapa Ohm?", "id": "Sama dengan 1000 Ohm." },
  { "en": "Arus 1mA sama dengan berapa Ampere?", "id": "Sama dengan 0.001 Ampere." },
  { "en": "Tegangan 1kV sama dengan berapa Volt?", "id": "Sama dengan 1000 Volt." },
  { "en": "Apa warna gelang resistor untuk 1?", "id": "Warna coklat pada gelang pertama/kedua." },
  { "en": "Apa warna gelang resistor untuk 2?", "id": "Warna merah pada gelang pertama/kedua." },
  { "en": "Apa warna gelang resistor untuk 0?", "id": "Warna hitam pada gelang pertama/kedua." },
  { "en": "Apa warna gelang toleransi 5%?", "id": "Warna emas pada gelang toleransi." },
  { "en": "Apa warna gelang toleransi 10%?", "id": "Warna perak pada gelang toleransi." },
  { "en": "Apa itu sirkuit terpadu (IC)?", "id": "Komponen elektronik dalam satu keping silikon." },
  { "en": "Apa itu 'short circuit current'?", "id": "Arus maksimum yang bisa disuplai sumber." },
  { "en": "Apa itu 'open circuit voltage'?", "id": "Tegangan maksimum pada terminal sumber." },
  { "en": "Apa yang terjadi jika baterai dihubung singkat?", "id": "Arus sangat besar, baterai bisa rusak." },
  { "en": "Bagaimana cara menghubungkan voltmeter?", "id": "Secara paralel dengan komponen yang diukur." },
  { "en": "Bagaimana cara menghubungkan amperemeter?", "id": "Secara seri untuk mengukur aliran arus." },
  { "en": "Apa itu 'Kirchhoff's Voltage Law' (KVL)?", "id": "Jumlah aljabar tegangan dalam loop nol." },
  { "en": "Apa itu 'Kirchhoff's Current Law' (KCL)?", "id": "Jumlah aljabar arus di simpul nol." },
  { "en": "Apa itu 'ground loop'?", "id": "Jalur ground yang tidak diinginkan." },
  { "en": "Apa itu 'Direct Current' (DC)?", "id": "Arus yang polaritasnya tetap konstan." },
  { "en": "Bagaimana cara mencari daya pada resistor?", "id": "P sama dengan I kuadrat kali R." },
  { "en": "Kapan dua resistor dikatakan seri?", "id": "Jika hanya terhubung di satu titik." },
  { "en": "Kapan dua resistor dikatakan paralel?", "id": "Jika terhubung di kedua ujungnya." },
  { "en": "Apa itu resistansi ekuivalen?", "id": "Satu resistor pengganti untuk banyak resistor." },
  { "en": "Apa itu sumber tegangan terkendali tegangan (VCVS)?", "id": "Sumber tegangan dikontrol oleh tegangan lain." },
  { "en": "Apa itu sumber tegangan terkendali arus (VCCS)?", "id": "Sumber tegangan dikontrol oleh arus lain." },
  { "en": "Apa itu sumber arus terkendali tegangan (CCVS)?", "id": "Sumber arus dikontrol oleh tegangan lain." },
  { "en": "Apa itu sumber arus terkendali arus (CCCS)?", "id": "Sumber arus dikontrol oleh arus lain." },
  { "en": "Apa itu 'reference node'?", "id": "Simpul referensi, biasanya ground (0V)." },
  { "en": "Jika tegangan 0, arusnya bagaimana?", "id": "Arusnya juga nol, kecuali hubung singkat." },
  { "en": "Jika arus 0, tegangannya bagaimana?", "id": "Bisa ada tegangan (rangkaian terbuka)." },
  { "en": "Hambatan dalam ampermeter ideal berapa?", "id": "Hambatan dalamnya sama dengan nol Ohm." },
  { "en": "Hambatan dalam voltmeter ideal berapa?", "id": "Hambatan dalamnya tak terhingga." },
  { "en": "Apa tujuan utama analisis rangkaian?", "id": "Mencari tegangan dan arus di komponen." },
  { "en": "Kenapa kabel listrik tebal untuk arus besar?", "id": "Agar hambatannya kecil, mengurangi panas." },
  { "en": "Apa itu disipasi daya?", "id": "Energi listrik berubah menjadi panas." },
  { "en": "Apa yang terjadi pada daya saat resistansi naik?", "id": "Daya turun jika tegangan tetap." },
  { "en": "Apa yang terjadi pada arus saat resistansi naik?", "id": "Arus akan turun jika tegangan tetap." },
  { "en": "Apa yang terjadi pada tegangan jatuh saat arus naik?", "id": "Tegangan jatuh juga akan naik." },
  { "en": "Bagaimana cara menaikkan jangkauan ukur voltmeter?", "id": "Pasang resistor seri (multiplier) besar." },
  { "en": "Bagaimana cara menaikkan jangkauan ukur amperemeter?", "id": "Pasang resistor paralel (shunt) kecil." },
  { "en": "Apa itu 'no-load condition'?", "id": "Kondisi rangkaian tanpa beban terhubung." },
  { "en": "Apa itu 'full-load condition'?", "id": "Kondisi rangkaian dengan beban penuh." },
  { "en": "Apa itu tegangan terminal?", "id": "Tegangan aktual pada terminal sumber berbeban." },
  { "en": "Tegangan terminal vs tegangan sumber?", "id": "Tegangan terminal lebih kecil karena hambatan dalam." },
  { "en": "Prinsip dasar analisis superposisi?", "id": "Analisis satu sumber, sumber lain dimatikan." },
  { "en": "Bagaimana cara mematikan sumber tegangan?", "id": "Ganti dengan hubung singkat (short circuit)." },
  { "en": "Bagaimana cara mematikan sumber arus?", "id": "Ganti dengan rangkaian terbuka (open circuit)." },
  { "en": "Apa itu komponen bilateral?", "id": "Karakteristik sama meski arah arusnya dibalik." },
  { "en": "Contoh komponen bilateral?", "id": "Resistor adalah contoh komponen bilateral." },
  { "en": "Apa itu Ohmmeter?", "id": "Alat khusus untuk mengukur nilai hambatan." },
  { "en": "Apakah Hukum Ohm berlaku untuk semikonduktor?", "id": "Tidak selalu, karena bersifat non-linier." },
  { "en": "Apa itu termistor?", "id": "Resistor yang nilainya peka terhadap suhu." },
  { "en": "Apa itu LDR (Light Dependent Resistor)?", "id": "Resistor yang peka terhadap intensitas cahaya." },
  { "en": "Apa yang dimaksud dengan rangkaian planar?", "id": "Rangkaian yang bisa digambar tanpa persilangan." },
  { "en": "Analisis Mesh hanya untuk rangkaian apa?", "id": "Hanya berlaku untuk rangkaian planar." },
  { "en": "Tegangan di kawat penghantar ideal?", "id": "Tegangan jatuh sama dengan nol." },
  { "en": "Satuan daya lain selain Watt?", "id": "Daya kuda (HP) atau horsepower." },
  { "en": "Berapa arus melalui rangkaian terbuka?", "id": "Arus yang mengalir sama dengan nol." },
  { "en": "Berapa tegangan pada rangkaian hubung singkat?", "id": "Tegangan pada ujungnya sama dengan nol." },
  { "en": "Bagaimana cara mengukur arus Norton (In)?", "id": "Hubung singkat terminal, ukur arusnya." },
  { "en": "Bagaimana cara mengukur tegangan Thevenin (Vth)?", "id": "Buka terminal beban, ukur tegangannya." },
  { "en": "Apa itu 'Maximum Power Transfer Theorem'?", "id": "Teorema transfer daya maksimum." },
  { "en": "Kapan daya maksimum ditransfer ke beban?", "id": "Saat resistansi beban sama resistansi sumber." },
  { "en": "Apa itu 'source transformation'?", "id": "Mengubah sumber tegangan-seri ke arus-paralel." },
  { "en": "Hukum apa yang mendasari analisis mesh?", "id": "Hukum Tegangan Kirchhoff (KVL)." },
  { "en": "Hukum apa yang mendasari analisis node?", "id": "Hukum Arus Kirchhoff (KCL)." },
  { "en": "Elemen apa yang menyimpan energi listrik?", "id": "Kapasitor, dalam medan listrik." },
  { "en": "Dalam rangkaian DC, kapasitor dianggap apa?", "id": "Dianggap sebagai rangkaian terbuka (open circuit)." },
  { "en": "Elemen apa yang menyimpan energi magnetik?", "id": "Induktor, dalam medan magnetik." },
  { "en": "Dalam rangkaian DC, induktor dianggap apa?", "id": "Dianggap sebagai hubung singkat (short circuit)." },
  { "en": "Apa itu 'rating' daya resistor?", "id": "Daya maksimum yang bisa ditangani resistor." },
  { "en": "Apa yang terjadi jika rating daya terlampaui?", "id": "Resistor akan panas dan bisa terbakar." },
  { "en": "Apa itu 'node' esensial?", "id": "Simpul yang menghubungkan tiga atau lebih elemen." },
  { "en": "Apa itu 'branch' atau cabang?", "id": "Satu elemen seperti resistor atau sumber." },
  { "en": "Bagaimana hubungan antara node, cabang, dan loop?", "id": "b sama dengan l tambah n kurang 1." },
  { "en": "Apa itu Teorema Millman?", "id": "Menyederhanakan sumber paralel menjadi satu sumber." },
  { "en": "Apa itu dualitas dalam rangkaian?", "id": "Konsep pasangan seperti seri-paralel, KVL-KCL." },
  { "en": "Apa dual dari resistor (R)?", "id": "Konduktor (G) adalah dualnya." },
  { "en": "Apa dual dari loop?", "id": "Node atau simpul adalah dualnya." },
  { "en": "Apa dual dari sumber tegangan?", "id": "Sumber arus adalah dualnya." },
  { "en": "Apa dual dari hubung singkat (short)?", "id": "Rangkaian terbuka (open) adalah dualnya." },
  { "en": "Mengapa analisis node lebih efisien kadang?", "id": "Jumlah node esensial lebih sedikit." },
  { "en": "Apa itu 'ground' virtual?", "id": "Titik yang stabil di 0V tapi tidak terhubung." },
  { "en": "Apa itu 'linearity' (sifat kelinieran)?", "id": "Sifat respons yang sebanding dengan masukan." },
  { "en": "Apa itu 'homogeneity' (sifat kehomogenan)?", "id": "Jika input dikali K, output juga." },
  { "en": "Apakah resistor komponen linier?", "id": "Ya, resistor adalah komponen linier." },
  { "en": "Apakah dioda komponen linier?", "id": "Bukan, dioda adalah komponen non-linier." },
  { "en": "Bagaimana cara mengecek resistor rusak?", "id": "Ukur hambatannya dengan ohmmeter." },
  { "en": "Resistor rusak menunjukkan nilai apa?", "id": "Nilai tak terhingga (terbuka) atau nol (hubung singkat)." },
  { "en": "Apa itu 'breadboard' atau papan proyek?", "id": "Papan untuk merakit prototipe rangkaian." },
  { "en": "Mengapa kabel jumper digunakan di breadboard?", "id": "Menghubungkan komponen tanpa solder." },
  { "en": "Apa fungsi kapasitor dalam rangkaian DC?", "id": "Menyimpan muatan, menghalangi arus DC stabil." },
  { "en": "Apa fungsi induktor dalam rangkaian DC?", "id": "Melewatkan arus DC, seperti kawat biasa." },
  { "en": "Berapa hambatan dalam baterai ideal?", "id": "Hambatan dalamnya sama dengan nol." },
  { "en": "Apa itu regulasi tegangan?", "id": "Kemampuan menjaga tegangan output tetap stabil." },
  { "en": "Apa itu 'bleeder resistor'?", "id": "Resistor pembuang muatan sisa kapasitor." },
  { "en": "Bagaimana cara membaca kode resistor SMD?", "id": "Angka menunjukkan nilai, mirip gelang warna." },
  { "en": "Apa itu 'Surface-Mount Device' (SMD)?", "id": "Komponen yang dipasang di permukaan PCB." },
  { "en": "Apa keuntungan komponen SMD?", "id": "Ukuran lebih kecil, perakitan otomatis." },
  { "en": "Apa itu 'Printed Circuit Board' (PCB)?", "id": "Papan sirkuit cetak untuk komponen." },
  { "en": "Apa itu superkapasitor?", "id": "Kapasitor dengan nilai kapasitansi sangat besar." },
  { "en": "Apa tujuan utama Teorema Thevenin?", "id": "Menyederhanakan sirkuit menjadi sumber tegangan." },
  { "en": "Apa tujuan utama Teorema Norton?", "id": "Menyederhanakan sirkuit menjadi sumber arus." },
  { "en": "Bagaimana cara mengubah sumber arus ke tegangan?", "id": "Gunakan rumus V sama dengan I kali R." },
  { "en": "Dalam transformasi sumber, resistor diapakan?", "id": "Nilai resistornya tetap sama." },
  { "en": "Apa itu 'floating ground'?", "id": "Ground yang tidak terhubung ke bumi." },
  { "en": "Kapan jembatan Wheatstone disebut setimbang?", "id": "Saat voltmeter menunjukkan angka nol." },
  { "en": "Dua baterai 1.5V seri menghasilkan berapa volt?", "id": "Menghasilkan tegangan 3 Volt." },
  { "en": "Dua baterai 1.5V paralel menghasilkan berapa volt?", "id": "Tegangan tetap 1.5 Volt." },
  { "en": "Apa keuntungan baterai dipasang seri?", "id": "Meningkatkan total tegangan keluaran." },
  { "en": "Apa keuntungan baterai dipasang paralel?", "id": "Meningkatkan kapasitas arus (daya tahan)." },
  { "en": "Apa itu 'internal resistance' pada baterai?", "id": "Hambatan internal yang ada di baterai." },
  { "en": "Apa yang menyebabkan tegangan baterai turun saat dipakai?", "id": "Adanya hambatan dalam pada baterai." },
  { "en": "Apa itu 'current loop' dalam analisis Mesh?", "id": "Arus imajiner yang mengalir dalam loop." },
  { "en": "Apa itu 'node voltage' dalam analisis Node?", "id": "Tegangan pada suatu simpul terhadap referensi." },
  { "en": "Bagaimana cara memilih antara Mesh atau Node?", "id": "Pilih yang jumlah persamaannya lebih sedikit." },
  { "en": "Apa itu 'Essential Branch'?", "id": "Cabang yang menghubungkan dua node esensial." },
  { "en": "Apa itu 'passive sign convention'?", "id": "Konvensi tanda untuk daya diserap/disuplai." },
  { "en": "Daya positif pada elemen artinya?", "id": "Elemen tersebut menyerap daya (beban)." },
  { "en": "Daya negatif pada elemen artinya?", "id": "Elemen tersebut menyuplai daya (sumber)." },
  { "en": "Bagaimana cara mencari hambatan total seri-paralel?", "id": "Selesaikan bagian seri/paralel terlebih dahulu." },
  { "en": "Apa itu 'shorting bar'?", "id": "Penghantar untuk menghubung singkat suatu titik." },
  { "en": "Apa itu 'current source'?", "id": "Sumber yang memberikan arus konstan." },
  { "en": "Apa itu 'voltage source'?", "id": "Sumber yang memberikan tegangan konstan." },
  { "en": "Apa itu 'dependent source'?", "id": "Sumber yang nilainya bergantung besaran lain." },
  { "en": "Apakah teorema superposisi berlaku untuk daya?", "id": "Tidak, karena daya bersifat non-linier." },
  { "en": "Apa itu 'ground fault'?", "id": "Hubungan tak sengaja ke ground." },
  { "en": "Apa fungsi 'ground' pada sistem listrik?", "id": "Sebagai proteksi keamanan dan titik referensi." },
  { "en": "Apa itu 'resistivity' (hambatan jenis)?", "id": "Ukuran intrinsik bahan menahan arus." },
  { "en": "Apa itu 'conductivity' (konduktivitas)?", "id": "Ukuran intrinsik bahan menghantarkan arus." },
  { "en": "Apa hubungan konduktivitas dan resistivitas?", "id": "Konduktivitas adalah kebalikan dari resistivitas." },
  { "en": "Mengapa emas sering dipakai di konektor?", "id": "Karena tidak mudah teroksidasi (berkarat)." },
  { "en": "Berapa hambatan ekuivalen tiga resistor sama paralel?", "id": "Nilai satu resistor dibagi tiga." },
  { "en": "Tegangan pada resistor seri terbagi berdasarkan apa?", "id": "Berdasarkan rasio nilai hambatannya." },
  { "en": "Arus pada resistor paralel terbagi berdasarkan apa?", "id": "Terbalik dengan rasio nilai hambatannya." },
  { "en": "Apa itu 'proportionality principle'?", "id": "Prinsip dasar dari sifat kelinieran." },
  { "en": "Apa itu 'additivity principle'?", "id": "Respon total adalah jumlah respon individu." },
  { "en": "Apa itu 'current clamp'?", "id": "Alat ukur arus tanpa memutus rangkaian." },
  { "en": "Apa itu 'continuity test'?", "id": "Tes untuk memeriksa adanya jalur tersambung." },
  { "en": "'Buzzer' pada multimeter berbunyi saat apa?", "id": "Saat tes kontinuitas dan ada sambungan." },
  { "en": "Apa itu 'rheostat'?", "id": "Resistor variabel dengan dua terminal." },
  { "en": "Apa fungsi 'rheostat'?", "id": "Untuk mengatur besar arus dalam rangkaian." },
  { "en": "Perbedaan rheostat dan potensiometer?", "id": "Jumlah terminal dan fungsi utamanya." },
  { "en": "Apa itu 'load resistance'?", "id": "Hambatan dari perangkat yang menggunakan daya." },
  { "en": "Contoh 'load' atau beban?", "id": "Lampu, motor, pemanas, dan lainnya." },
  { "en": "Apa itu 'voltage regulation'?", "id": "Persentase perubahan tegangan dari tanpa beban." },
  { "en": "Nilai regulasi tegangan yang baik?", "id": "Nilai persentase yang sekecil mungkin." },
  { "en": "Apa itu 'crowbar circuit'?", "id": "Sirkuit proteksi terhadap tegangan berlebih." },
  { "en": "Apa itu 'Ohm's Law' (Hukum Ohm)?", "id": "Hubungan antara tegangan, arus, dan hambatan." },
  { "en": "Apa itu 'Wheatstone Bridge' (Jembatan Wheatstone)?", "id": "Sirkuit untuk mengukur hambatan presisi." },
  { "en": "Apa itu 'voltage reference'?", "id": "Sirkuit yang menghasilkan tegangan sangat stabil." },
  { "en": "Berapa daya yang diserap kawat ideal?", "id": "Nol, karena hambatannya juga nol." },
  { "en": "Kapan analisis rangkaian tidak diperlukan?", "id": "Jika hanya ada satu sumber dan beban." },
  { "en": "Apa itu skematik rangkaian?", "id": "Gambar simbolik dari sebuah rangkaian listrik." },
  { "en": "Apa itu 'netlist'?", "id": "Deskripsi tekstual dari koneksi rangkaian." },
  { "en": "Apa itu simulasi rangkaian?", "id": "Menggunakan software untuk menganalisis rangkaian." },
  { "en": "Contoh software simulasi rangkaian?", "id": "SPICE, Multisim, atau Proteus." },
  { "en": "Apa keuntungan simulasi rangkaian?", "id": "Menghemat waktu, biaya, dan aman." },
  { "en": "Apa itu 'node voltage analysis'?", "id": "Analisis tegangan simpul berbasis KCL." },
  { "en": "Apa itu 'mesh current analysis'?", "id": "Analisis arus mesh berbasis KVL." },
  { "en": "Satuan energi yang dipakai PLN?", "id": "Kilowatt-hour (kWh) adalah satuan energi." },
  { "en": "Berapa Joule dalam 1 kWh?", "id": "Sama dengan 3.6 juta Joule." },
  { "en": "Apa itu 'resistive network'?", "id": "Jaringan yang hanya terdiri dari resistor." },
  { "en": "Apa itu 'voltage source dependent'?", "id": "Sumber tegangan yang nilainya dependen." },
  { "en": "Apa itu 'current source dependent'?", "id": "Sumber arus yang nilainya dependen." },
  { "en": "Bagaimana cara menyolder komponen?", "id": "Memanaskan timah untuk menyambung kaki komponen." },
  { "en": "Apa itu 'desoldering'?", "id": "Proses melepaskan komponen dari solderan." },
  { "en": "Apa itu 'flux' dalam solder?", "id": "Bahan untuk membersihkan permukaan sambungan." },
  { "en": "Apa itu 'heat sink'?", "id": "Komponen untuk membuang panas berlebih." },
  { "en": "Mengapa transistor daya butuh heat sink?", "id": "Karena menghasilkan panas yang sangat besar." },
  { "en": "Apa itu 'power supply'?", "id": "Peralatan yang menyediakan daya listrik DC." },
  { "en": "Apa fungsi jembatan dioda pada power supply?", "id": "Mengubah tegangan AC menjadi tegangan DC." },
  { "en": "Apa itu 'voltage follower'?", "id": "Rangkaian Op-Amp dengan gain tegangan satu." },
  { "en": "Berapa hambatan input 'voltage follower' ideal?", "id": "Hambatan inputnya tak terhingga." },
  { "en": "Berapa hambatan output 'voltage follower' ideal?", "id": "Hambatan outputnya sama dengan nol." },
  { "en": "Apa fungsi utama 'voltage follower'?", "id": "Sebagai penyangga (buffer) untuk isolasi rangkaian." },
  { "en": "Apa itu 'current mirror'?", "id": "Rangkaian untuk menyalin nilai arus." },
  { "en": "Mengapa analisis superposisi penting?", "id": "Menyederhanakan analisis rangkaian dengan banyak sumber." },
  { "en": "Apa itu 'linearity principle'?", "id": "Prinsip dasar yang memungkinkan adanya superposisi." },
  { "en": "Bagaimana cara mengecek koneksi 'ground'?", "id": "Ukur hambatannya ke titik ground referensi." },
  { "en": "Hambatan koneksi 'ground' yang baik?", "id": "Nilai hambatannya mendekati nol Ohm." },
  { "en": "Apa itu 'stray capacitance'?", "id": "Kapasitansi tak diinginkan antara dua konduktor." },
  { "en": "Apa itu 'stray inductance'?", "id": "Induktansi tak diinginkan pada sebuah kawat." },
  { "en": "Apa itu 'dead battery'?", "id": "Baterai yang tidak bisa lagi menyuplai daya." },
  { "en": "Apa satuan kapasitas baterai?", "id": "Ampere-hour (Ah) atau milliampere-hour (mAh)." },
  { "en": "Arti 1000 mAh pada baterai?", "id": "Bisa suplai 1000mA selama satu jam." },
  { "en": "Apa itu 'discharging' pada baterai?", "id": "Proses baterai mengeluarkan energi listrik." },
  { "en": "Apa itu 'charging' pada baterai?", "id": "Proses mengisi ulang energi ke baterai." },
  { "en": "Apa itu 'overcharging'?", "id": "Mengisi daya berlebih, bisa merusak baterai." },
  { "en": "Apa itu 'deep discharge'?", "id": "Menguras baterai hingga tegangannya sangat rendah." },
  { "en": "Apa itu 'battery management system' (BMS)?", "id": "Sistem elektronik untuk melindungi dan mengelola baterai." },
  { "en": "Apa itu 'cell balancing'?", "id": "Menyeimbangkan tegangan setiap sel dalam baterai." },
  { "en": "Apa itu 'constant current' (CC) charging?", "id": "Pengisian daya dengan arus yang tetap." },
  { "en": "Apa itu 'constant voltage' (CV) charging?", "id": "Pengisian daya dengan tegangan yang tetap." },
  { "en": "Resistor dihubungkan seri, hambatannya bagaimana?", "id": "Hambatan totalnya selalu lebih besar." },
  { "en": "Resistor dihubungkan paralel, hambatannya bagaimana?", "id": "Hambatan totalnya selalu lebih kecil." },
  { "en": "Apa itu 'voltage reference' presisi?", "id": "Sumber tegangan yang sangat stabil dan akurat." },
  { "en": "Contoh penggunaan jembatan Wheatstone?", "id": "Pada sensor regangan (strain gauge)." },
  { "en": "Apa itu 'null detector'?", "id": "Alat deteksi kondisi nol, seperti galvanometer." },
  { "en": "Apa itu 'Thevenin's Theorem'?", "id": "Teorema untuk menyederhanakan rangkaian linier." },
  { "en": "Apa itu 'Norton's Theorem'?", "id": "Dual dari Teorema Thevenin." },
  { "en": "Kapan Thevenin/Norton sangat berguna?", "id": "Saat menganalisis satu beban dengan banyak sumber." },
  { "en": "Apa itu 'source-free circuit'?", "id": "Rangkaian tanpa sumber independen." },
  { "en": "Apa itu 'Ohm's triangle'?", "id": "Segitiga visual untuk mengingat rumus Ohm." },
  { "en": "Apa itu 'power triangle'?", "id": "Segitiga visual untuk mengingat rumus daya." },
  { "en": "Bagaimana cara kerja potensiometer sebagai rheostat?", "id": "Gunakan terminal tengah dan satu terminal tepi." },
  { "en": "Apa itu 'wiper' pada potensiometer?", "id": "Kontak geser yang bergerak di elemen resistif." },
  { "en": "Apa itu 'taper' potensiometer?", "id": "Hubungan antara posisi wiper dan hambatannya." },
  { "en": "Apa itu 'linear taper'?", "id": "Hambatan berubah secara linier dengan posisi." },
  { "en": "Apa itu 'logarithmic taper'?", "id": "Hambatan berubah logaritmik, untuk audio." },
  { "en": "Apa itu 'voltage spike'?", "id": "Lonjakan tegangan sesaat yang sangat tinggi." },
  { "en": "Apa itu 'voltage dip' atau 'sag'?", "id": "Penurunan tegangan sesaat di bawah normal." },
  { "en": "Apa itu 'series-aiding' pada sumber tegangan?", "id": "Menghubungkan sumber seri untuk menambah tegangan." },
  { "en": "Apa itu 'series-opposing' pada sumber tegangan?", "id": "Menghubungkan sumber seri saling berlawanan." },
  { "en": "Apa itu 'dummy load'?", "id": "Beban artifisial untuk menguji power supply." },
  { "en": "Apa itu 'four-wire sensing' (Kelvin sensing)?", "id": "Teknik pengukuran presisi untuk hambatan rendah." },
  { "en": "Mengapa 'Kelvin sensing' akurat?", "id": "Mengeliminasi efek tegangan jatuh pada kabel." },
  { "en": "Apa itu 'shunt resistor'?", "id": "Resistor presisi rendah untuk mengukur arus." },
  { "en": "Bagaimana cara kerja 'shunt resistor'?", "id": "Ukur tegangan jatuh, hitung arusnya." },
  { "en": "Apa itu 'current sensing amplifier'?", "id": "Penguat untuk memperkuat tegangan di shunt." },
  { "en": "Apa itu 'voltage divider bias'?", "id": "Teknik biasing transistor menggunakan pembagi tegangan." },
  { "en": "Apa itu 'open-loop gain'?", "id": "Penguatan tanpa adanya jalur umpan balik." },
  { "en": "Apa itu 'closed-loop gain'?", "id": "Penguatan dengan adanya jalur umpan balik." },
  { "en": "Apa itu 'negative feedback'?", "id": "Umpan balik yang mengurangi penguatan total." },
  { "en": "Apa keuntungan 'negative feedback'?", "id": "Meningkatkan stabilitas dan linearitas." },
  { "en": "Apa itu 'positive feedback'?", "id": "Umpan balik yang meningkatkan penguatan total." },
  { "en": "Apa kegunaan 'positive feedback'?", "id": "Membuat osilator atau rangkaian bistabil." },
  { "en": "Apa itu 'saturation' pada op-amp?", "id": "Kondisi output mencapai batas tegangan catu." },
  { "en": "Apa itu 'common-mode voltage'?", "id": "Tegangan rata-rata pada kedua input." },
  { "en": "Apa itu 'differential voltage'?", "id": "Selisih tegangan antara kedua input." },
  { "en": "Apa itu 'common-mode rejection ratio' (CMRR)?", "id": "Kemampuan menolak sinyal common-mode." },
  { "en": "Apa itu 'virtual ground' pada op-amp?", "id": "Input negatif op-amp dianggap ground." },
  { "en": "Kapan 'virtual ground' terjadi?", "id": "Pada konfigurasi inverting amplifier dengan feedback." },
  { "en": "Apa itu 'summing amplifier'?", "id": "Rangkaian op-amp untuk menjumlahkan beberapa tegangan." },
  { "en": "Apa itu 'difference amplifier'?", "id": "Rangkaian op-amp untuk mencari selisih tegangan." },
  { "en": "Apa itu 'instrumentation amplifier'?", "id": "Penguat diferensial presisi dengan gain tinggi." },
  { "en": "Apa itu 'transresistance amplifier'?", "id": "Mengubah sinyal input arus menjadi tegangan." },
  { "en": "Apa itu 'transconductance amplifier'?", "id": "Mengubah sinyal input tegangan menjadi arus." },
  { "en": "Apa itu 'ideal transformer' (trafo ideal)?", "id": "Trafo tanpa kerugian daya sama sekali." },
  { "en": "Fungsi trafo dalam rangkaian DC?", "id": "Tidak berfungsi, hanya sebagai induktor." },
  { "en": "Apa itu 'DC offset'?", "id": "Komponen DC yang ada pada sinyal AC." },
  { "en": "Apa itu 'steady state' dalam rangkaian DC?", "id": "Kondisi setelah semua transien menghilang." },
  { "en": "Kapan rangkaian DC mencapai 'steady state'?", "id": "Setelah waktu yang sangat lama." },
  { "en": "Kapasitor pada 'DC steady state' menjadi apa?", "id": "Menjadi rangkaian terbuka (open circuit)." },
  { "en": "Induktor pada 'DC steady state' menjadi apa?", "id": "Menjadi hubung singkat (short circuit)." },
  { "en": "Apa itu 'time constant'?", "id": "Ukuran kecepatan respons rangkaian RC/RL." },
  { "en": "Apa itu 'DC analysis'?", "id": "Analisis rangkaian hanya pada komponen DC-nya." },
  { "en": "Apa itu 'superconductor' (superkonduktor)?", "id": "Bahan dengan hambatan nol di suhu rendah." },
  { "en": "Apa itu 'critical temperature'?", "id": "Suhu di mana bahan jadi superkonduktor." },
  { "en": "Apa itu 'Meissner effect'?", "id": "Efek penolakan medan magnet superkonduktor." },
  { "en": "Bahaya utama listrik DC tegangan tinggi?", "id": "Menyebabkan kontraksi otot terus menerus." },
  { "en": "Apa itu 'arcing'?", "id": "Loncatan bunga api listrik melalui udara." },
  { "en": "Apa itu 'contact resistance'?", "id": "Hambatan yang muncul pada titik kontak." },
  { "en": "Mengapa kontak saklar bisa aus?", "id": "Karena 'arcing' saat membuka dan menutup." },
  { "en": "Apa itu 'pull-up resistor'?", "id": "Resistor untuk memastikan state logika 'high'." },
  { "en": "Apa itu 'pull-down resistor'?", "id": "Resistor untuk memastikan state logika 'low'." },
  { "en": "Di mana 'pull-up resistor' digunakan?", "id": "Pada jalur input mikrokontroler dan I2C." },
  { "en": "Apa itu 'sneak path' dalam rangkaian?", "id": "Jalur arus yang tidak diinginkan." },
  { "en": "Apa itu 'isolation transformer'?", "id": "Trafo untuk mengisolasi rangkaian dari ground." },
  { "en": "Apa itu 'optocoupler' atau 'opto-isolator'?", "id": "Komponen isolasi menggunakan cahaya." },
  { "en": "Keuntungan 'optocoupler'?", "id": "Memberikan isolasi listrik yang sangat baik." },
  { "en": "Apa itu 'solid-state relay' (SSR)?", "id": "Relai elektronik tanpa bagian bergerak." },
  { "en": "Apa itu 'electromechanical relay'?", "id": "Relai yang menggunakan saklar mekanis." },
  { "en": "Apa itu 'flyback diode'?", "id": "Dioda untuk melindungi dari lonjakan tegangan induktif." },
  { "en": "Di mana 'flyback diode' dipasang?", "id": "Secara paralel terbalik dengan beban induktif." },
  { "en": "Apa itu 'Circuit Breaker'?", "id": "Saklar proteksi otomatis terhadap arus berlebih." },
  { "en": "Perbedaan 'fuse' dan 'circuit breaker'?", "id": "Circuit breaker bisa di-reset kembali." },
  { "en": "Apa itu 'inrush current'?", "id": "Arus sesaat yang sangat tinggi saat dinyalakan." },
  { "en": "Apa itu 'zener diode'?", "id": "Dioda untuk regulasi atau pembatas tegangan." },
  { "en": "Apa itu 'breakdown voltage'?", "id": "Tegangan di mana dioda zener mulai konduksi." },
  { "en": "Bagaimana cara kerja regulator zener?", "id": "Menjaga tegangan tetap konstan di beban." },
  { "en": "Apa itu 'load regulation'?", "id": "Kemampuan menjaga tegangan output saat beban berubah." },
  { "en": "Apa itu 'line regulation'?", "id": "Kemampuan menjaga output saat input berubah." },
  { "en": "Apa itu 'ripple voltage'?", "id": "Sisa tegangan AC kecil pada output DC." },
  { "en": "Fungsi kapasitor filter pada power supply?", "id": "Untuk memperkecil atau menghilangkan tegangan ripple." },
  { "en": "Apa itu 'full-wave rectifier'?", "id": "Penyearah yang menggunakan kedua siklus AC." },
  { "en": "Apa itu 'half-wave rectifier'?", "id": "Penyearah yang hanya menggunakan satu siklus AC." },
  { "en": "Mana yang lebih efisien, 'full-wave' atau 'half-wave'?", "id": "Penyearah gelombang penuh (full-wave) lebih efisien." },
  { "en": "Apa itu 'bridge rectifier'?", "id": "Penyearah gelombang penuh menggunakan empat dioda." },
  { "en": "Apa itu 'chassis ground' vs 'earth ground'?", "id": "Chassis ke bodi, earth ke tanah." },
  { "en": "Mengapa multimeter butuh baterai untuk ukur Ohm?", "id": "Karena perlu sumber daya untuk mengukur." },
  { "en": "Apa itu 'auto-ranging' pada multimeter?", "id": "Otomatis memilih jangkauan ukur yang tepat." },
  { "en": "Apa itu 'true RMS' multimeter?", "id": "Mengukur nilai RMS akurat untuk sinyal non-sinusoidal." },
  { "en": "Apa itu 'ghost voltage'?", "id": "Tegangan terbaca meski tidak ada koneksi langsung." },
  { "en": "Bagaimana cara menghindari 'ghost voltage'?", "id": "Gunakan multimeter dengan impedansi rendah." },
  { "en": "Apa itu 'burden voltage' pada ampermeter?", "id": "Tegangan jatuh yang disebabkan oleh ampermeter." },
  { "en": "Apa itu '4-20 mA current loop'?", "id": "Standar sinyal industri untuk transmisi analog." },
  { "en": "Keuntungan 'current loop' 4-20 mA?", "id": "Tidak terpengaruh oleh resistansi kabel." },
  { "en": "Mengapa mulai dari 4 mA, bukan 0?", "id": "Untuk membedakan sinyal nol dengan kabel putus." },
  { "en": "Apa itu 'passivity' dalam rangkaian?", "id": "Sifat elemen yang tidak bisa menghasilkan daya." },
  { "en": "Apa itu 'activity' dalam rangkaian?", "id": "Sifat elemen yang bisa menghasilkan daya." },
  { "en": "Apa itu 'Principle of Superposition'?", "id": "Teorema untuk menganalisis rangkaian linier." },
  { "en": "Syarat utama menggunakan Teorema Superposisi?", "id": "Rangkaian harus bersifat linier." },
  { "en": "Apa itu 'homogeneity' dalam superposisi?", "id": "Respon sebanding dengan eksitasi (input)." },
  { "en": "Apa itu 'additivity' dalam superposisi?", "id": "Respon total adalah jumlah respon individu." },
  { "en": "Bagaimana cara menganalisis rangkaian dengan sumber dependen?", "id": "Tidak bisa dimatikan saat pakai superposisi." },
  { "en": "Apa itu 'voltage clamp'?", "id": "Sirkuit yang membatasi tegangan pada level tertentu." },
  { "en": "Apa itu 'current clamp' (alat)?", "id": "Probe untuk mengukur arus tanpa memutus sirkuit." },
  { "en": "Apa itu 'voltage doubler'?", "id": "Sirkuit penyearah yang melipatgandakan tegangan DC." },
  { "en": "Apa itu 'charge pump'?", "id": "Sirkuit untuk menaikkan tegangan DC tanpa induktor." },
  { "en": "Apa itu 'voltage inverter'?", "id": "Sirkuit untuk menghasilkan tegangan negatif." },
  { "en": "Baterai seri, kapasitas (Ah) bagaimana?", "id": "Kapasitasnya tetap sama dengan satu baterai." },
  { "en": "Baterai paralel, kapasitas (Ah) bagaimana?", "id": "Kapasitas totalnya adalah jumlah semua baterai." },
  { "en": "Apa itu 'shelf life' baterai?", "id": "Lama waktu simpan sebelum baterai rusak." },
  { "en": "Apa itu 'memory effect' pada baterai?", "id": "Efek pada baterai NiCd yang mengurangi kapasitas." },
  { "en": "Jenis baterai apa yang punya 'memory effect'?", "id": "Baterai jenis NiCd (Nickel-Cadmium)." },
  { "en": "Apa itu 'lithium-ion' (Li-ion) battery?", "id": "Jenis baterai isi ulang yang populer." },
  { "en": "Keuntungan baterai Li-ion?", "id": "Kepadatan energi tinggi, tidak ada memory effect." },
  { "en": "Apa itu 'lithium-polymer' (LiPo) battery?", "id": "Varian dari baterai Li-ion." },
  { "en": "Keuntungan baterai LiPo?", "id": "Bentuk fleksibel, bobot lebih ringan." },
  { "en": "Apa itu 'state of charge' (SoC)?", "id": "Tingkat persentase isi daya baterai." },
  { "en": "Apa itu 'depth of discharge' (DoD)?", "id": "Tingkat persentase pengosongan daya baterai." },
  { "en": "Apa itu 'c-rate' pada baterai?", "id": "Ukuran kecepatan pengisian atau pengosongan." },
  { "en": "Arti 1C rate?", "id": "Mengisi/mengosongkan baterai penuh dalam satu jam." },
  { "en": "Apa itu 'thermal runaway'?", "id": "Kondisi baterai panas berlebih tak terkendali." },
  { "en": "Penyebab 'thermal runaway'?", "id": "Hubung singkat internal, pengisian berlebih." },
  { "en": "Apa itu 'terminal block'?", "id": "Komponen untuk menghubungkan kabel dengan aman." },
  { "en": "Apa itu 'bus bar'?", "id": "Konduktor untuk distribusi daya ke banyak titik." },
  { "en": "Apa itu 'wire gauge' (AWG)?", "id": "Standar ukuran diameter kawat." },
  { "en": "Nilai AWG kecil, kawatnya bagaimana?", "id": "Diameter kawatnya lebih besar (tebal)." },
  { "en": "Nilai AWG besar, kawatnya bagaimana?", "id": "Diameter kawatnya lebih kecil (tipis)." },
  { "en": "Apa itu 'skin effect'?", "id": "Efek arus AC mengalir di permukaan konduktor." },
  { "en": "Apakah 'skin effect' terjadi pada DC?", "id": "Tidak, skin effect hanya terjadi pada AC." },
  { "en": "Apa itu 'Lenz's Law'?", "id": "Hukum tentang arah arus induksi." },
  { "en": "Apa itu 'Faraday's Law of Induction'?", "id": "Hukum tentang GGL induksi akibat perubahan fluks." },
  { "en": "Apa itu 'galvanic isolation'?", "id": "Mengisolasi dua bagian rangkaian secara listrik." },
  { "en": "Tujuan 'galvanic isolation'?", "id": "Keamanan dan mengurangi noise." },
  { "en": "Apa itu 'ferrite bead'?", "id": "Komponen untuk menekan noise frekuensi tinggi." },
  { "en": "Bagaimana 'ferrite bead' bekerja pada DC?", "id": "Tidak berpengaruh, hanya seperti kawat biasa." },
  { "en": "Apa itu 'decoupling capacitor'?", "id": "Kapasitor untuk menstabilkan tegangan catu daya." },
  { "en": "Di mana 'decoupling capacitor' diletakkan?", "id": "Sangat dekat dengan pin catu daya IC." },
  { "en": "Apa itu 'bypass capacitor'?", "id": "Seringkali sama dengan decoupling capacitor." },
  { "en": "Apa itu 'bulk capacitor'?", "id": "Kapasitor besar untuk menyimpan energi cadangan." },
  { "en": "Apa itu 'dark current'?", "id": "Arus kecil yang mengalir tanpa cahaya." },
  { "en": "Apa itu 'leakage current'?", "id": "Arus kecil yang bocor melalui isolator." },
  { "en": "Hambatan isolator ideal berapa?", "id": "Hambatannya tak terhingga, tidak ada bocor." },
  { "en": "Hambatan konduktor ideal berapa?", "id": "Hambatannya nol, tidak ada tegangan jatuh." },
  { "en": "Apa itu 'series regulator'?", "id": "Regulator tegangan dengan elemen seri." },
  { "en": "Apa itu 'shunt regulator'?", "id": "Regulator tegangan dengan elemen paralel." },
  { "en": "Contoh 'shunt regulator'?", "id": "Regulator menggunakan dioda zener." },
  { "en": "Apa itu 'LDO (Low-Dropout) regulator'?", "id": "Regulator yang bisa bekerja dengan beda tegangan kecil." },
  { "en": "Apa itu 'dropout voltage'?", "id": "Selisih tegangan input-output minimal." },
  { "en": "Apa itu 'quiescent current'?", "id": "Arus yang dikonsumsi regulator itu sendiri." },
  { "en": "Apa itu 'power supply rejection ratio' (PSRR)?", "id": "Kemampuan regulator menolak ripple dari input." },
  { "en": "Apa itu 'datasheet'?", "id": "Dokumen spesifikasi teknis sebuah komponen." },
  { "en": "Mengapa 'datasheet' penting?", "id": "Berisi informasi batas operasi dan karakteristik." },
  { "en": "Apa itu 'absolute maximum ratings'?", "id": "Batas absolut yang tidak boleh dilampaui." },
  { "en": "Apa itu 'recommended operating conditions'?", "id": "Kondisi operasi yang direkomendasikan pabrikan." },
  { "en": "Apa itu 'derating'?", "id": "Mengoperasikan komponen di bawah rating maksimumnya." },
  { "en": "Mengapa perlu melakukan 'derating'?", "id": "Untuk meningkatkan keandalan dan umur komponen." },
  { "en": "Apa itu 'Mean Time Between Failures' (MTBF)?", "id": "Waktu rata-rata antar kegagalan komponen." },
  { "en": "Apa itu 'infant mortality' pada komponen?", "id": "Tingkat kegagalan tinggi di awal masa pakai." },
  { "en": "Apa itu 'wear-out' pada komponen?", "id": "Tingkat kegagalan naik di akhir masa pakai." },
  { "en": "Apa itu 'bathtub curve'?", "id": "Kurva yang menggambarkan tingkat kegagalan komponen." },
  { "en": "Apa itu 'Electrostatic Discharge' (ESD)?", "id": "Pelepasan muatan statis yang merusak komponen." },
  { "en": "Bagaimana cara mencegah kerusakan akibat ESD?", "id": "Gunakan gelang anti-statis, alas kerja khusus." },
  { "en": "Apa itu 'latching' pada rangkaian?", "id": "Kondisi rangkaian terkunci pada satu state." },
  { "en": "Apa itu 'crowbar' pada power supply?", "id": "Sirkuit proteksi yang menghubung singkat output." },
  { "en": "Apa itu 'foldback current limiting'?", "id": "Proteksi arus yang mengurangi tegangan dan arus." },
  { "en": "Apa itu 'hiccup mode'?", "id": "Mode proteksi dengan mencoba restart berulang kali." },
  { "en": "Apa itu 'bleeder resistor'?", "id": "Resistor yang aman membuang muatan kapasitor." },
  { "en": "Apa itu 'varistor' atau 'MOV'?", "id": "Komponen pelindung dari lonjakan tegangan." },
  { "en": "Bagaimana cara kerja 'varistor'?", "id": "Hambatannya turun drastis saat tegangan tinggi." },
  { "en": "Apa itu dioda 'TVS (Transient Voltage Suppressor)'?", "id": "Dioda untuk proteksi tegangan berlebih sangat cepat." },
  { "en": "Apa itu 'polyswitch' atau sekering reset?", "id": "Sekering yang pulih setelah dingin kembali." },
  { "en": "Apa prinsip dasar Hukum Arus Kirchhoff (KCL)?", "id": "Prinsip kekekalan muatan listrik." },
  { "en": "Apa prinsip dasar Hukum Tegangan Kirchhoff (KVL)?", "id": "Prinsip kekekalan energi." },
  { "en": "Apa yang terjadi jika resistor seri terbuka?", "id": "Seluruh arus rangkaian menjadi nol." },
  { "en": "Apa yang terjadi jika resistor paralel terbuka?", "id": "Hambatan total rangkaian akan meningkat." },
  { "en": "Apa yang terjadi jika resistor seri terhubung singkat?", "id": "Hambatan total rangkaian akan menurun." },
  { "en": "Apa yang terjadi jika resistor paralel terhubung singkat?", "id": "Hambatan totalnya menjadi mendekati nol." },
  { "en": "Apa tujuan 'breadboarding' sebuah rangkaian?", "id": "Menguji desain rangkaian sebelum dibuat PCB." },
  { "en": "Apa kode warna untuk resistor nol-ohm?", "id": "Satu gelang hitam di bagian tengah." },
  { "en": "Apa itu 'jumper' atau resistor nol-ohm?", "id": "Komponen untuk menghubungkan dua titik." },
  { "en": "Apa itu 'titik uji' (test point) di PCB?", "id": "Titik untuk memudahkan koneksi probe ukur." },
  { "en": "Apa itu 'potting' atau 'enkapsulasi'?", "id": "Menyegel rangkaian dalam senyawa pelindung." },
  { "en": "Mengapa rangkaian di-'potting'?", "id": "Melindungi dari lembab, guncangan, dan dicuri." },
  { "en": "Apa itu 'conformal coating'?", "id": "Lapisan film tipis pelindung pada PCB." },
  { "en": "Apa itu 'schematic capture'?", "id": "Proses menggambar diagram sebuah rangkaian." },
  { "en": "Apa itu 'PCB layout'?", "id": "Proses merancang fisik papan sirkuit." },
  { "en": "Apa itu 'trace' pada PCB?", "id": "Jalur tembaga yang berfungsi sebagai kabel." },
  { "en": "Apa itu 'via' pada PCB?", "id": "Lubang berlapis yang menghubungkan lapisan berbeda." },
  { "en": "Apa itu 'ground plane' di PCB?", "id": "Area tembaga besar untuk koneksi ground." },
  { "en": "Mengapa menggunakan 'ground plane'?", "id": "Mengurangi noise dan memberi referensi stabil." },
  { "en": "Apa itu 'power plane' di PCB?", "id": "Area tembaga besar untuk catu daya." },
  { "en": "Apa itu Teorema Superposisi?", "id": "Teorema untuk menganalisis rangkaian linier." },
  { "en": "Bagaimana representasi sumber dependen?", "id": "Biasanya dengan simbol berbentuk wajik." },
  { "en": "Apa itu 'VCVS (Sumber Tegangan Terkendali Tegangan)'?", "id": "Sumber tegangan dikontrol oleh tegangan lain." },
  { "en": "Apa itu 'CCCS (Sumber Arus Terkendali Arus)'?", "id": "Sumber arus dikontrol oleh arus lain." },
  { "en": "Apa itu 'VCCS (Sumber Arus Terkendali Tegangan)'?", "id": "Sumber arus dikontrol oleh tegangan lain." },
  { "en": "Apa itu 'CCVS (Sumber Tegangan Terkendali Arus)'?", "id": "Sumber tegangan dikontrol oleh arus lain." },
  { "en": "Apakah Thevenin bisa untuk sumber dependen?", "id": "Bisa, tapi metode mencari Rth berbeda." },
  { "en": "Cara mencari Rth dengan sumber dependen?", "id": "Gunakan sumber uji dan lakukan pengukuran." },
  { "en": "Apa itu 'sumber uji'?", "id": "Sumber eksternal 1V atau 1A." },
  { "en": "Apa arti dari 'hambatan negatif'?", "id": "Elemen tersebut sedang menyuplai daya." },
  { "en": "Apa itu pemanasan 'resistif' atau 'Joule'?", "id": "Panas yang timbul akibat arus di hambatan." },
  { "en": "Apa rumus pemanasan 'Joule'?", "id": "Daya sama dengan arus kuadrat kali hambatan." },
  { "en": "Apa itu 'loading effect' dari voltmeter?", "id": "Menarik arus, sedikit mengubah rangkaian." },
  { "en": "Bagaimana cara meminimalkan 'loading effect'?", "id": "Gunakan meter dengan resistansi internal tinggi." },
  { "en": "Berapa efisiensi transfer daya maksimum?", "id": "Efisiensinya hanya sebesar 50%." },
  { "en": "Kapan transfer daya maksimum tidak diinginkan?", "id": "Saat efisiensi tinggi lebih penting." },
  { "en": "Apa itu 'impedance matching'?", "id": "Mencocokkan impedansi sumber dan beban." },
  { "en": "Apakah 'impedance matching' berlaku di DC?", "id": "Ya, disebut 'resistance matching'." },
  { "en": "Apa itu 'jembatan setimbang'?", "id": "Jembatan Wheatstone dengan arus meter nol." },
  { "en": "Apa itu 'strain gauge'?", "id": "Sensor yang hambatannya berubah karena gaya." },
  { "en": "Bagaimana 'strain gauge' biasa digunakan?", "id": "Sebagai salah satu lengan jembatan Wheatstone." },
  { "en": "Apa itu 'fotodioda' (photodiode)?", "id": "Dioda yang mengubah cahaya menjadi arus." },
  { "en": "Apa itu mode 'fotokonduktif'?", "id": "Mengoperasikan fotodioda dengan bias mundur." },
  { "en": "Apa itu mode 'fotovoltaik'?", "id": "Mengoperasikan fotodioda tanpa bias." },
  { "en": "Apa itu 'sel surya'?", "id": "Fotodioda besar untuk menghasilkan daya." },
  { "en": "Apa itu 'dark resistance'?", "id": "Hambatan fotoresistor saat dalam gelap." },
  { "en": "Apa itu kurva 'I-V'?", "id": "Grafik plot arus terhadap tegangan." },
  { "en": "Bagaimana bentuk kurva 'I-V' resistor?", "id": "Garis lurus yang melewati titik nol." },
  { "en": "Apa itu 'titik operasi' atau 'Q-point'?", "id": "Titik bias DC dari sebuah rangkaian." },
  { "en": "Apa itu 'biasing'?", "id": "Mengatur kondisi operasi DC sebuah komponen." },
  { "en": "Mengapa 'biasing' penting untuk transistor?", "id": "Agar beroperasi di wilayah yang diinginkan." },
  { "en": "Apa itu 'garis beban' (load line)?", "id": "Garis pada kurva I-V merepresentasikan beban." },
  { "en": "Apa perpotongan garis beban & kurva I-V?", "id": "Merupakan titik operasi (Q-point)." },
  { "en": "Apa itu semikonduktor?", "id": "Bahan di antara konduktor dan isolator." },
  { "en": "Apa itu 'doping' pada semikonduktor?", "id": "Menambah ketidakmurnian untuk mengubah sifat listrik." },
  { "en": "Apa itu semikonduktor tipe-n?", "id": "Doping yang menyediakan elektron bebas." },
  { "en": "Apa itu semikonduktor tipe-p?", "id": "Doping yang menciptakan 'lubang' (hole)." },
  { "en": "Apa itu sambungan 'p-n'?", "id": "Antarmuka antara bahan tipe-p dan tipe-n." },
  { "en": "Apa itu 'daerah deplesi'?", "id": "Daerah isolasi pada sambungan p-n." },
  { "en": "Apa itu 'bias maju' pada dioda?", "id": "Memberi tegangan agar arus bisa mengalir." },
  { "en": "Apa itu 'bias mundur' pada dioda?", "id": "Memberi tegangan untuk memblokir arus." },
  { "en": "Berapa 'tegangan jatuh maju' dioda silikon?", "id": "Sekitar 0.7 Volt." },
  { "en": "Apa itu 'breakdown' mundur?", "id": "Saat dioda bias mundur mulai menghantar." },
  { "en": "Apa itu 'avalanching'?", "id": "Salah satu mekanisme 'breakdown' mundur." },
  { "en": "Apa itu 'termokopel' (thermocouple)?", "id": "Sensor penghasil tegangan berdasarkan suhu." },
  { "en": "Apa itu 'Efek Seebeck'?", "id": "Prinsip dasar cara kerja termokopel." },
  { "en": "Apa itu 'Efek Peltier'?", "id": "Menciptakan perbedaan suhu menggunakan listrik." },
  { "en": "Apa itu 'pendingin termoelektrik' (TEC)?", "id": "Alat yang menggunakan Efek Peltier." },
  { "en": "Untuk apa superposisi digunakan?", "id": "Mencari kontribusi dari setiap sumber." },
  { "en": "Untuk apa transformasi sumber digunakan?", "id": "Menyederhanakan rangkaian dengan mengubah tipe sumber." },
  { "en": "Apa itu rangkaian planar?", "id": "Rangkaian yang bisa digambar tanpa persilangan." },
  { "en": "Apakah analisis mesh berlaku untuk non-planar?", "id": "Tidak, analisis mesh hanya untuk planar." },
  { "en": "Apakah analisis node berlaku untuk non-planar?", "id": "Ya, analisis node berlaku untuk semua." },
  { "en": "Apa itu 'hambatan jenis'?", "id": "Nama lain dari resistivitas (ρ)." },
  { "en": "Apa itu 'konduktansi' (G)?", "id": "Kebalikan dari hambatan (1/R)." },
  { "en": "Bagaimana cara menjumlahkan konduktansi paralel?", "id": "Jumlahkan saja semuanya (G_total = G1 + G2)." },
  { "en": "Bagaimana cara menjumlahkan konduktansi seri?", "id": "Jumlahkan kebalikannya (1/G_total = 1/G1 + 1/G2)." },
  { "en": "Untuk apa Teorema Millman digunakan?", "id": "Mencari tegangan pada cabang-cabang paralel." },
  { "en": "Apa itu 'dualitas' dalam teori rangkaian?", "id": "Korespondensi antara pasangan konsep." },
  { "en": "Apa dual dari sumber tegangan?", "id": "Sumber arus adalah dualnya." },
  { "en": "Apa dual dari kapasitor?", "id": "Induktor adalah dualnya." },
  { "en": "Apa itu 'graf' dalam teori rangkaian?", "id": "Representasi koneksi-koneksi sebuah rangkaian." },
  { "en": "Apa itu 'pohon' (tree) dari sebuah graf?", "id": "Sub-graf yang menghubungkan semua node tanpa loop." },
  { "en": "Apa itu 'cut set'?", "id": "Satu set cabang yang membagi graf." },
  { "en": "Apa itu 'tie set'?", "id": "Satu set cabang yang membentuk loop." },
  { "en": "Apa itu 'Lockout/Tagout' (LOTO)?", "id": "Prosedur keamanan untuk mematikan mesin." },
  { "en": "Mengapa 'LOTO' penting?", "id": "Mencegah mesin menyala saat perbaikan." },
  { "en": "Apa langkah pertama dalam troubleshooting?", "id": "Inspeksi visual untuk kerusakan yang jelas." },
  { "en": "Apa itu 'penelusuran sinyal'?", "id": "Mengikuti jalur sinyal untuk mencari kesalahan." },
  { "en": "Apa itu metode troubleshooting 'setengah-setengah'?", "id": "Memeriksa titik di tengah-tengah rangkaian." },
  { "en": "Apa itu 'rangkaian RC' seri?", "id": "Rangkaian terdiri dari resistor dan kapasitor." },
  { "en": "Apa itu 'rangkaian RL' seri?", "id": "Rangkaian terdiri dari resistor dan induktor." },
  { "en": "Apa itu 'konstanta waktu' (time constant) RC?", "id": "Nilainya sama dengan R dikali C." },
  { "en": "Apa itu 'konstanta waktu' (time constant) RL?", "id": "Nilainya sama dengan L dibagi R." },
  { "en": "Apa arti fisis dari konstanta waktu?", "id": "Waktu untuk mencapai 63.2% nilai akhir." },
  { "en": "Kapan kapasitor dianggap terisi penuh?", "id": "Setelah lima kali konstanta waktu (5τ)." },
  { "en": "Saat saklar baru ditutup, kapasitor bersifat apa?", "id": "Seperti hubung singkat (short circuit)." },
  { "en": "Setelah waktu sangat lama, kapasitor bersifat apa?", "id": "Seperti rangkaian terbuka (open circuit)." },
  { "en": "Saat saklar baru ditutup, induktor bersifat apa?", "id": "Seperti rangkaian terbuka (open circuit)." },
  { "en": "Setelah waktu sangat lama, induktor bersifat apa?", "id": "Seperti hubung singkat (short circuit)." },
  { "en": "Apa itu 'respons transient'?", "id": "Perilaku rangkaian sesaat setelah ada perubahan." },
  { "en": "Apa itu 'respons steady-state'?", "id": "Perilaku rangkaian setelah waktu yang lama." },
  { "en": "Apa itu pengisian kapasitor (charging)?", "id": "Proses menyimpan muatan listrik di kapasitor." },
  { "en": "Apa itu pengosongan kapasitor (discharging)?", "id": "Proses melepaskan muatan dari kapasitor." },
  { "en": "Tegangan kapasitor bisa berubah instan?", "id": "Tidak, tegangan kapasitor tidak bisa berubah instan." },
  { "en": "Arus induktor bisa berubah instan?", "id": "Tidak, arus induktor tidak bisa berubah instan." },
  { "en": "Apa itu 'rangkaian orde pertama'?", "id": "Rangkaian yang punya satu elemen penyimpan energi." },
  { "en": "Contoh rangkaian orde pertama?", "id": "Rangkaian RC dan RL seri." },
  { "en": "Apa itu 'rangkaian orde kedua'?", "id": "Rangkaian yang punya dua elemen penyimpan energi." },
  { "en": "Contoh rangkaian orde kedua?", "id": "Rangkaian RLC seri atau paralel." },
  { "en": "Apa itu 'natural response'?", "id": "Respon rangkaian tanpa adanya sumber eksternal." },
  { "en": "Apa itu 'forced response'?", "id": "Respon rangkaian akibat adanya sumber eksternal." },
  { "en": "Respon total rangkaian adalah?", "id": "Jumlah dari natural response dan forced response." },
  { "en": "Apa itu 'source-free RC circuit'?", "id": "Rangkaian RC yang muatannya meluruh sendiri." },
  { "en": "Apa itu 'op-amp' (operational amplifier)?", "id": "Penguat diferensial dengan gain sangat tinggi." },
  { "en": "Apa itu 'golden rules' op-amp ideal?", "id": "Arus input nol, beda tegangan input nol." },
  { "en": "Apa itu konfigurasi 'inverting amplifier'?", "id": "Outputnya berlawanan fasa dengan input." },
  { "en": "Apa itu konfigurasi 'non-inverting amplifier'?", "id": "Outputnya sefasa dengan inputnya." },
  { "en": "Apa itu 'tegangan saturasi' op-amp?", "id": "Tegangan output maksimum mendekati tegangan catu." },
  { "en": "Apa itu 'virtual short' pada op-amp?", "id": "Tegangan input + dan - dianggap sama." },
  { "en": "Apa itu 'common mode' sinyal?", "id": "Sinyal yang sama pada kedua input op-amp." },
  { "en": "Apa itu 'differential mode' sinyal?", "id": "Perbedaan sinyal antara kedua input op-amp." },
  { "en": "Apa itu 'CMRR (Common-Mode Rejection Ratio)'?", "id": "Kemampuan op-amp menolak sinyal common-mode." },
  { "en": "Nilai CMRR yang baik bagaimana?", "id": "Nilainya sebesar mungkin (dalam dB)." },
  { "en": "Apa itu 'slew rate' op-amp?", "id": "Kecepatan perubahan tegangan output maksimum." },
  { "en": "Apa itu 'integrator' op-amp?", "id": "Rangkaian op-amp yang mengintegralkan sinyal input." },
  { "en": "Apa itu 'differentiator' op-amp?", "id": "Rangkaian op-amp yang mendiferensialkan sinyal input." },
  { "en": "Apa itu komparator (comparator)?", "id": "Rangkaian yang membandingkan dua tegangan input." },
  { "en": "Output dari komparator apa?", "id": "Logika tinggi atau logika rendah." },
  { "en": "Bahaya utama bekerja dengan listrik?", "id": "Sengatan listrik (electric shock) dan kebakaran." },
  { "en": "Mengapa air dan listrik berbahaya?", "id": "Air menurunkan resistansi tubuh manusia." },
  { "en": "Apa fungsi sarung tangan karet?", "id": "Sebagai isolator untuk melindungi dari sengatan." },
  { "en": "Apa itu 'grounding' atau pembumian?", "id": "Menghubungkan perangkat ke bumi untuk keamanan." },
  { "en": "Mengapa casing logam perangkat di-'grounding'?", "id": "Agar arus bocor langsung ke tanah." },
  { "en": "Aturan satu tangan saat bekerja?", "id": "Mengurangi risiko arus melewati jantung." },
  { "en": "Apa itu 'GFCI (Ground Fault Circuit Interrupter)'?", "id": "Proteksi yang mendeteksi arus bocor ke tanah." },
  { "en": "Di mana GFCI biasa dipasang?", "id": "Di area basah seperti kamar mandi, dapur." },
  { "en": "Apa itu 'AFCI (Arc-Fault Circuit Interrupter)'?", "id": "Proteksi yang mendeteksi percikan api (arc)." },
  { "en": "Apa itu resistor 'film karbon'?", "id": "Resistor dibuat dari lapisan tipis karbon." },
  { "en": "Apa itu resistor 'film logam'?", "id": "Resistor dibuat dari lapisan tipis logam." },
  { "en": "Mana yang lebih presisi, film karbon atau logam?", "id": "Resistor film logam umumnya lebih presisi." },
  { "en": "Apa itu resistor 'wirewound'?", "id": "Resistor dibuat dari lilitan kawat." },
  { "en": "Kelebihan resistor 'wirewound'?", "id": "Rating daya tinggi dan sangat presisi." },
  { "en": "Apa itu 'noise' pada resistor?", "id": "Fluktuasi tegangan acak yang tidak diinginkan." },
  { "en": "Apa itu 'thermal noise' (Johnson-Nyquist noise)?", "id": "Noise yang disebabkan oleh agitasi termal elektron." },
  { "en": "Apa itu 'shot noise'?", "id": "Noise akibat sifat diskrit dari muatan listrik." },
  { "en": "Apa itu 'flicker noise' (1/f noise)?", "id": "Noise frekuensi rendah yang ada di banyak komponen." },
  { "en": "Apa itu 'signal-to-noise ratio' (SNR)?", "id": "Rasio antara daya sinyal dan daya noise." },
  { "en": "Nilai SNR yang baik bagaimana?", "id": "Nilainya setinggi mungkin (dalam dB)." },
  { "en": "Apa itu kapasitor 'keramik'?", "id": "Kapasitor menggunakan bahan dielektrik keramik." },
  { "en": "Apa itu kapasitor 'elektrolit'?", "id": "Kapasitor terpolarisasi dengan kapasitansi tinggi." },
  { "en": "Apa artinya kapasitor 'terpolarisasi'?", "id": "Punya kutub positif dan negatif." },
  { "en": "Apa yang terjadi jika kapasitor elektrolit terbalik?", "id": "Bisa meledak atau rusak parah." },
  { "en": "Apa itu kapasitor 'tantalum'?", "id": "Jenis kapasitor elektrolit dengan performa baik." },
  { "en": "Apa itu kapasitor 'film'?", "id": "Kapasitor menggunakan film plastik sebagai dielektrik." },
  { "en": "Apa itu 'dielektrik'?", "id": "Bahan isolator di antara pelat kapasitor." },
  { "en": "Apa fungsi dielektrik?", "id": "Meningkatkan kapasitansi dan kekuatan tegangan." },
  { "en": "Apa itu 'dielectric constant' (konstanta dielektrik)?", "id": "Ukuran kemampuan bahan menyimpan energi." },
  { "en": "Apa itu 'dielectric strength'?", "id": "Tegangan maksimum per unit tebal dielektrik." },
  { "en": "Apa itu induktor 'inti udara' (air core)?", "id": "Induktor tanpa material inti magnetik." },
  { "en": "Apa itu induktor 'inti besi' (iron core)?", "id": "Induktor dengan inti dari material feromagnetik." },
  { "en": "Kelebihan induktor inti besi?", "id": "Memiliki nilai induktansi yang jauh lebih tinggi." },
  { "en": "Apa itu 'saturasi' pada inti magnetik?", "id": "Kondisi inti tidak bisa lagi menambah medan magnet." },
  { "en": "Apa itu 'reluktansi'?", "id": "Ukuran 'hambatan' terhadap fluks magnetik." },
  { "en": "Apa itu 'permeabilitas'?", "id": "Ukuran kemampuan bahan mendukung medan magnet." },
  { "en": "Bahan feromagnetik punya permeabilitas bagaimana?", "id": "Memiliki permeabilitas yang sangat tinggi." },
  { "en": "Apa itu 'histeresis'?", "id": "Ketinggalan fluks magnet saat medan dihilangkan." },
  { "en": "Apa itu 'arus eddy'?", "id": "Arus sirkulasi yang terinduksi di inti." },
  { "en": "Bagaimana cara mengurangi arus eddy?", "id": "Menggunakan inti berlapis-lapis (laminasi)." },
  { "en": "Apa itu 'toroid'?", "id": "Bentuk inti magnetik seperti donat." },
  { "en": "Kelebihan induktor toroid?", "id": "Medan magnetnya terkurung di dalam inti." },
  { "en": "Penyebab umum rangkaian gagal bekerja?", "id": "Koneksi longgar atau catu daya bermasalah." },
  { "en": "Bagaimana cara memeriksa catu daya?", "id": "Ukur tegangan outputnya dengan voltmeter." },
  { "en": "Tegangan terukur nol, artinya apa?", "id": "Kemungkinan ada hubung singkat atau sekering putus." },
  { "en": "Tegangan terukur lebih rendah, artinya apa?", "id": "Beban terlalu berat atau sumber lemah." },
  { "en": "Apa itu 'cold solder joint'?", "id": "Sambungan solder yang tidak menempel sempurna." },
  { "en": "Ciri 'cold solder joint'?", "id": "Terlihat kusam, retak, atau menggumpal." },
  { "en": "Apa itu 'solder bridge'?", "id": "Timah solder yang menghubungkan dua titik." },
  { "en": "Apa itu 'first-order circuit'?", "id": "Rangkaian dengan satu komponen penyimpan energi." },
  { "en": "Apa itu 'second-order circuit'?", "id": "Rangkaian dengan dua komponen penyimpan energi." },
  { "en": "Apa itu 'damping' pada rangkaian RLC?", "id": "Proses peredaman osilasi dalam rangkaian." },
  { "en": "Apa itu 'overdamped response'?", "id": "Respon lambat tanpa osilasi." },
  { "en": "Apa itu 'critically damped response'?", "id": "Respon tercepat tanpa adanya osilasi." },
  { "en": "Apa itu 'underdamped response'?", "id": "Respon yang berosilasi sebelum stabil." },
  { "en": "Apa itu 'natural frequency'?", "id": "Frekuensi osilasi alami rangkaian LC." },
  { "en": "Apa itu transistor 'BJT'?", "id": "Bipolar Junction Transistor." },
  { "en": "Apa tiga terminal BJT?", "id": "Emitor, Basis, dan Kolektor." },
  { "en": "Apa fungsi BJT dalam rangkaian DC?", "id": "Sebagai saklar elektronik atau penguat." },
  { "en": "Apa itu 'daerah saturasi' BJT?", "id": "Kondisi transistor ON sepenuhnya, seperti saklar tertutup." },
  { "en": "Apa itu 'daerah cut-off' BJT?", "id": "Kondisi transistor OFF, seperti saklar terbuka." },
  { "en": "Bagaimana cara menyalakan transistor BJT?", "id": "Berikan arus kecil pada terminal Basis." },
  { "en": "Apa itu 'penguatan arus DC' (Beta/hFE)?", "id": "Rasio antara arus kolektor dan arus basis." },
  { "en": "Apa itu transistor 'FET'?", "id": "Field-Effect Transistor." },
  { "en": "Apa tiga terminal FET?", "id": "Source, Gate, dan Drain." },
  { "en": "Apa kelebihan FET dibanding BJT?", "id": "Impedansi input sangat tinggi, dikontrol tegangan." },
  { "en": "Apa itu 'MOSFET'?", "id": "Metal-Oxide-Semiconductor FET." },
  { "en": "Mengapa MOSFET rentan terhadap ESD?", "id": "Lapisan oksidanya sangat tipis dan mudah rusak." },
  { "en": "Apa fungsi 'flywheel diode' pada beban motor?", "id": "Melindungi transistor dari tegangan induktif balik." },
  { "en": "Apa itu 'histeresis' pada komparator?", "id": "Mencegah output berosilasi di dekat ambang batas." },
  { "en": "Bagaimana cara membuat histeresis pada komparator?", "id": "Dengan menambahkan umpan balik positif (positive feedback)." },
  { "en": "Apa itu 'Schmitt trigger'?", "id": "Komparator dengan histeresis." },
  { "en": "Apa itu 'rangkaian penjumlah' (summing amplifier)?", "id": "Rangkaian Op-Amp yang menjumlahkan beberapa sinyal." },
  { "en": "Apa itu 'rangkaian pengurang' (difference amplifier)?", "id": "Rangkaian Op-Amp yang mencari selisih sinyal." },
  { "en": "Apa itu 'penguat instrumentasi'?", "id": "Penguat diferensial presisi dengan CMRR tinggi." },
  { "en": "Apa itu 'tegangan mode-bersama' (common-mode)?", "id": "Tegangan yang sama pada kedua input diferensial." },
  { "en": "Apa itu 'isolasi galvanik'?", "id": "Memisahkan dua bagian rangkaian tanpa koneksi listrik." },
  { "en": "Komponen apa yang digunakan untuk isolasi galvanik?", "id": "Transformator, optocoupler, atau kapasitor." },
  { "en": "Apa itu 'optocoupler'?", "id": "Menggunakan cahaya untuk mentransfer sinyal." },
  { "en": "Apa itu 'transformator isolasi'?", "id": "Trafo dengan lilitan primer dan sekunder terpisah." },
  { "en": "Apa itu 'keselamatan listrik' (electrical safety)?", "id": "Praktik untuk mencegah cedera akibat listrik." },
  { "en": "Apa itu 'isolasi ganda' (double insulation)?", "id": "Perangkat dengan dua lapis isolasi pelindung." },
  { "en": "Apa simbol untuk 'isolasi ganda'?", "id": "Dua kotak yang saling tumpang tindih." },
  { "en": "Mengapa perangkat 'isolasi ganda' tidak butuh ground?", "id": "Karena sudah sangat aman dari kebocoran arus." },
  { "en": "Apa itu 'kelas' keselamatan listrik?", "id": "Klasifikasi perangkat berdasarkan proteksi sengatan." },
  { "en": "Apa itu 'rating IP' (Ingress Protection)?", "id": "Tingkat proteksi terhadap debu dan air." },
  { "en": "Arti dari IP67?", "id": "Tahan debu total dan tahan air sementara." },
  { "en": "Apa itu 'percikan busur' (arc flash)?", "id": "Ledakan energi akibat hubung singkat di udara." },
  { "en": "Apa itu 'alat pelindung diri' (APD) listrik?", "id": "Sarung tangan, helm, pelindung wajah khusus." },
  { "en": "Apa itu 'hot stick'?", "id": "Tongkat isolasi untuk bekerja pada jaringan hidup." },
  { "en": "Apa itu 'lockout-tagout' (LOTO)?", "id": "Prosedur mengunci sumber energi saat perbaikan." },
  { "en": "Apa itu 'kapasitansi parasitik'?", "id": "Kapasitansi yang tidak diinginkan dalam rangkaian." },
  { "en": "Apa itu 'induktansi parasitik'?", "id": "Induktansi yang tidak diinginkan dalam rangkaian." },
  { "en": "Dampak dari kapasitansi parasitik?", "id": "Membatasi kecepatan rangkaian frekuensi tinggi." },
  { "en": "Apa itu 'breadboard' tanpa solder?", "id": "Papan untuk membuat prototipe rangkaian sementara." },
  { "en": "Apa itu 'protoboard' atau 'perfboard'?", "id": "Papan berlubang untuk membuat rangkaian permanen." },
  { "en": "Apa itu 'solder wick' atau 'desoldering braid'?", "id": "Pita tembaga untuk menyerap timah solder." },
  { "en": "Apa itu 'solder sucker'?", "id": "Alat penyedot timah solder cair." },
  { "en": "Apa itu 'reflow soldering'?", "id": "Proses solder untuk komponen SMD menggunakan oven." },
  { "en": "Apa itu 'wave soldering'?", "id": "Proses solder untuk komponen 'through-hole'." },
  { "en": "Apa itu komponen 'through-hole'?", "id": "Komponen dengan kaki yang menembus PCB." },
  { "en": "Apa itu komponen 'surface-mount' (SMD)?", "id": "Komponen yang dipasang di permukaan PCB." },
  { "en": "Apa itu 'resistansi kontak'?", "id": "Resistansi yang ada pada titik kontak saklar." },
  { "en": "Apa itu 'switch bounce'?", "id": "Efek saklar memantul saat ditutup." },
  { "en": "Bagaimana cara mengatasi 'switch bounce'?", "id": "Gunakan rangkaian 'debouncing' (misal RC atau SR latch)." },
  { "en": "Apa itu 'SPST (Single Pole, Single Throw)' switch?", "id": "Saklar ON/OFF paling sederhana." },
  { "en": "Apa itu 'SPDT (Single Pole, Double Throw)' switch?", "id": "Satu input, bisa memilih dua output." },
  { "en": "Apa itu 'DPDT (Double Pole, Double Throw)' switch?", "id": "Dua saklar SPDT yang digabung." },
  { "en": "Apa itu 'normally open' (NO) contact?", "id": "Kontak yang normalnya terbuka, tersambung saat aktif." },
  { "en": "Apa itu 'normally closed' (NC) contact?", "id": "Kontak yang normalnya tertutup, terputus saat aktif." },
  { "en": "Apa itu 'solid state drive' (SSD)?", "id": "Penyimpanan data tanpa bagian bergerak." },
  { "en": "Apa itu 'random access memory' (RAM)?", "id": "Memori untuk penyimpanan data sementara." },
  { "en": "Apa itu 'read-only memory' (ROM)?", "id": "Memori yang hanya bisa dibaca." },
  { "en": "Apa itu 'EEPROM'?", "id": "Electrically Erasable Programmable Read-Only Memory." },
  { "en": "Apa itu 'firmware'?", "id": "Perangkat lunak yang tertanam dalam hardware." },
  { "en": "Apa itu 'mikrokontroler'?", "id": "Komputer kecil dalam satu chip tunggal." },
  { "en": "Apa perbedaan mikroprosesor dan mikrokontroler?", "id": "Mikrokontroler punya RAM, ROM, I/O sendiri." },
  { "en": "Apa itu 'ADC (Analog-to-Digital Converter)'?", "id": "Mengubah sinyal analog menjadi data digital." },
  { "en": "Apa itu 'DAC (Digital-to-Analog Converter)'?", "id": "Mengubah data digital menjadi sinyal analog." },
  { "en": "Apa itu 'resolusi' ADC/DAC?", "id": "Jumlah bit yang digunakan (misal 8-bit, 10-bit)." },
  { "en": "Apa itu 'sampling rate'?", "id": "Seberapa sering sinyal analog diukur." },
  { "en": "Apa itu 'Teorema Nyquist-Shannon'?", "id": "Sampling rate harus dua kali frekuensi sinyal." },
  { "en": "Apa itu 'aliasing'?", "id": "Kesalahan akibat sampling rate terlalu rendah." },
  { "en": "Apa itu 'anti-aliasing filter'?", "id": "Filter untuk mencegah terjadinya aliasing." },
  { "en": "Apa itu 'filter low-pass'?", "id": "Melewatkan frekuensi rendah, memblokir frekuensi tinggi." },
  { "en": "Rangkaian RC bisa berfungsi sebagai filter apa?", "id": "Sebagai filter low-pass atau high-pass." },
  { "en": "Apa itu 'filter high-pass'?", "id": "Melewatkan frekuensi tinggi, memblokir frekuensi rendah." },
  { "en": "Apa itu 'band-pass filter'?", "id": "Hanya melewatkan rentang frekuensi tertentu." },
  { "en": "Apa itu 'band-stop filter' (notch filter)?", "id": "Memblokir rentang frekuensi tertentu." },
  { "en": "Apa itu 'catu daya linier'?", "id": "Catu daya yang menggunakan regulator linier." },
  { "en": "Kelemahan catu daya linier?", "id": "Tidak efisien, menghasilkan banyak panas." },
  { "en": "Apa itu 'catu daya switching' (SMPS)?", "id": "Catu daya yang menggunakan saklar elektronik." },
  { "en": "Keuntungan catu daya 'switching'?", "id": "Sangat efisien dan ukurannya lebih kecil." },
  { "en": "Kelemahan catu daya 'switching'?", "id": "Lebih kompleks dan menghasilkan noise listrik." },
  { "en": "Apa itu 'buck converter'?", "id": "SMPS untuk menurunkan tegangan DC." },
  { "en": "Apa itu 'boost converter'?", "id": "SMPS untuk menaikkan tegangan DC." },
  { "en": "Apa itu 'buck-boost converter'?", "id": "SMPS untuk menaikkan atau menurunkan tegangan." },
  { "en": "Apa itu 'duty cycle'?", "id": "Rasio waktu ON terhadap total periode." },
  { "en": "Apa itu 'PWM (Pulse Width Modulation)'?", "id": "Teknik mengubah lebar pulsa untuk kontrol." },
  { "en": "Di mana PWM sering digunakan?", "id": "Pada catu daya switching dan kontrol motor." },
  { "en": "Apa itu 'feedback loop' dalam SMPS?", "id": "Jalur umpan balik untuk meregulasi tegangan." },
  { "en": "Mengapa umpan balik penting dalam SMPS?", "id": "Untuk menjaga tegangan output tetap stabil." },
  { "en": "Apa itu 'hysteresis control'?", "id": "Metode kontrol yang menggunakan batas atas/bawah." },
  { "en": "Apa itu 'voltage mode control'?", "id": "Metode kontrol SMPS berbasis tegangan output." },
  { "en": "Apa itu 'current mode control'?", "id": "Metode kontrol SMPS berbasis arus induktor." },
  { "en": "Apa itu 'soft start' pada SMPS?", "id": "Fitur untuk mengurangi 'inrush current'." },
  { "en": "Apa itu 'power factor' (faktor daya)?", "id": "Rasio daya nyata terhadap daya semu." },
  { "en": "Faktor daya yang baik nilainya berapa?", "id": "Mendekati 1, artinya daya digunakan efisien." },
  { "en": "Apakah faktor daya relevan di rangkaian DC?", "id": "Tidak, faktor daya hanya ada di AC." },
  { "en": "Apa itu 'power factor correction' (PFC)?", "id": "Teknik untuk memperbaiki faktor daya." },
  { "en": "Apa itu 'resistor derau rendah' (low noise)?", "id": "Resistor yang dirancang menghasilkan noise minimal." },
  { "en": "Jenis resistor apa yang deraunya rendah?", "id": "Resistor film logam (metal film)." },
  { "en": "Apa itu 'koefisien suhu' resistor?", "id": "Ukuran perubahan resistansi terhadap suhu." },
  { "en": "Satuan koefisien suhu resistor?", "id": "PPM per derajat Celcius (PPM/°C)." },
  { "en": "Resistor yang baik punya koefisien suhu bagaimana?", "id": "Nilai PPM/°C yang serendah mungkin." },
  { "en": "Apa itu 'induktansi parasitik' pada resistor?", "id": "Efek induktif kecil yang tak diinginkan." },
  { "en": "Jenis resistor apa yang induktansi parasitiknya tinggi?", "id": "Resistor lilitan kawat (wirewound)." },
  { "en": "Apa itu 'kapasitansi parasitik' pada resistor?", "id": "Efek kapasitif kecil yang tak diinginkan." },
  { "en": "Apa itu 'voltage rating' pada resistor?", "id": "Tegangan maksimum yang bisa ditangani resistor." },
  { "en": "Apa itu 'ESR (Equivalent Series Resistance)' kapasitor?", "id": "Resistansi seri internal yang tak diinginkan." },
  { "en": "Nilai ESR yang baik bagaimana?", "id": "Nilai ESR yang serendah mungkin." },
  { "en": "Apa itu 'ESL (Equivalent Series Inductance)' kapasitor?", "id": "Induktansi seri internal yang tak diinginkan." },
  { "en": "Apa itu 'arus bocor' (leakage current) kapasitor?", "id": "Arus DC kecil yang bocor melewati dielektrik." },
  { "en": "Kapasitor yang baik punya arus bocor bagaimana?", "id": "Arus bocornya sangat kecil." },
  { "en": "Jenis kapasitor apa yang arus bocornya rendah?", "id": "Kapasitor film (contoh: polipropilena)." },
  { "en": "Apa itu 'self-resonance' pada kapasitor?", "id": "Frekuensi di mana kapasitor bersifat resistif." },
  { "en": "Apa itu 'faktor Q' (Quality Factor) induktor?", "id": "Ukuran kualitas atau efisiensi induktor." },
  { "en": "Nilai Q yang baik bagaimana?", "id": "Nilai Q yang setinggi mungkin." },
  { "en": "Apa itu 'resistansi DC' (DCR) pada induktor?", "id": "Resistansi dari lilitan kawat tembaganya." },
  { "en": "Apa itu 'arus saturasi' induktor?", "id": "Arus yang menyebabkan induktansi turun signifikan." },
  { "en": "Apa itu 'self-resonant frequency' (SRF) induktor?", "id": "Frekuensi di mana induktor bersifat kapasitif." },
  { "en": "Apa itu 'skin effect' pada kawat?", "id": "Efek arus cenderung mengalir di permukaan." },
  { "en": "Apa itu 'proximity effect' pada kawat?", "id": "Efek arus terdistribusi ulang karena kawat lain." },
  { "en": "Apa itu 'laminasi' pada inti trafo?", "id": "Lapisan tipis untuk mengurangi arus eddy." },
  { "en": "Apa itu 'hukum tangan kanan'?", "id": "Menentukan arah medan magnet di sekitar kawat." },
  { "en": "Apa itu 'fluks magnetik'?", "id": "Ukuran total medan magnet melalui suatu area." },
  { "en": "Apa satuan fluks magnetik?", "id": "Weber (Wb) adalah satuan fluks magnetik." },
  { "en": "Apa itu 'kerapatan fluks magnetik' (B)?", "id": "Fluks magnetik per satuan luas." },
  { "en": "Apa satuan kerapatan fluks magnetik?", "id": "Tesla (T) adalah satuannya." },
  { "en": "Apa itu 'gaya gerak magnet' (MMF)?", "id": "Analogi tegangan dalam sirkuit magnetik." },
  { "en": "Apa itu 'reluktansi magnetik'?", "id": "Analogi resistansi dalam sirkuit magnetik." },
  { "en": "Apa itu 'hukum rangkaian Hopkinson'?", "id": "Analogi Hukum Ohm untuk sirkuit magnetik." },
  { "en": "Apa itu 'kurva histeresis'?", "id": "Grafik hubungan antara B dan H." },
  { "en": "Apa itu 'retentivitas'?", "id": "Sisa magnetisme setelah medan dihilangkan." },
  { "en": "Apa itu 'gaya koersif'?", "id": "Medan magnet balik untuk menghilangkan sisa magnet." },
  { "en": "Apa itu 'bahan magnet keras'?", "id": "Bahan yang sulit dimagnetkan dan dihilangkan." },
  { "en": "Contoh bahan magnet keras?", "id": "Neodymium, Alnico, digunakan untuk magnet permanen." },
  { "en": "Apa itu 'bahan magnet lunak'?", "id": "Bahan yang mudah dimagnetkan dan dihilangkan." },
  { "en": "Contoh bahan magnet lunak?", "id": "Besi lunak, digunakan untuk inti trafo." },
  { "en": "Apa itu 'saklar buluh' (reed switch)?", "id": "Saklar yang diaktifkan oleh medan magnet." },
  { "en": "Apa itu 'sensor efek Hall'?", "id": "Sensor untuk mendeteksi medan magnet." },
  { "en": "Apa itu 'tegangan Hall'?", "id": "Tegangan yang timbul akibat efek Hall." },
  { "en": "Apa itu 'active load'?", "id": "Beban yang menggunakan komponen aktif seperti transistor." },
  { "en": "Apa itu 'current mirror'?", "id": "Rangkaian untuk menyalin atau mencerminkan arus." },
  { "en": "Apa itu 'penguat logaritmik'?", "id": "Penguat yang outputnya sebanding logaritma input." },
  { "en": "Apa itu 'penguat anti-logaritmik'?", "id": "Penguat yang outputnya bersifat eksponensial." },
  { "en": "Apa itu 'multiplier' analog?", "id": "Rangkaian untuk mengalikan dua sinyal analog." },
  { "en": "Apa itu 'filter aktif'?", "id": "Filter yang menggunakan komponen aktif seperti op-amp." },
  { "en": "Kelebihan filter aktif dibanding pasif?", "id": "Bisa memiliki penguatan (gain)." },
  { "en": "Apa itu 'osilator'?", "id": "Rangkaian yang menghasilkan sinyal periodik." },
  { "en": "Apa itu 'kriteria Barkhausen'?", "id": "Syarat agar sebuah rangkaian bisa berosilasi." },
  { "en": "Apa itu 'osilator relaksasi'?", "id": "Osilator yang periodenya ditentukan proses RC." },
  { "en": "Contoh osilator relaksasi?", "id": "Osilator menggunakan op-amp atau timer 555." },
  { "en": "Apa itu 'multivibrator astabil'?", "id": "Osilator yang tidak punya state stabil." },
  { "en": "Apa itu 'multivibrator monostabil' (one-shot)?", "id": "Punya satu state stabil, menghasilkan satu pulsa." },
  { "en": "Apa itu 'multivibrator bistabil' (flip-flop)?", "id": "Punya dua state stabil." },
  { "en": "Apa itu 'timer 555'?", "id": "IC serbaguna untuk aplikasi pewaktuan." },
  { "en": "Apa itu 'mode astabil' pada 555?", "id": "Menghasilkan gelombang kotak secara terus menerus." },
  { "en": "Apa itu 'mode monostabil' pada 555?", "id": "Menghasilkan satu pulsa dengan lebar tertentu." },
  { "en": "Apa itu 'duty cycle' gelombang kotak?", "id": "Persentase waktu saat sinyal berada di 'high'." },
  { "en": "Bagaimana cara menghasilkan 'duty cycle' 50%?", "id": "Waktu 'high' sama dengan waktu 'low'." },
  { "en": "Apa itu 'gelombang segitiga'?", "id": "Gelombang yang naik dan turun secara linier." },
  { "en": "Bagaimana cara membuat gelombang segitiga?", "id": "Dengan mengintegralkan sebuah gelombang kotak." },
  { "en": "Apa itu 'gelombang gigi gergaji'?", "id": "Varian dari gelombang segitiga." },
  { "en": "Apa itu 'analisis DC' pada transistor?", "id": "Mencari titik operasi DC (Q-point)." },
  { "en": "Apa itu 'analisis AC' pada transistor?", "id": "Menganalisis respons terhadap sinyal kecil AC." },
  { "en": "Apa itu 'model sinyal kecil'?", "id": "Model linier transistor untuk analisis AC." },
  { "en": "Apa itu 'penguat common-emitter'?", "id": "Konfigurasi penguat BJT yang paling umum." },
  { "en": "Karakteristik penguat 'common-emitter'?", "id": "Gain tegangan & arus tinggi, output terbalik." },
  { "en": "Apa itu 'penguat common-collector' (emitter follower)?", "id": "Konfigurasi BJT sebagai buffer." },
  { "en": "Karakteristik penguat 'common-collector'?", "id": "Gain tegangan mendekati 1, gain arus tinggi." },
  { "en": "Apa itu 'penguat common-base'?", "id": "Konfigurasi BJT untuk aplikasi frekuensi tinggi." },
  { "en": "Karakteristik penguat 'common-base'?", "id": "Gain tegangan tinggi, gain arus mendekati 1." },
  { "en": "Apa itu 'pasangan Darlington'?", "id": "Dua BJT digabung untuk gain arus sangat tinggi." },
  { "en": "Apa itu 'sirkuit cascode'?", "id": "Konfigurasi untuk meningkatkan bandwidth dan impedansi." },
  { "en": "Apa itu 'push-pull amplifier'?", "id": "Penguat daya yang menggunakan dua transistor." },
  { "en": "Apa itu 'crossover distortion'?", "id": "Distorsi pada penguat push-pull kelas B." },
  { "en": "Bagaimana cara mengatasi 'crossover distortion'?", "id": "Menggunakan penguat kelas AB." },
  { "en": "Apa itu 'kelas' penguat (A, B, AB, C)?", "id": "Klasifikasi berdasarkan sudut konduksi transistor." },
  { "en": "Penguat kelas apa yang paling efisien?", "id": "Penguat kelas C (namun distorsinya tinggi)." },
  { "en": "Penguat kelas apa yang paling linier?", "id": "Penguat kelas A (namun efisiensinya rendah)." },
  { "en": "Apa itu 'heat sink'?", "id": "Komponen untuk menyerap dan membuang panas." },
  { "en": "Mengapa transistor daya memerlukan 'heat sink'?", "id": "Karena menghasilkan disipasi daya yang besar." },
  { "en": "Apa itu 'resistansi termal'?", "id": "Ukuran hambatan terhadap aliran panas." },
  { "en": "Satuan resistansi termal?", "id": "Derajat Celcius per Watt (°C/W)." },
  { "en": "Apa itu 'senyawa termal' (thermal compound)?", "id": "Pasta untuk meningkatkan transfer panas." },
  { "en": "Kapan troubleshooting dimulai dengan pengukuran tegangan?", "id": "Hampir selalu, untuk memeriksa catu daya." },
  { "en": "Gejala umum dari kapasitor elektrolit kering?", "id": "Kapasitansi menurun, ESR meningkat, bentuk menggembung." },
  { "en": "Apa itu 'isolator'?", "id": "Bahan yang sangat sulit menghantarkan listrik." },
  { "en": "Apa itu 'konduktor'?", "id": "Bahan yang sangat mudah menghantarkan listrik." },
  { "en": "Apa itu 'pita valensi'?", "id": "Tingkat energi terluar yang terisi elektron." },
  { "en": "Apa itu 'pita konduksi'?", "id": "Tingkat energi di mana elektron bisa bergerak bebas." },
  { "en": "Apa itu 'celah energi' (energy gap)?", "id": "Energi yang dibutuhkan elektron untuk pindah." },
  { "en": "Bagaimana celah energi pada isolator?", "id": "Sangat besar, elektron sulit pindah." },
  { "en": "Bagaimana celah energi pada konduktor?", "id": "Tidak ada, pita valensi dan konduksi tumpang tindih." },
  { "en": "Bagaimana celah energi pada semikonduktor?", "id": "Kecil, bisa dilewati dengan energi termal." },
  { "en": "Apa itu 'UL (Underwriters Laboratories)'?", "id": "Organisasi sertifikasi keselamatan produk." },
  { "en": "Apa itu 'tanda CE'?", "id": "Tanda kepatuhan produk dengan standar Eropa." },
  { "en": "Apa itu 'keluarga logika' (logic family)?", "id": "Kelompok sirkuit digital dengan karakteristik sama." },
  { "en": "Contoh keluarga logika?", "id": "TTL (Transistor-Transistor Logic) dan CMOS." },
  { "en": "Apa itu 'TTL (Transistor-Transistor Logic)'?", "id": "Keluarga logika yang menggunakan transistor BJT." },
  { "en": "Berapa tegangan kerja logika TTL?", "id": "Biasanya beroperasi pada tegangan 5 Volt." },
  { "en": "Apa itu 'CMOS (Complementary Metal-Oxide-Semiconductor)'?", "id": "Keluarga logika yang menggunakan MOSFET." },
  { "en": "Keuntungan logika CMOS?", "id": "Konsumsi daya sangat rendah saat statis." },
  { "en": "Apa itu 'fan-out'?", "id": "Jumlah input gerbang yang bisa dikendalikan satu output." },
  { "en": "Apa itu 'fan-in'?", "id": "Jumlah input pada sebuah gerbang logika." },
  { "en": "Apa itu 'noise margin'?", "id": "Jumlah noise yang bisa ditoleransi sirkuit." },
  { "en": "Apa itu 'propagation delay'?", "id": "Waktu tunda sinyal dari input ke output." },
  { "en": "Apa itu gerbang 'AND'?", "id": "Output 'high' hanya jika semua input 'high'." },
  { "en": "Apa itu gerbang 'OR'?", "id": "Output 'high' jika salah satu input 'high'." },
  { "en": "Apa itu gerbang 'NOT' (inverter)?", "id": "Outputnya adalah kebalikan dari inputnya." },
  { "en": "Apa itu gerbang 'NAND'?", "id": "Kebalikan dari gerbang AND." },
  { "en": "Apa itu gerbang 'NOR'?", "id": "Kebalikan dari gerbang OR." },
  { "en": "Apa itu gerbang 'XOR' (Exclusive OR)?", "id": "Output 'high' jika inputnya berbeda." },
  { "en": "Apa itu gerbang 'XNOR' (Exclusive NOR)?", "id": "Kebalikan dari gerbang XOR." },
  { "en": "Mengapa NAND dan NOR disebut gerbang universal?", "id": "Bisa untuk membuat semua gerbang logika lain." },
  { "en": "Apa itu 'active high' sinyal?", "id": "Sinyal aktif saat berada di level tegangan tinggi." },
  { "en": "Apa itu 'active low' sinyal?", "id": "Sinyal aktif saat berada di level tegangan rendah." },
  { "en": "Apa itu 'open-collector' output?", "id": "Output yang memerlukan resistor pull-up eksternal." },
  { "en": "Apa itu 'open-drain' output?", "id": "Sama seperti open-collector, tapi untuk teknologi FET." },
  { "en": "Apa itu 'tri-state' output?", "id": "Output bisa 'high', 'low', atau 'high-impedance'." },
  { "en": "Apa itu kondisi 'high-impedance' (Hi-Z)?", "id": "Kondisi output terputus secara efektif." },
  { "en": "Apa itu 'bus' dalam sistem digital?", "id": "Sekelompok kabel untuk mentransfer data." },
  { "en": "Apa itu 'encoder'?", "id": "Mengubah banyak input menjadi kode biner." },
  { "en": "Apa itu 'decoder'?", "id": "Mengubah kode biner menjadi banyak output." },
  { "en": "Apa itu 'multiplexer' (MUX)?", "id": "Memilih satu dari banyak input ke satu output." },
  { "en": "Apa itu 'demultiplexer' (DEMUX)?", "id": "Mengirim satu input ke salah satu dari banyak output." },
  { "en": "Apa itu 'latch'?", "id": "Elemen memori dasar yang menyimpan satu bit." },
  { "en": "Apa itu 'flip-flop'?", "id": "Latch yang datanya berubah hanya pada tepi clock." },
  { "en": "Apa itu 'rising edge'?", "id": "Transisi sinyal clock dari 'low' ke 'high'." },
  { "en": "Apa itu 'falling edge'?", "id": "Transisi sinyal clock dari 'high' ke 'low'." },
  { "en": "Apa itu 'register'?", "id": "Sekelompok flip-flop untuk menyimpan data." },
  { "en": "Apa itu 'shift register'?", "id": "Register yang bisa menggeser datanya." },
  { "en": "Apa itu 'counter' (pencacah)?", "id": "Rangkaian yang mencacah pulsa clock." },
  { "en": "Apa itu 'rangkaian kombinasional'?", "id": "Outputnya hanya bergantung pada input saat ini." },
  { "en": "Apa itu 'rangkaian sekuensial'?", "id": "Outputnya bergantung pada input dan state sebelumnya." },
  { "en": "Apa itu 'state machine'?", "id": "Model komputasi untuk merancang sirkuit sekuensial." },
  { "en": "Apa itu 'race condition'?", "id": "Masalah waktu pada sirkuit sekuensial." },
  { "en": "Apa itu 'glitch'?", "id": "Pulsa sesaat yang tidak diinginkan." },
  { "en": "Apa itu 'hazard' dalam logika digital?", "id": "Potensi munculnya 'glitch' karena penundaan." },
  { "en": "Apa itu 'tabel kebenaran'?", "id": "Tabel yang menunjukkan output untuk semua kombinasi input." },
  { "en": "Apa itu 'peta Karnaugh' (K-map)?", "id": "Alat grafis untuk menyederhanakan ekspresi Boolean." },
  { "en": "Apa itu 'Teorema De Morgan'?", "id": "Aturan untuk mengubah ekspresi AND/OR menjadi NAND/NOR." },
  { "en": "Apa itu 'logika positif'?", "id": "Level tegangan tinggi merepresentasikan logika 1." },
  { "en": "Apa itu 'logika negatif'?", "id": "Level tegangan rendah merepresentasikan logika 1." },
  { "en": "Apa itu 'buffer'?", "id": "Gerbang yang outputnya sama dengan input (untuk drive)." },
  { "en": "Apa itu 'Schottky diode'?", "id": "Dioda dengan tegangan jatuh maju sangat rendah." },
  { "en": "Apa itu 'saklar analog'?", "id": "IC yang berfungsi sebagai saklar elektronik." },
  { "en": "Apa itu 'transduser'?", "id": "Perangkat yang mengubah satu bentuk energi ke bentuk lain." },
  { "en": "Contoh transduser?", "id": "Mikrofon, loudspeaker, termometer." },
  { "en": "Apa itu 'sensor'?", "id": "Perangkat yang mendeteksi perubahan fisik." },
  { "en": "Apa itu 'aktuator'?", "id": "Perangkat yang menghasilkan gerakan atau aksi." },
  { "en": "Contoh aktuator?", "id": "Motor DC, solenoida, relai." },
  { "en": "Apa itu 'solenoida'?", "id": "Kumparan yang menghasilkan gerakan linier saat dialiri." },
  { "en": "Apa itu 'motor stepper'?", "id": "Motor yang berputar dalam langkah-langkah diskrit." },
  { "en": "Apa itu 'motor servo'?", "id": "Motor dengan umpan balik posisi." },
  { "en": "Apa itu 'H-bridge'?", "id": "Rangkaian untuk mengontrol arah putaran motor DC." },
  { "en": "Apa itu 'arus diam' (quiescent current)?", "id": "Arus yang dikonsumsi sirkuit saat diam." },
  { "en": "Apa itu 'efisiensi catu daya'?", "id": "Rasio daya keluar terhadap daya masuk." },
  { "en": "Apa itu 'disipasi daya'?", "id": "Energi yang hilang dalam bentuk panas." },
  { "en": "Bagaimana cara menghitung disipasi daya?", "id": "Daya masuk dikurangi daya keluar." },
  { "en": "Apa itu 'kalibrasi'?", "id": "Menyesuaikan alat ukur agar sesuai standar." },
  { "en": "Apa itu 'presisi'?", "id": "Kemampuan alat ukur memberikan hasil konsisten." },
  { "en": "Apa itu 'akurasi'?", "id": "Seberapa dekat hasil pengukuran dengan nilai sebenarnya." },
  { "en": "Sebuah alat bisa presisi tapi tidak akurat?", "id": "Ya, hasilnya konsisten tapi salah." },
  { "en": "Apa itu 'kesalahan sistematis'?", "id": "Kesalahan yang konsisten dan dapat diprediksi." },
  { "en": "Apa itu 'kesalahan acak'?", "id": "Kesalahan yang tidak dapat diprediksi." },
  { "en": "Apa itu 'parallax error'?", "id": "Kesalahan pembacaan akibat sudut pandang." },
  { "en": "Bagaimana cara mengurangi 'parallax error'?", "id": "Baca meteran tegak lurus." },
  { "en": "Apa itu 'common ground'?", "id": "Satu titik ground yang digunakan bersama." },
  { "en": "Apa itu 'ground loop'?", "id": "Masalah akibat adanya lebih dari satu jalur ground." },
  { "en": "Apa masalah yang disebabkan 'ground loop'?", "id": "Menimbulkan 'hum' atau noise." },
  { "en": "Apa itu 'star grounding'?", "id": "Teknik menghubungkan semua ground ke satu titik." },
  { "en": "Apa itu 'isolasi optik'?", "id": "Menggunakan optocoupler untuk mengisolasi sirkuit." },
  { "en": "Apa itu 'transformator'?", "id": "Komponen untuk menaikkan atau menurunkan tegangan AC." },
  { "en": "Apakah transformator bekerja pada DC?", "id": "Tidak, transformator memerlukan perubahan fluks magnet." },
  { "en": "Apa itu 'arus magnetisasi'?", "id": "Arus yang dibutuhkan untuk menciptakan fluks." },
  { "en": "Apa itu 'arus eddy' pada inti trafo?", "id": "Arus sirkulasi yang menyebabkan panas." },
  { "en": "Apa itu 'rugi histeresis'?", "id": "Energi yang hilang akibat siklus magnetisasi." },
  { "en": "Apa itu 'rugi tembaga'?", "id": "Kerugian daya akibat resistansi lilitan." },
  { "en": "Apa itu 'rugi inti'?", "id": "Gabungan rugi histeresis dan arus eddy." },
  { "en": "Apa itu 'autotransformer'?", "id": "Trafo yang hanya punya satu lilitan." },
  { "en": "Apa itu 'center tap' pada trafo?", "id": "Koneksi di tengah-tengah lilitan sekunder." },
  { "en": "Fungsi 'center tap'?", "id": "Untuk membuat penyearah gelombang penuh." },
  { "en": "Apa itu 'perbandingan lilitan' (turns ratio)?", "id": "Rasio antara jumlah lilitan primer dan sekunder." },
  { "en": "Apa itu 'step-up transformer'?", "id": "Trafo yang menaikkan tegangan." },
  { "en": "Apa itu 'step-down transformer'?", "id": "Trafo yang menurunkan tegangan." },
  { "en": "Apa itu 'efisiensi transformator'?", "id": "Rasio daya sekunder terhadap daya primer." },
  { "en": "Apa itu 'isolasi fungsional'?", "id": "Isolasi yang diperlukan untuk fungsi rangkaian." },
  { "en": "Apa itu 'isolasi dasar'?", "id": "Isolasi dasar untuk perlindungan dari sengatan." },
  { "en": "Apa itu 'isolasi diperkuat'?", "id": "Satu lapis isolasi setara isolasi ganda." },
  { "en": "Apa itu 'jarak rambat' (creepage)?", "id": "Jarak terpendek di sepanjang permukaan isolator." },
  { "en": "Apa itu 'jarak bebas' (clearance)?", "id": "Jarak terpendek melalui udara." },
  { "en": "Mengapa 'creepage' dan 'clearance' penting?", "id": "Untuk keamanan dan mencegah 'arcing'." },
  { "en": "Apa itu 'termokopel' (thermocouple)?", "id": "Sensor suhu yang menghasilkan tegangan kecil." },
  { "en": "Apa prinsip kerja termokopel?", "id": "Berdasarkan Efek Seebeck." },
  { "en": "Apa itu 'sambungan dingin' (cold junction)?", "id": "Sambungan referensi pada pengukuran termokopel." },
  { "en": "Apa itu 'kompensasi sambungan dingin'?", "id": "Mengoreksi pembacaan termokopel akibat suhu sekitar." },
  { "en": "Apa itu 'RTD (Resistance Temperature Detector)'?", "id": "Sensor suhu yang resistansinya berubah." },
  { "en": "Bahan apa yang biasa digunakan untuk RTD?", "id": "Platinum (Pt100, Pt1000) adalah yang umum." },
  { "en": "Mana yang lebih linier, termokopel atau RTD?", "id": "RTD umumnya lebih linier dan stabil." },
  { "en": "Apa itu 'termistor'?", "id": "Resistor yang sangat peka terhadap perubahan suhu." },
  { "en": "Apa itu 'NTC (Negative Temperature Coefficient)' thermistor?", "id": "Resistansi turun saat suhu naik." },
  { "en": "Apa itu 'PTC (Positive Temperature Coefficient)' thermistor?", "id": "Resistansi naik saat suhu naik." },
  { "en": "Di mana termistor NTC sering digunakan?", "id": "Sebagai pembatas 'inrush current'." },
  { "en": "Apa itu 'jembatan Kelvin'?", "id": "Modifikasi jembatan Wheatstone untuk resistansi rendah." },
  { "en": "Apa itu 'pengukuran 4-kawat' (4-wire)?", "id": "Teknik pengukuran untuk mengeliminasi resistansi kabel." },
  { "en": "Apa itu 'sumber arus konstan'?", "id": "Sirkuit yang menyediakan arus stabil." },
  { "en": "Apa itu 'crowbar circuit'?", "id": "Sirkuit proteksi tegangan berlebih (overvoltage)." },
  { "en": "Bagaimana cara kerja sirkuit 'crowbar'?", "id": "Menghubung singkat catu daya saat tegangan berlebih." },
  { "en": "Apa itu 'kapasitor X'?", "id": "Kapasitor keamanan yang dipasang antar fasa." },
  { "en": "Apa itu 'kapasitor Y'?", "id": "Kapasitor keamanan yang dipasang dari fasa ke ground." },
  { "en": "Apa itu 'EMI (Electromagnetic Interference)'?", "id": "Gangguan elektromagnetik yang tidak diinginkan." },
  { "en": "Apa itu 'EMC (Electromagnetic Compatibility)'?", "id": "Kemampuan perangkat berfungsi tanpa menyebabkan EMI." },
  { "en": "Apa itu 'filter EMI'?", "id": "Filter untuk menekan gangguan elektromagnetik." },
  { "en": "Apa itu 'manik ferit' (ferrite bead)?", "id": "Komponen pasif untuk menekan noise frekuensi tinggi." },
  { "en": "Apa itu 'common-mode choke'?", "id": "Induktor untuk menekan noise 'common-mode'." },
  { "en": "Apa itu 'differential-mode noise'?", "id": "Noise yang ada di antara dua jalur sinyal." },
  { "en": "Apa itu 'common-mode noise'?", "id": "Noise yang ada pada kedua jalur sinyal." },
  { "en": "Apa itu 'pelindung Faraday' (Faraday cage)?", "id": "Selungkup konduktif untuk memblokir medan listrik." },
  { "en": "Apa itu 'pelindung magnetik'?", "id": "Selungkup untuk memblokir medan magnet." },
  { "en": "Apa itu 'arus loop tanah' (ground loop)?", "id": "Arus tak diinginkan yang mengalir melalui ground." },
  { "en": "Apa itu 'pembumian bintang' (star ground)?", "id": "Teknik menghubungkan semua ground ke satu titik." },
  { "en": "Apa itu 'potensiometer digital'?", "id": "Resistor variabel yang dikontrol secara digital." },
  { "en": "Apa itu 'rangkaian snubber'?", "id": "Sirkuit untuk menekan lonjakan tegangan." },
  { "en": "Di mana 'snubber' sering dipasang?", "id": "Paralel dengan saklar atau relai." },
  { "en": "Apa itu 'zero-crossing detector'?", "id": "Sirkuit yang mendeteksi saat sinyal melewati nol." },
  { "en": "Apa itu 'penguat isolasi'?", "id": "Penguat dengan isolasi galvanik antara input/output." },
  { "en": "Apa itu 'tegangan tembus' (breakdown voltage)?", "id": "Tegangan di mana isolator gagal." },
  { "en": "Apa itu 'disipasi daya statis'?", "id": "Disipasi daya saat sirkuit dalam kondisi diam." },
  { "en": "Apa itu 'disipasi daya dinamis'?", "id": "Disipasi daya saat sirkuit sedang beralih." },
  { "en": "Apa itu 'efek Miller'?", "id": "Efek peningkatan kapasitansi input pada penguat." },
  { "en": "Apa itu 'sirkuit bootstrap'?", "id": "Teknik untuk menaikkan tegangan gate MOSFET." },
  { "en": "Apa itu 'pengatur tegangan LDO'?", "id": "Low-Dropout, regulator dengan selisih tegangan rendah." },
  { "en": "Apa itu 'tegangan dropout'?", "id": "Selisih minimal tegangan input-output regulator." },
  { "en": "Apa itu 'PSRR (Power Supply Rejection Ratio)'?", "id": "Kemampuan menolak noise dari catu daya." },
  { "en": "Apa itu 'elektromigrasi'?", "id": "Pergerakan atom logam yang merusak jejak IC." },
  { "en": "Apa itu 'wire bonding'?", "id": "Proses menghubungkan chip IC ke pin paket." },
  { "en": "Apa itu 'die' pada IC?", "id": "Potongan kecil silikon yang berisi sirkuit." },
  { "en": "Apa itu 'wafer' silikon?", "id": "Kepingan silikon dasar untuk membuat IC." },
  { "en": "Apa itu 'fotolitografi'?", "id": "Proses pencetakan pola sirkuit pada wafer." },
  { "en": "Apa itu 'doping' pada semikonduktor?", "id": "Menambahkan impuritas untuk mengubah sifat listrik." },
  { "en": "Apa itu 'annealing'?", "id": "Proses pemanasan untuk memperbaiki struktur kristal." },
  { "en": "Apa itu 'epitaksi'?", "id": "Menumbuhkan lapisan kristal tipis." },
  { "en": "Apa itu 'sputtering'?", "id": "Teknik untuk mendepositkan lapisan film tipis." },
  { "en": "Apa itu 'resistansi lembaran' (sheet resistance)?", "id": "Ukuran resistansi lapisan tipis konduktif." },
  { "en": "Satuannya 'sheet resistance'?", "id": "Ohm per persegi (Ω/sq)." },
  { "en": "Apa itu 'model SPICE'?", "id": "Model matematis komponen untuk simulasi." },
  { "en": "Apa itu 'analisis Monte Carlo'?", "id": "Simulasi statistik untuk melihat efek toleransi." },
  { "en": "Apa itu 'analisis kasus terburuk' (worst-case)?", "id": "Analisis pada kondisi komponen paling ekstrem." },
  { "en": "Apa itu 'akurasi' alat ukur?", "id": "Kedekatan hasil ukur dengan nilai sebenarnya." },
  { "en": "Apa itu 'presisi' alat ukur?", "id": "Kemampuan alat memberikan hasil yang sama." },
  { "en": "Apa itu 'resolusi' alat ukur?", "id": "Perubahan terkecil yang bisa dideteksi." },
  { "en": "Apa itu 'sensitivitas' alat ukur?", "id": "Rasio perubahan output terhadap perubahan input." },
  { "en": "Apa itu 'zero drift'?", "id": "Pergeseran pembacaan nol dari waktu ke waktu." },
  { "en": "Apa itu 'gain drift'?", "id": "Pergeseran faktor penguatan dari waktu ke waktu." },
  { "en": "Apa itu 'kalibrasi'?", "id": "Menyesuaikan alat ukur agar sesuai standar." },
  { "en": "Apa itu 'standar NIST'?", "id": "Standar pengukuran nasional Amerika Serikat." },
  { "en": "Apa itu 'pelacakan' (traceability)?", "id": "Kemampuan melacak kalibrasi ke standar nasional." },
  { "en": "Apa itu 'rangkaian pembagi arus'?", "id": "Rangkaian paralel untuk membagi arus." },
  { "en": "Apa itu 'rangkaian pembagi tegangan'?", "id": "Rangkaian seri untuk membagi tegangan." },
  { "en": "Prinsip dasar apa di balik pembagi tegangan?", "id": "Hukum Ohm dan Hukum Tegangan Kirchhoff (KVL)." },
  { "en": "Prinsip dasar apa di balik pembagi arus?", "id": "Hukum Ohm dan Hukum Arus Kirchhoff (KCL)." },
  { "en": "Apa itu 'efek pembebanan' (loading effect)?", "id": "Efek penambahan beban pada pembagi tegangan." },
  { "en": "Bagaimana cara mengurangi efek pembebanan?", "id": "Gunakan beban dengan resistansi sangat tinggi." },
  { "en": "Apa itu 'jembatan seimbang'?", "id": "Kondisi jembatan Wheatstone saat tegangan nol." },
  { "en": "Apa itu 'transformasi Y-Δ'?", "id": "Mengubah rangkaian Y menjadi rangkaian Delta." },
  { "en": "Apa itu 'transformasi Δ-Y'?", "id": "Mengubah rangkaian Delta menjadi rangkaian Y." },
  { "en": "Mengapa transformasi Y-Δ/Δ-Y berguna?", "id": "Untuk menyederhanakan analisis jembatan tidak seimbang." },
  { "en": "Apa itu 'sumber dependen'?", "id": "Sumber yang nilainya bergantung pada besaran lain." },
  { "en": "Teorema apa yang berlaku untuk sumber dependen?", "id": "Semua teorema kecuali superposisi (secara langsung)." },
  { "en": "Apa itu 'gain'?", "id": "Faktor penguatan sinyal." },
  { "en": "Apa itu 'atenuasi'?", "id": "Pelemahan sinyal." },
  { "en": "Apa itu 'desibel' (dB)?", "id": "Satuan logaritmik untuk rasio daya atau tegangan." },
  { "en": "Apa itu 'rangkaian linier'?", "id": "Rangkaian yang memenuhi prinsip superposisi." },
  { "en": "Apakah rangkaian dengan dioda itu linier?", "id": "Tidak, karena dioda adalah komponen non-linier." },
  { "en": "Apakah rangkaian dengan resistor itu linier?", "id": "Ya, resistor adalah komponen linier." },
  { "en": "Apa itu 'kondisi awal'?", "id": "Tegangan/arus pada kapasitor/induktor saat t=0." },
  { "en": "Mengapa kondisi awal penting?", "id": "Menentukan respons transient dari rangkaian." },
  { "en": "Apa itu 'respons nol-input'?", "id": "Respon rangkaian hanya dari kondisi awal." },
  { "en": "Apa itu 'respons nol-state'?", "id": "Respon rangkaian hanya dari sumber input." },
  { "en": "Apa itu 'bilateralitas'?", "id": "Sifat komponen yang sama meski arus dibalik." },
  { "en": "Apakah resistor bilateral?", "id": "Ya, resistor adalah komponen bilateral." },
  { "en": "Apakah dioda bilateral?", "id": "Tidak, dioda hanya melewatkan satu arah." },
  { "en": "Apa itu 'topologi' rangkaian?", "id": "Cara komponen-komponen saling terhubung." },
  { "en": "Apa itu 'graf' rangkaian?", "id": "Representasi matematis dari topologi rangkaian." },
  { "en": "Apa itu 'simpul' (node)?", "id": "Titik di mana dua atau lebih komponen bertemu." },
  { "en": "Apa itu 'cabang' (branch)?", "id": "Sebuah elemen tunggal dalam rangkaian." },
  { "en": "Apa itu 'loop'?", "id": "Setiap jalur tertutup dalam sebuah rangkaian." },
  { "en": "Apa itu 'jaring' (mesh)?", "id": "Loop yang tidak mengandung loop lain." }




        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
