<!DOCTYPE html>
<html lang="ms">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Analisis Peperiksaan STPM PTE SMK Salaping</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- PapaParse untuk membaca CSV -->
    <script src="https://unpkg.com/papaparse@5.4.1/papaparse.min.js"></script>
    
    <!-- html2pdf untuk muat turun PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    
    <!-- Import Map -->
    <script type="importmap">
    {
        "imports": {
            "react": "https://esm.sh/react@18.2.0",
            "react-dom/client": "https://esm.sh/react-dom@18.2.0/client",
            "recharts": "https://esm.sh/recharts@2.12.2?deps=react@18.2.0,react-dom@18.2.0",
            "lucide-react": "https://esm.sh/lucide-react@0.344.0?deps=react@18.2.0"
        }
    }
    </script>

    <!-- Babel Standalone -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <style>
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #f1f5f9; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
        @media print {
            .no-print { display: none !important; }
            body { background-color: white; -webkit-print-color-adjust: exact; }
        }
        .animate-enter { animation: enter 0.4s ease-out; }
        @keyframes enter { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Memastikan teks jadual sentiasa kemas */
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #e2e8f0; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 font-sans h-screen overflow-hidden">
    
    <div id="root" class="h-full"></div>

    <script type="text/babel" data-type="module">
        import React, { useState, useMemo, useEffect, useRef } from 'react';
        import { createRoot } from 'react-dom/client';
        import { 
            LayoutDashboard, FileInput, Search, FileText, BarChart3, 
            Trophy, Settings, Menu, Printer, Save, Download, School, 
            User, ChevronDown, Filter, CalendarDays, Database, RefreshCw, 
            Link as LinkIcon, FileSpreadsheet
        } from 'lucide-react';
        import { 
            BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, 
            Legend, ResponsiveContainer, PieChart, Pie, Cell, 
            LineChart, Line 
        } from 'recharts';

        // --- 1. KONFIGURASI DATA GLOBAL ---

        const SUBJEK_MASTER = [
            { kod: '900', nama: 'Pengajian Am' },
            { kod: '910', nama: 'Bahasa Melayu' },
            { kod: '922', nama: 'Kesusasteraan Melayu Komunikatif' },
            { kod: '940', nama: 'Sejarah' },
            { kod: '942', nama: 'Geografi' },
            { kod: '944', nama: 'Ekonomi' },
            { kod: '946', nama: 'Pengajian Perniagaan' },
            { kod: '966', nama: 'Sains Sukan' },
            { kod: '970', nama: 'Seni Visual' },
        ];

        const KELAS_SUBJEK = {
            '6 STANFORD': ['900', '910', '922', '940'],
            '6 CAMBRIDGE': ['900', '940', '942', '944', '966'],
            '6 MANCHESTER': ['900', '946', '966', '970']
        };

        const MENU_ITEMS = [
            { id: 'dashboard', label: 'Dashboard Utama', icon: LayoutDashboard },
            { id: 'input', label: 'Input Markah', icon: FileInput },
            { id: 'semakan', label: 'Semakan Markah', icon: Search },
            { id: 'laporan', label: 'Laporan Individu', icon: FileText },
            { id: 'analisis', label: 'Analisis Subjek', icon: BarChart3 },
            { id: 'pencapaian', label: 'Pelajar Terbaik', icon: Trophy },
            { id: 'tetapan', label: 'Tetapan Sistem', icon: Settings },
        ];

        const FULL_EXAM_LIST = [
            'Ujian Setara 1', 'Percubaan 1', 'Semester 1',
            'Ujian Setara 2', 'Percubaan 2', 'Semester 2',
            'Ujian Setara 3', 'Percubaan 3', 'Semester 3'
        ];

        const SESSION_YEARS = ['2025/2026', '2026/2027', '2027/2028', '2028/2029', '2029/2030'];

        const INITIAL_DATA = [
            { id: 1, angkaGiliran: 'SE0202/1001', ic: '060101-12-1234', nama: 'ADEE ADLER ROSLEY', kelas: '6 STANFORD', markah: { 'Ujian Setara 1': {'900':40,'910':40,'922':37,'940':24}, 'Percubaan 1': {'900':46,'910':44,'922':25.33,'940':23} }},
            { id: 2, angkaGiliran: 'SE0202/1002', ic: '060202-12-5678', nama: 'ALTERY ELIYA ALDRIN', kelas: '6 STANFORD', markah: { 'Ujian Setara 1': {'900':46,'910':37,'922':31,'940':21}, 'Percubaan 1': {'900':50,'910':42,'922':40,'940':26} }},
        ];

        // --- 2. FUNGSI UTILITI ---

        const getGred = (markah) => {
            if (markah === undefined || markah === null || markah === '' || isNaN(parseFloat(markah))) return { gred: '-', pngs: 0.00 };
            const m = parseFloat(markah);
            if (m >= 80) return { gred: 'A', pngs: 4.00 };
            if (m >= 70) return { gred: 'A-', pngs: 3.67 };
            if (m >= 64) return { gred: 'B+', pngs: 3.33 };
            if (m >= 58) return { gred: 'B', pngs: 3.00 };
            if (m >= 52) return { gred: 'B-', pngs: 2.67 };
            if (m >= 46) return { gred: 'C+', pngs: 2.33 };
            if (m >= 40) return { gred: 'C', pngs: 2.00 };
            if (m >= 37) return { gred: 'C-', pngs: 1.67 };
            if (m >= 34) return { gred: 'D+', pngs: 1.33 };
            if (m >= 31) return { gred: 'D', pngs: 1.00 };
            return { gred: 'F', pngs: 0.00 };
        };

        const hitungPNGK = (markahObj, examType) => {
            if (!markahObj || !markahObj[examType]) return "0.00";
            const subjekAmbil = Object.values(markahObj[examType]);
            if (subjekAmbil.length === 0) return "0.00";
            
            let validSubjects = 0;
            const totalPointer = subjekAmbil.reduce((acc, curr) => {
                const gredInfo = getGred(curr);
                if (gredInfo.gred !== '-') {
                    validSubjects++;
                    return acc + gredInfo.pngs;
                }
                return acc;
            }, 0);
            
            return validSubjects === 0 ? "0.00" : (totalPointer / validSubjects).toFixed(2);
        };

        // --- 3. KOMPONEN UI ---

        const KadStatistik = ({ tajuk, nilai, ikon: Icon, warna }) => (
            <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 flex items-center space-x-4 hover:shadow-md transition-shadow text-left">
                <div className={`p-4 rounded-full ${warna} bg-opacity-10`}>
                    <Icon className={`w-8 h-8 ${warna.replace('bg-', 'text-')}`} />
                </div>
                <div>
                    <p className="text-slate-500 text-sm font-medium uppercase tracking-tighter">{tajuk}</p>
                    <h3 className="text-2xl font-bold text-slate-800">{nilai}</h3>
                </div>
            </div>
        );

        // --- 4. KOMPONEN UTAMA APP ---

        function App() {
            const [pelajarData, setPelajarData] = useState(INITIAL_DATA);
            const [availableExams, setAvailableExams] = useState(FULL_EXAM_LIST);
            const [googleSheetUrl, setGoogleSheetUrl] = useState(localStorage.getItem('stpm_sheet_url') || '');
            const [isLoading, setIsLoading] = useState(false);
            const [lastUpdated, setLastUpdated] = useState(null);
            const [activeTab, setActiveTab] = useState('dashboard');
            const [isSidebarOpen, setSidebarOpen] = useState(true);
            const [selectedStudentId, setSelectedStudentId] = useState(null);
            const [selectedExam, setSelectedExam] = useState('Ujian Setara 1'); 
            const [selectedSession, setSelectedSession] = useState('2025/2026');
            const [selectedClassFilter, setSelectedClassFilter] = useState('Semua Kelas');
            const [inputClass, setInputClass] = useState('');

            const [schoolInfo, setSchoolInfo] = useState({
                namaSekolah: localStorage.getItem('school_name') || 'SMK SALAPING',
                kodSekolah: localStorage.getItem('school_code') || 'XEA5105',
                namaPusat: localStorage.getItem('center_name') || 'SMK SALAPING / SE0202',
                namaPengetua: localStorage.getItem('principal_name') || 'EN. SANALEH BIN DAUD',
                namaPk6: localStorage.getItem('pk6_name') || 'PN. CHARIE LENNY FRANKLIN'
            });

            // Pemprosesan Data CSV (Normalisasi penuh untuk penyelarasan Netlify)
            const processParsedData = (results, isSilent = false) => {
                try {
                    const rawData = results.data;
                    const detectedExamsSet = new Set(FULL_EXAM_LIST); 

                    const formattedData = rawData
                        .filter(row => (row.id || row.ID) && (row.nama || row.Nama))
                        .map(row => {
                            const markahObj = {};
                            // Mengesan IC dari pelbagai kemungkinan header
                            const icRaw = row.ic || row.IC || row.no_kad_pengenalan || row.no_kp || '000000-00-0000';
                            
                            // Normalisasi Nama Kelas & Nama Pelajar
                            const kelasRaw = row.kelas ? row.kelas.toString().trim().toUpperCase() : (row.Kelas ? row.Kelas.toString().trim().toUpperCase() : '');
                            const namaRaw = row.nama ? row.nama.toString().trim().toUpperCase() : (row.Nama ? row.Nama.toString().trim().toUpperCase() : '');
                            const idRaw = row.id || row.ID;

                            Object.keys(row).forEach(key => {
                                if (key.includes('_')) {
                                    const parts = key.split('_');
                                    const subjectCode = parts[parts.length - 1];
                                    const examNameRaw = parts.slice(0, parts.length - 1).join(' ').trim();
                                    if (examNameRaw && !isNaN(subjectCode)) {
                                        detectedExamsSet.add(examNameRaw);
                                        if (!markahObj[examNameRaw]) markahObj[examNameRaw] = {};
                                        markahObj[examNameRaw][subjectCode] = row[key];
                                    }
                                }
                            });
                            return {
                                id: parseInt(idRaw),
                                angkaGiliran: (row.angka_giliran || row.angkaGiliran || '').toString().trim(),
                                ic: icRaw.toString().trim(),
                                nama: namaRaw,
                                kelas: kelasRaw,
                                markah: markahObj
                            };
                        });

                    if (formattedData.length > 0) {
                        setPelajarData(formattedData);
                        const examArray = Array.from(detectedExamsSet);
                        setAvailableExams(examArray);
                        setLastUpdated(new Date());
                        
                        if (!detectedExamsSet.has(selectedExam)) {
                            setSelectedExam(examArray[0]);
                        }

                        if (!isSilent) alert(`Data berjaya dimuat naik! ${formattedData.length} rekod diproses.`);
                    } else {
                        if (!isSilent) alert("Format fail tidak dikenali. Sila pastikan header id, nama, kelas wujud.");
                    }
                } catch (error) {
                    console.error("CSV error:", error);
                    if (!isSilent) alert("Ralat teknikal semasa memproses fail.");
                } finally {
                    setIsLoading(false);
                }
            };

            const fetchFromGoogleSheet = (isSilent = false) => {
                if (!googleSheetUrl) return;
                setIsLoading(true);
                Papa.parse(googleSheetUrl, {
                    download: true,
                    header: true,
                    complete: (results) => {
                        processParsedData(results, isSilent);
                        localStorage.setItem('stpm_sheet_url', googleSheetUrl);
                    },
                    error: () => setIsLoading(false)
                });
            };

            const handleLocalFileUpload = (event) => {
                const file = event.target.files[0];
                if (!file) return;
                setIsLoading(true);
                Papa.parse(file, { header: true, complete: (results) => processParsedData(results) });
            };

            const handleDownloadPDF = () => {
                const element = document.getElementById('laporan-untuk-dicetak');
                if (!element) return;
                const student = pelajarData.find(p => p.id === (selectedStudentId));
                const studentName = student?.nama || 'Pelajar';
                const opt = {
                    margin: 0.5,
                    filename: `Laporan_${studentName.replace(/\s+/g, '_')}.pdf`,
                    image: { type: 'jpeg', quality: 0.98 },
                    html2canvas: { scale: 2 },
                    jsPDF: { unit: 'in', format: 'a4', orientation: 'portrait' }
                };
                html2pdf().set(opt).from(element).save();
            };

            const saveSchoolSettings = () => {
                localStorage.setItem('school_name', schoolInfo.namaSekolah);
                localStorage.setItem('school_code', schoolInfo.kodSekolah);
                localStorage.setItem('center_name', schoolInfo.namaPusat);
                localStorage.setItem('principal_name', schoolInfo.namaPengetua);
                localStorage.setItem('pk6_name', schoolInfo.namaPk6);
                alert("Profil sekolah disimpan!");
            };

            useEffect(() => {
                if (googleSheetUrl) fetchFromGoogleSheet(true);
            }, []);

            const processedData = useMemo(() => {
                return pelajarData.map(p => {
                    const markahSemasa = p.markah && p.markah[selectedExam] ? p.markah[selectedExam] : {};
                    return {
                        ...p,
                        pngk: hitungPNGK(p.markah, selectedExam),
                        gredDetail: Object.entries(markahSemasa).map(([kod, mark]) => ({
                            kod, markah: mark, ...getGred(mark)
                        }))
                    };
                }).sort((a, b) => parseFloat(b.pngk) - parseFloat(a.pngk));
            }, [pelajarData, selectedExam]);

            const dataAnalisisGred = useMemo(() => {
                const data = [
                    { name: 'A', value: 0 }, { name: 'A-', value: 0 }, { name: 'B+', value: 0 }, 
                    { name: 'B', value: 0 }, { name: 'B-', value: 0 }, { name: 'C+', value: 0 },
                    { name: 'C', value: 0 }, { name: 'C-', value: 0 }, { name: 'D+', value: 0 }, 
                    { name: 'D', value: 0 }, { name: 'F', value: 0 },
                ];
                processedData.forEach(p => {
                    p.gredDetail.forEach(g => {
                        const index = data.findIndex(d => d.name === g.gred);
                        if (index !== -1) data[index].value += 1;
                    });
                });
                return data;
            }, [processedData]);

            // Filter pelajar - Menggunakan normalisasi tegar untuk elak isu paparan Netlify
            const filteredStudentsForInput = useMemo(() => {
                if (!inputClass) return [];
                const searchClass = inputClass.trim().toUpperCase();
                return pelajarData.filter(p => p.kelas.trim().toUpperCase() === searchClass);
            }, [pelajarData, inputClass]);

            const filteredStudentsForSemakan = useMemo(() => {
                if (selectedClassFilter === 'Semua Kelas') return processedData;
                const searchClass = selectedClassFilter.trim().toUpperCase();
                return processedData.filter(p => p.kelas.trim().toUpperCase() === searchClass);
            }, [processedData, selectedClassFilter]);

            const getDisplaySubjectsForInput = () => {
                const filter = inputClass.trim().toUpperCase();
                if (filter && KELAS_SUBJEK[filter]) {
                    return SUBJEK_MASTER.filter(s => KELAS_SUBJEK[filter].includes(s.kod));
                }
                return [];
            };

            const getDisplaySubjectsForSemakan = () => {
                const filter = selectedClassFilter.trim().toUpperCase();
                if (filter !== 'SEMUA KELAS' && KELAS_SUBJEK[filter]) {
                    return SUBJEK_MASTER.filter(s => KELAS_SUBJEK[filter].includes(s.kod));
                }
                return SUBJEK_MASTER;
            };

            const handleMarkChange = (studentId, examType, subjectCode, value) => {
                setPelajarData(prevData => prevData.map(p => {
                    if (p.id === studentId) {
                        const updatedMarkah = { ...p.markah };
                        if (!updatedMarkah[examType]) updatedMarkah[examType] = {};
                        updatedMarkah[examType][subjectCode] = value;
                        return { ...p, markah: updatedMarkah };
                    }
                    return p;
                }));
            };

            const renderContent = () => {
                const COLORS = ['#16a34a', '#22c55e', '#2563eb', '#3b82f6', '#60a5fa', '#ca8a04', '#eab308', '#facc15', '#ea580c', '#f97316', '#dc2626'];
                switch (activeTab) {
                    case 'dashboard':
                        return (
                            <div className="space-y-6 animate-enter">
                                <div className="bg-white border border-slate-200 p-4 rounded-xl shadow-sm flex flex-col md:flex-row items-center justify-between gap-4">
                                    <div className="flex items-center space-x-2">
                                        <CalendarDays className="text-slate-500" size={20} />
                                        <span className="text-slate-700 font-medium">Sesi:</span>
                                        <select value={selectedSession} onChange={(e) => setSelectedSession(e.target.value)} className="bg-slate-50 border rounded-lg p-2 font-bold focus:ring-2 focus:ring-blue-500 outline-none">
                                            {SESSION_YEARS.map(year => <option key={year} value={year}>{year}</option>)}
                                        </select>
                                    </div>
                                    <div className="flex items-center space-x-2">
                                        <Filter className="text-slate-500" size={20} />
                                        <span className="text-slate-700 font-medium">Peperiksaan:</span>
                                        <select value={selectedExam} onChange={(e) => setSelectedExam(e.target.value)} className="bg-blue-50 border border-blue-300 text-blue-900 rounded-lg p-2 font-bold focus:ring-2 focus:ring-blue-500 outline-none">
                                            {availableExams.map(type => <option key={type} value={type}>{type}</option>)}
                                        </select>
                                    </div>
                                </div>
                                <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
                                    <KadStatistik tajuk="Jumlah Calon" nilai={pelajarData.length} ikon={User} warna="bg-blue-500" />
                                    <KadStatistik tajuk="Purata PNGK" nilai={(processedData.reduce((acc, curr) => acc + parseFloat(curr.pngk), 0) / (processedData.length || 1)).toFixed(2)} ikon={BarChart3} warna="bg-green-500" />
                                    <KadStatistik tajuk="Lulus Penuh" nilai={`${((processedData.filter(p => parseFloat(p.pngk) >= 2.00).length / (processedData.length || 1)) * 100).toFixed(0)}%`} ikon={Trophy} warna="bg-purple-500" />
                                    <KadStatistik tajuk="Pusat" nilai={schoolInfo.namaPusat.split('/')[1]?.trim() || 'SE0202'} ikon={School} warna="bg-orange-500" />
                                </div>
                                <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
                                    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 h-80">
                                        <ResponsiveContainer width="100%" height="100%">
                                            <LineChart data={processedData.map((d, i) => ({ name: i, pngk: d.pngk }))}>
                                                <CartesianGrid strokeDasharray="3 3" vertical={false} />
                                                <XAxis hide /> <YAxis domain={[0, 4]} /> <Tooltip />
                                                <Line type="monotone" dataKey="pngk" stroke="#3b82f6" strokeWidth={2} dot={false} />
                                            </LineChart>
                                        </ResponsiveContainer>
                                    </div>
                                    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 h-80">
                                        <ResponsiveContainer width="100%" height="100%">
                                            <BarChart data={dataAnalisisGred}>
                                                <CartesianGrid strokeDasharray="3 3" vertical={false} />
                                                <XAxis dataKey="name" /> <YAxis /> <Tooltip />
                                                <Bar dataKey="value" fill="#8b5cf6" radius={[4, 4, 0, 0]} />
                                            </BarChart>
                                        </ResponsiveContainer>
                                    </div>
                                </div>
                            </div>
                        );
                    case 'input':
                        const inputSubjects = getDisplaySubjectsForInput();
                        return (
                            <div className="bg-white rounded-xl shadow-sm border border-slate-100 p-6 animate-enter text-left">
                                <h2 className="text-xl font-bold mb-6 flex items-center gap-2 text-slate-800 font-black tracking-tight"><FileInput className="text-blue-600" /> KEMASUKAN MARKAH</h2>
                                <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                                    <select value={selectedExam} onChange={(e) => setSelectedExam(e.target.value)} className="border p-2.5 rounded-lg bg-slate-50 font-bold outline-none focus:ring-2 focus:ring-blue-500 shadow-sm">
                                        {availableExams.map(exam => <option key={exam} value={exam}>{exam}</option>)}
                                    </select>
                                    <select value={inputClass} onChange={(e) => setInputClass(e.target.value)} className="border p-2.5 rounded-lg bg-slate-50 border-blue-300 font-bold outline-none focus:ring-2 focus:ring-blue-500 text-blue-900 shadow-sm">
                                        <option value="">-- PILIH KELAS --</option>
                                        <option value="6 STANFORD">6 STANFORD</option>
                                        <option value="6 CAMBRIDGE">6 CAMBRIDGE</option>
                                        <option value="6 MANCHESTER">6 MANCHESTER</option>
                                    </select>
                                </div>
                                {inputClass ? (
                                    <>
                                        <div className="overflow-x-auto text-left">
                                            <table className="w-full text-left border-collapse text-sm">
                                                <thead>
                                                    <tr className="bg-slate-100 border-b">
                                                        <th className="p-3 w-16 text-center border-r font-bold">Bil</th>
                                                        <th className="p-3 font-bold border-r">Nama Pelajar</th>
                                                        {inputSubjects.map(s => <th key={s.kod} className="p-3 text-center w-24 font-bold">{s.kod}</th>)}
                                                    </tr>
                                                </thead>
                                                <tbody>
                                                    {filteredStudentsForInput.map((p, idx) => (
                                                        <tr key={p.id} className="border-b hover:bg-slate-50">
                                                            <td className="p-3 text-center border-r">{idx + 1}</td>
                                                            <td className="p-3 font-bold uppercase border-r whitespace-nowrap">{p.nama}</td>
                                                            {inputSubjects.map(s => (
                                                                <td key={s.kod} className="p-2 text-center border-r last:border-r-0">
                                                                    <input type="number" className="w-16 p-1.5 border rounded-md text-center focus:ring-2 focus:ring-blue-500 outline-none" 
                                                                        defaultValue={p.markah[selectedExam]?.[s.kod] || ''}
                                                                        onBlur={(e) => handleMarkChange(p.id, selectedExam, s.kod, e.target.value)} />
                                                                </td>
                                                            ))}
                                                        </tr>
                                                    ))}
                                                    {filteredStudentsForInput.length === 0 && (
                                                        <tr><td colSpan={inputSubjects.length + 2} className="p-8 text-center text-slate-400 italic font-bold">Tiada pelajar dikesan bagi kelas {inputClass}.</td></tr>
                                                    )}
                                                </tbody>
                                            </table>
                                        </div>
                                        {filteredStudentsForInput.length > 0 && (
                                            <div className="mt-6 flex justify-end">
                                                <button onClick={() => alert('Markah berjaya dikemaskini dalam sistem memori.')} className="bg-blue-600 text-white px-8 py-2.5 rounded-lg flex items-center gap-2 font-bold shadow-md hover:bg-blue-700 transition-all uppercase text-sm tracking-widest">
                                                    <Save size={18} /> Simpan Markah {inputClass}
                                                </button>
                                            </div>
                                        )}
                                    </>
                                ) : (
                                    <div className="py-20 text-center text-slate-400 italic font-medium border-2 border-dashed rounded-xl flex flex-col items-center gap-3 text-center">
                                        <User size={40} className="opacity-20" />
                                        Sila pilih kelas untuk memaparkan senarai pelajar.
                                    </div>
                                )}
                            </div>
                        );
                    case 'semakan':
                        const semakanSubs = getDisplaySubjectsForSemakan();
                        return (
                            <div className="bg-white rounded-xl shadow-sm border border-slate-100 p-6 animate-enter text-left">
                                <div className="mb-6 flex gap-4 text-left">
                                    <select value={selectedClassFilter} onChange={(e) => setSelectedClassFilter(e.target.value)} className="border p-2.5 rounded-lg font-bold outline-none focus:ring-2 focus:ring-blue-500 shadow-sm bg-white text-blue-800">
                                        <option value="Semua Kelas">Semua Kelas</option>
                                        <option value="6 STANFORD">6 STANFORD</option>
                                        <option value="6 CAMBRIDGE">6 CAMBRIDGE</option>
                                        <option value="6 MANCHESTER">6 MANCHESTER</option>
                                    </select>
                                </div>
                                <div className="overflow-x-auto text-left">
                                    <table className="w-full text-left text-sm border-collapse">
                                        <thead className="bg-slate-50 text-slate-700">
                                            <tr>
                                                <th className="p-4 font-bold border-b border-r">Nama Pelajar</th>
                                                <th className="p-4 text-center font-bold border-b border-r w-24">PNGK</th>
                                                {semakanSubs.map(s => <th key={s.kod} className="p-4 text-center font-bold border-b border-r last:border-r-0 w-20">{s.kod}</th>)}
                                            </tr>
                                        </thead>
                                        <tbody>
                                            {filteredStudentsForSemakan.map(p => (
                                                <tr key={p.id} className="border-b hover:bg-slate-50 transition-colors text-slate-700">
                                                    <td className="p-4 font-bold uppercase border-r">{p.nama}</td>
                                                    <td className="p-4 text-center font-black text-blue-600 bg-blue-50/30 border-r">{p.pngk}</td>
                                                    {semakanSubs.map(s => {
                                                        const detail = p.gredDetail.find(g => g.kod === s.kod);
                                                        const color = detail?.gred === 'F' ? 'text-red-500' : 'text-slate-700';
                                                        return <td key={s.kod} className={`p-4 text-center text-sm font-bold border-r last:border-r-0 ${color}`}>{detail ? detail.gred : '-'}</td>
                                                    })}
                                                </tr>
                                            ))}
                                            {filteredStudentsForSemakan.length === 0 && (
                                                <tr><td colSpan={semakanSubs.length + 2} className="p-12 text-center text-slate-400 italic">Tiada data untuk dipaparkan.</td></tr>
                                            )}
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        );
                    case 'laporan':
                        const student = pelajarData.find(p => p.id === (selectedStudentId) || pelajarData[0]?.id);
                        const sProcessed = student ? processedData.find(p => p.id === student.id) : null;
                        
                        const getRanks = () => {
                            if (!student) return { classRank: '-', classTotal: '-', formRank: '-', formTotal: '-' };
                            const studentsInForm = processedData;
                            const formRank = studentsInForm.findIndex(p => p.id === student.id) + 1;
                            const studentsInClass = processedData.filter(p => p.kelas.trim().toUpperCase() === student.kelas.trim().toUpperCase());
                            const classRank = studentsInClass.findIndex(p => p.id === student.id) + 1;
                            return { classRank, classTotal: studentsInClass.length, formRank, formTotal: studentsInForm.length };
                        };
                        const ranks = getRanks();

                        return (
                            <div className="flex flex-col md:flex-row gap-6 h-full animate-enter text-left">
                                <div className="w-full md:w-1/3 bg-white p-4 rounded-xl border no-print overflow-y-auto shadow-sm" style={{ maxHeight: 'calc(100vh - 160px)' }}>
                                    <h3 className="font-black mb-4 flex items-center gap-2 border-b pb-2 text-blue-700 uppercase tracking-tight"><User size={18}/> PILIH PELAJAR</h3>
                                    <div className="space-y-1">
                                        {pelajarData.map(p => (
                                            <button key={p.id} onClick={() => setSelectedStudentId(p.id)} className={`w-full text-left p-3 rounded-lg text-sm transition-all ${selectedStudentId === p.id ? 'bg-blue-600 text-white shadow-md font-bold' : 'hover:bg-slate-100'}`}>
                                                <div className="truncate uppercase font-bold">{p.nama}</div>
                                                <div className={`text-[10px] ${selectedStudentId === p.id ? 'text-blue-100' : 'text-slate-400'}`}>{p.angkaGiliran}</div>
                                            </button>
                                        ))}
                                    </div>
                                </div>
                                <div className="w-full md:w-2/3 bg-white p-8 rounded-xl border relative shadow-lg print:shadow-none overflow-y-auto">
                                    <div className="absolute top-6 right-6 flex gap-2 no-print">
                                        <button onClick={handleDownloadPDF} className="bg-green-600 text-white px-4 py-2 rounded-lg flex items-center gap-2 font-bold shadow-sm hover:bg-green-700 transition-all"><Download size={16}/>PDF</button>
                                        <button onClick={() => window.print()} className="bg-blue-600 text-white px-4 py-2 rounded-lg flex items-center gap-2 font-bold shadow-sm hover:bg-blue-700 transition-all"><Printer size={16}/>Cetak</button>
                                    </div>
                                    {student && (
                                        <div id="laporan-untuk-dicetak" className="p-4 bg-white text-center">
                                            <div className="text-center mb-8 border-b-2 border-slate-800 pb-6 text-center">
                                                <div className="flex justify-center mb-4">
                                                    <img src="logo.jpg" alt="Logo SMK Salaping" className="w-24 h-24 object-contain" onError={(e) => e.target.src='https://via.placeholder.com/100?text=LOGO'} />
                                                </div>
                                                <h1 className="text-2xl font-bold uppercase tracking-tight leading-tight">{schoolInfo.namaSekolah}</h1>
                                                <p className="text-slate-500 uppercase tracking-widest text-xs font-black">Unit Tingkatan Enam</p>
                                                <h2 className="text-xl font-bold mt-6 uppercase text-blue-900 underline decoration-2">Slip Keputusan {selectedExam}</h2>
                                                <p className="text-sm font-bold uppercase mt-1">Sesi Akademik {selectedSession}</p>
                                            </div>
                                            <div className="grid grid-cols-2 gap-x-8 gap-y-4 mb-8 text-sm uppercase text-left">
                                                <div><p className="text-slate-500 text-[10px] font-bold mb-1">Nama Calon</p><p className="font-bold text-lg leading-tight">{student.nama}</p></div>
                                                <div className="text-right"><p className="text-slate-500 text-[10px] font-bold mb-1">Angka Giliran</p><p className="font-bold text-lg font-mono leading-tight">{student.angkaGiliran}</p></div>
                                                <div><p className="text-slate-500 text-[10px] font-bold mb-1">No. Kad Pengenalan</p><p className="font-bold tracking-widest">{student.ic || '000000-00-0000'}</p></div>
                                                <div className="text-right"><p className="text-slate-500 text-[10px] font-bold mb-1">Kelas</p><p className="font-bold">{student.kelas}</p></div>
                                                <div className="pt-2 border-t border-slate-100"><p className="text-slate-500 text-[10px] font-bold mb-1 text-blue-600">Kedudukan Dalam Kelas</p><p className="font-black text-xl text-blue-700">{ranks.classRank} / {ranks.classTotal}</p></div>
                                                <div className="pt-2 border-t border-slate-100 text-right"><p className="text-slate-500 text-[10px] font-bold mb-1 text-indigo-600">Kedudukan Dalam Tingkatan</p><p className="font-black text-xl text-indigo-700">{ranks.formRank} / {ranks.formTotal}</p></div>
                                            </div>
                                            <table className="w-full border-2 border-slate-800 mb-8 text-sm border-collapse">
                                                <thead className="bg-slate-100">
                                                    <tr className="border-b-2 border-slate-800 font-bold uppercase text-[10px]">
                                                        <th className="p-3 text-left border-r border-slate-800 w-16">Kod</th>
                                                        <th className="p-3 text-left border-r border-slate-800">Mata Pelajaran</th>
                                                        <th className="p-3 text-center border-r border-slate-800 w-20">Markah</th>
                                                        <th className="p-3 text-center border-r border-slate-800 w-16">Gred</th>
                                                        <th className="p-3 text-center w-20">PNGS</th>
                                                    </tr>
                                                </thead>
                                                <tbody>
                                                    {(KELAS_SUBJEK[student.kelas.trim().toUpperCase()] || []).map((kod, i) => {
                                                        const gredInfo = sProcessed?.gredDetail.find(g => g.kod === kod) || { kod, markah: '-', gred: '-', pngs: 0.00 };
                                                        const subName = SUBJEK_MASTER.find(s => s.kod === kod)?.nama || 'Subjek';
                                                        return (
                                                            <tr key={i} className="border-b border-slate-300 text-left">
                                                                <td className="p-3 border-r border-slate-300 font-mono text-center font-bold text-slate-700">{kod}</td>
                                                                <td className="p-3 border-r border-slate-300 font-medium text-slate-800">{subName}</td>
                                                                <td className="p-3 border-r border-slate-300 text-center font-bold text-slate-700">{gredInfo.markah}</td>
                                                                <td className="p-3 border-r border-slate-300 text-center font-black text-slate-800">{gredInfo.gred}</td>
                                                                <td className="p-3 text-center font-mono font-black text-blue-800">{gredInfo.pngs.toFixed(2)}</td>
                                                            </tr>
                                                        );
                                                    })}
                                                </tbody>
                                                <tfoot className="bg-slate-50 font-bold border-t-2 border-slate-800 uppercase">
                                                    <tr><td colSpan="4" className="p-4 text-right border-r border-slate-800 font-black tracking-tight">PNGK PEPERIKSAAN SEMASA</td><td className="p-4 text-center text-blue-700 text-2xl font-black">{sProcessed?.pngk || '0.00'}</td></tr>
                                                </tfoot>
                                            </table>
                                            <div className="mb-8 text-left">
                                                <h3 className="text-[10px] font-black text-slate-700 uppercase mb-3 border-b-2 border-slate-200 pb-1">Rumusan PNGK Keseluruhan</h3>
                                                <div className="flex flex-row gap-1 justify-between overflow-x-auto">
                                                    {FULL_EXAM_LIST.map((exam) => (
                                                        <div key={exam} className="border border-slate-200 p-1.5 rounded bg-slate-50 flex flex-col items-center flex-1 shadow-sm min-w-0">
                                                            <span className="text-[5.5px] font-black text-slate-400 uppercase leading-none mb-1 text-center truncate w-full">{exam}</span>
                                                            <span className="font-mono text-[10px] font-black text-blue-800">{hitungPNGK(student.markah, exam)}</span>
                                                        </div>
                                                    ))}
                                                </div>
                                            </div>
                                            <div className="mt-20 flex justify-between px-4">
                                                <div className="text-center border-t border-slate-400 w-48 pt-2 text-[9px] uppercase font-bold text-slate-500 italic">Tandatangan Guru Tingkatan</div>
                                                <div className="text-center border-t border-slate-400 w-48 pt-2 text-[9px] uppercase font-bold text-slate-800 leading-tight text-center">Tandatangan Pengetua<br/><span className="text-[10px] font-black uppercase tracking-tighter">{schoolInfo.namaPengetua}</span></div>
                                            </div>
                                        </div>
                                    )}
                                </div>
                            </div>
                        );
                    case 'analisis':
                        const subjectAnalysisData = SUBJEK_MASTER.map(s => {
                            const scores = pelajarData.map(p => p.markah[selectedExam]?.[s.kod]).filter(m => m !== undefined && m !== '');
                            if (scores.length === 0) return { kod: s.kod, nama: s.nama, gpmp: "0.00", count: 0 };
                            const totalPointer = scores.reduce((acc, curr) => acc + getGred(curr).pngs, 0);
                            return { kod: s.kod, nama: s.nama, gpmp: (totalPointer / scores.length).toFixed(2), count: scores.length };
                        });

                        return (
                            <div className="space-y-6 animate-enter text-left">
                                <div className="flex flex-col md:flex-row justify-end gap-4">
                                    <select value={selectedExam} onChange={(e) => setSelectedExam(e.target.value)} className="border-2 border-blue-100 rounded px-3 py-2 bg-white text-sm font-bold text-blue-700 outline-none shadow-sm">{availableExams.map(type => <option key={type} value={type}>{type}</option>)}</select>
                                </div>
                                <div className="grid grid-cols-1 md:grid-cols-2 gap-6 text-center">
                                    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 text-center"><h3 className="text-lg font-bold text-slate-800 mb-4 font-black uppercase tracking-tight">Taburan Gred ({selectedExam})</h3><div className="h-72"><ResponsiveContainer width="100%" height="100%"><PieChart><Pie data={dataAnalisisGred.filter(d => d.value > 0)} cx="50%" cy="50%" innerRadius={60} outerRadius={100} fill="#8884d8" paddingAngle={5} dataKey="value" label>{dataAnalisisGred.map((entry, index) => (<Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />))}</Pie><Tooltip /><Legend /></PieChart></ResponsiveContainer></div></div>
                                    <div className="bg-white p-6 rounded-xl shadow-sm border border-slate-100 text-left"><h3 className="text-lg font-bold text-slate-800 mb-4 font-black uppercase tracking-tight">GPMP Mengikut Subjek</h3><div className="h-72"><ResponsiveContainer width="100%" height="100%"><BarChart data={subjectAnalysisData} layout="vertical" margin={{ left: 20 }}><CartesianGrid strokeDasharray="3 3" horizontal={true} vertical={false} /><XAxis type="number" domain={[0, 4.0]} fontSize={10} /><YAxis dataKey="kod" type="category" width={40} fontSize={12} fontStyle="bold" /><Tooltip /> <Bar dataKey="gpmp" fill="#3b82f6" radius={[0, 4, 4, 0]} barSize={25} /></BarChart></ResponsiveContainer></div></div>
                                </div>
                            </div>
                        );
                    case 'pencapaian':
                        const topStudents = [...processedData].filter(p => parseFloat(p.pngk) > 0).slice(0, 10);
                        return (
                            <div className="bg-white rounded-xl shadow-sm border border-slate-100 overflow-hidden animate-enter text-left text-center">
                                <div className="p-6 bg-gradient-to-r from-blue-600 to-indigo-700 text-white flex justify-between items-center shadow-lg"><div><h2 className="text-2xl font-bold flex items-center gap-3 uppercase font-black tracking-tight"><Trophy className="text-yellow-300" /> Senarai Pelajar Terbaik</h2><p className="text-blue-100 mt-1 uppercase text-xs font-bold tracking-widest">{selectedExam}</p></div><select value={selectedExam} onChange={(e) => setSelectedExam(e.target.value)} className="bg-blue-800 text-white border border-blue-600 rounded px-3 py-1 text-sm font-bold outline-none">{availableExams.map(type => <option key={type} value={type}>{type}</option>)}</select></div>
                                <div className="p-6">{topStudents.length > 0 ? topStudents.map((pelajar, index) => (<div key={pelajar.id} className="flex items-center p-4 mb-4 bg-slate-50 rounded-lg border-2 border-slate-100 hover:shadow-md transition-all transform hover:-translate-y-1"><div className={`w-12 h-12 flex items-center justify-center rounded-full text-xl font-black mr-6 ${index === 0 ? 'bg-yellow-100 text-yellow-600 border-2 border-yellow-400' : index === 1 ? 'bg-gray-200 text-gray-600 border-2 border-gray-400' : index === 2 ? 'bg-orange-100 text-orange-600 border-2 border-orange-400' : 'bg-white text-slate-600 border border-slate-200'}`}>{index + 1}</div><div className="flex-1 text-left"><h3 className="text-lg font-black text-slate-800 uppercase tracking-tight leading-none mb-1">{pelajar.nama}</h3><p className="text-xs text-slate-500 font-bold">{pelajar.kelas} • <span className="font-mono text-xs">{pelajar.angkaGiliran}</span></p></div><div className="text-right text-left"><div className="text-3xl font-black text-blue-600">{pelajar.pngk}</div><div className="text-[10px] text-slate-400 uppercase font-bold tracking-widest">PNGK</div></div></div>)) : (<div className="py-24 text-center text-slate-400 italic font-medium">Tiada data pencapaian untuk ujian ini.</div>)}</div>
                            </div>
                        );
                    case 'tetapan':
                        return (
                            <div className="max-w-4xl mx-auto space-y-6 animate-enter text-left mb-20">
                                <div className="bg-white p-8 rounded-xl border shadow-sm text-left"><h2 className="text-xl font-bold mb-6 flex items-center gap-2 text-slate-800 border-b pb-3 font-black uppercase tracking-tight"><School size={22} className="text-blue-600" /> Profil Sekolah</h2><div className="grid grid-cols-1 md:grid-cols-2 gap-6 text-left"><div className="col-span-1 md:col-span-2 text-left"><label className="block text-[10px] font-black text-slate-500 uppercase mb-1">Nama Sekolah</label><input type="text" value={schoolInfo.namaSekolah} onChange={e => setSchoolInfo({...schoolInfo, namaSekolah: e.target.value})} className="w-full p-2.5 border-2 rounded-lg uppercase font-bold focus:border-blue-500 outline-none" /></div><div className="text-left"><label className="block text-[10px] font-black text-slate-500 uppercase mb-1">Kod Sekolah</label><input type="text" value={schoolInfo.kodSekolah} onChange={e => setSchoolInfo({...schoolInfo, kodSekolah: e.target.value})} className="w-full p-2.5 border-2 rounded-lg uppercase font-bold focus:border-blue-500 outline-none" /></div><div className="text-left"><label className="block text-[10px] font-black text-slate-500 uppercase mb-1">Nama Pusat Peperiksaan</label><input type="text" value={schoolInfo.namaPusat} onChange={e => setSchoolInfo({...schoolInfo, namaPusat: e.target.value})} className="w-full p-2.5 border-2 rounded-lg uppercase font-bold focus:border-blue-500 outline-none" /></div><div className="text-left"><label className="block text-[10px] font-black text-slate-500 uppercase mb-1">Nama Pengetua</label><input type="text" value={schoolInfo.namaPengetua} onChange={e => setSchoolInfo({...schoolInfo, namaPengetua: e.target.value})} className="w-full p-2.5 border-2 rounded-lg uppercase font-bold focus:border-blue-500 outline-none" /></div><div className="text-left"><label className="block text-[10px] font-black text-slate-500 uppercase mb-1">Nama PK Tingkatan 6</label><input type="text" value={schoolInfo.namaPk6} onChange={e => setSchoolInfo({...schoolInfo, namaPk6: e.target.value})} className="w-full p-2.5 border-2 rounded-lg uppercase font-bold focus:border-blue-500 outline-none" /></div></div><div className="mt-6 flex justify-end"><button onClick={saveSchoolSettings} className="bg-blue-600 text-white px-6 py-2 rounded-lg flex items-center gap-2 font-bold hover:bg-blue-700 transition-all shadow-md"><Save size={18} /> Simpan Profil</button></div></div>
                                <div className="bg-white p-8 rounded-xl border shadow-sm text-left"><h2 className="text-xl font-bold mb-6 flex items-center gap-2 text-slate-800 border-b pb-3 font-black uppercase tracking-tight"><Database size={22} className="text-blue-600" /> Tetapan Pangkalan Data</h2><div className="space-y-6 text-left"><div className="bg-blue-50 p-4 rounded-lg border-l-4 border-blue-600 text-sm text-blue-800 shadow-sm"><p className="font-bold flex items-center mb-2 font-black uppercase tracking-tight"><FileSpreadsheet size={16} className="mr-2" /> Format CSV Pelbagai Ujian</p><p className="mb-2">Gunakan format lajur <code>NamaUjian_KodSubjek</code> (Contoh: <code>Ujian Setara 1_900</code>).</p></div><div className="grid gap-4 text-left"><div><label className="block text-sm font-bold mb-2">Muat Naik CSV (Komputer)</label><input type="file" accept=".csv" onChange={handleLocalFileUpload} className="w-full text-sm border-2 border-dashed p-4 rounded-lg bg-slate-50 cursor-pointer hover:bg-slate-100 transition-colors" /></div><div className="py-4 flex items-center gap-4 text-center"><div className="h-px bg-slate-200 flex-1"></div><span className="text-xs text-slate-400 font-bold uppercase tracking-widest">Atau</span><div className="h-px bg-slate-200 flex-1"></div></div><div><label className="block text-sm font-bold mb-2">Pautan Google Sheets (CSV)</label><div className="flex gap-2"><input type="text" placeholder="Tampal link CSV..." className="flex-1 border-2 p-2.5 rounded-lg focus:border-blue-500 outline-none shadow-inner text-left" value={googleSheetUrl} onChange={e => setGoogleSheetUrl(e.target.value)} /><button onClick={() => fetchFromGoogleSheet(false)} className="bg-green-600 text-white px-5 py-2 rounded-lg flex items-center gap-2 font-bold shadow-md hover:bg-green-700 transition-all"><LinkIcon size={18}/> Muat</button></div></div></div></div></div>
                            </div>
                        );
                    default: return null;
                }
            };

            return (
                <div className="flex h-screen bg-slate-50 text-slate-900 font-sans font-medium overflow-hidden">
                    <aside className={`fixed lg:static inset-y-0 left-0 z-30 w-64 bg-slate-900 text-slate-300 transform transition-transform duration-200 ${isSidebarOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'} shadow-2xl`}>
                        <div className="h-20 flex items-center px-6 bg-slate-950 border-b border-slate-800 shadow-lg"><School className="w-10 h-10 text-blue-500 mr-3" /><div><h1 className="font-black text-white text-lg leading-tight tracking-tight">SAP STPM</h1><p className="text-[10px] text-slate-500 font-black uppercase tracking-widest leading-none">Salaping Edition</p></div></div>
                        <nav className="p-4 space-y-1 text-left mt-2 overflow-y-auto max-h-[calc(100vh-160px)]">
                            {MENU_ITEMS.map(item => (
                                <button key={item.id} onClick={() => { setActiveTab(item.id); if (window.innerWidth < 1024) setSidebarOpen(false); }} className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all duration-200 ${activeTab === item.id ? 'bg-blue-600 text-white shadow-xl scale-[1.02]' : 'hover:bg-slate-800 hover:text-white'}`}><item.icon size={20} /><span className="font-bold">{item.label}</span></button>
                            ))}
                        </nav>
                        <div className="absolute bottom-0 w-full p-4 border-t border-slate-800 bg-slate-900 text-left"><div className="flex items-center space-x-3 opacity-80"><div className="w-10 h-10 rounded-full bg-blue-500 flex items-center justify-center text-white font-black text-sm uppercase">AD</div><div className="flex-1"><p className="text-xs font-black text-white uppercase tracking-tighter">Admin Sistem</p><p className="text-[10px] text-green-500 font-black uppercase">Aktif</p></div></div></div>
                    </aside>
                    <div className="flex-1 flex flex-col h-screen overflow-hidden text-center bg-slate-50">
                        <header className="h-16 bg-white border-b border-slate-200 flex items-center justify-between px-6 z-10 no-print shadow-sm">
                            <button onClick={() => setSidebarOpen(!isSidebarOpen)} className="p-2 lg:hidden rounded-lg hover:bg-slate-100 transition-all"><Menu /></button>
                            <h2 className="text-lg font-black text-slate-700 uppercase tracking-tighter">{MENU_ITEMS.find(i => i.id === activeTab)?.label}</h2>
                            <div className="flex items-center gap-4">
                                {googleSheetUrl && (<button onClick={() => fetchFromGoogleSheet(false)} className={`flex items-center gap-2 text-[10px] bg-blue-50 text-blue-600 px-4 py-2 rounded-full font-black hover:bg-blue-100 shadow-sm transition-all ${isLoading ? 'opacity-50' : ''}`}><RefreshCw size={12} className={isLoading ? "animate-spin" : ""} /> KEMASKINI DATA</button>)}
                                <div className="text-right hidden sm:block leading-none"><p className="text-[9px] uppercase text-slate-400 font-black tracking-widest leading-none mb-1">SESI AKADEMIK</p><p className="text-sm font-black text-blue-700 leading-none">{selectedSession}</p></div>
                                <div className="h-8 w-px bg-slate-200 hidden sm:block"></div>
                                <button className="flex items-center space-x-2 text-xs text-slate-600 hover:text-blue-600 font-black uppercase tracking-tight bg-slate-50 px-3 py-1.5 rounded-lg border border-slate-200 shadow-inner"><span>{schoolInfo.kodSekolah}</span><ChevronDown size={14} /></button>
                            </div>
                        </header>
                        <main className="flex-1 overflow-y-auto p-6 bg-slate-50/50">{renderContent()}</main>
                    </div>
                </div>
            );
        }

        const root = createRoot(document.getElementById('root'));
        root.render(<React.StrictMode><App /></React.StrictMode>);
    </script>
</body>
</html>
