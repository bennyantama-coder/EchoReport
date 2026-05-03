# Echo Report Professional v33 - MM Input + Tolerant Parsing

Perubahan v33:
- Input dimensi utama sekarang dalam mm:
  - Aorta, LA, LV EDD, LV ESD, IVSD, IVSS, LVPW Diastolic, TAPSE.
- Tidak perlu menulis titik/koma untuk nilai dimensi: isi 65, 42, 12, dst.
- RWT otomatis memakai formula: (2 x LVPW Diastolic) / LV EDD dengan satuan mm.
- Valve parsing lebih toleran:
  - VC 0.5, VC=0.5, mr vc:0.5, vena contracta 0.5
  - PHT 250, pht:250, pressure half time 250
  - Vmax 3.2, vmax=3.2, 3.2 m/s
  - MVA VTI 1.2 + planimetri 1.4 dihitung rerata untuk grading MS.
- Generate tetap memakai template Word asli.

Upload semua file ke root repo, replace file lama, commit, hapus PWA lama, lalu install ulang dari Safari.
