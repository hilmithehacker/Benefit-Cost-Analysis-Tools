<div align="center">

# 📊 Infrastructure Benefit-Cost Analysis (BCA) Engine
### *Decision Support System for Public Investment & Public-Private Partnerships (KPBU)*

<p align="center">
  <img src="https://img.shields.io/badge/REACT-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TAILWIND_CSS-3.x-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/CHART.JS-4.x-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/EXCEL_EXPORT-SHEETJS-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/PDF_REPORT-HTML2PDF-E0234E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" />
</p>

<p align="center">
  <b>A comprehensive, browser-based financial and economic evaluation engine designed for urban planners, regional economists, and infrastructure project managers to evaluate feasibility under KPBU/PPP financing schemes.</b>
</p>

---

</div>

## 🌐 Live Interactive Dashboard

Access the production engine directly in your browser:
👉 **[Launch BCA Engine Live](https://hilmithehacker.github.io/Benefit-Cost-Analysis-Tools/)**

---

## 📈 Financial & Economic Metrics Computed

The engine computes rigorous discounted cash-flow indicators across dynamic concession horizons (10 to 50 years):

| Metric | Full Name | Regulatory Benchmark | Formula / Logic |
|---|---|---|---|
| **NPV** | Net Present Value | $> 0$ (Layak Secara Finansial) | $NPV = \sum_{t=0}^{N} \frac{B_t - C_t}{(1 + r)^t}$ |
| **BCR** | Benefit-Cost Ratio | $> 1.0$ (Manfaat Melebihi Biaya) | $BCR = \frac{\sum \frac{B_t}{(1 + r)^t}}{\sum \frac{C_t}{(1 + r)^t}}$ |
| **FIRR** | Financial Internal Rate of Return | $>$ WACC / Discount Rate | Tingkat diskonto saat $NPV_{financial} = 0$ |
| **EIRR** | Economic Internal Rate of Return | $> 10\%$ (Standar Bappenas/World Bank) | Tingkat diskonto mempertimbangkan dampak sosial-ekonomi |
| **PP** | Payback Period | $<$ Periode Konsesi | Waktu pemulihan total belanja modal (CAPEX) |

---

## 🏛️ Skema Pembiayaan Infrastruktur (KPBU / PPP)

The engine models complex public-private partnership capital structures:

1. **User Charge (Tarif Pengguna)**: Pemulihan investasi bertumpu pada tarif riil pengguna jalan tol, air minum, atau transportasi massal.
2. **Availability Payment (AP / Pembayaran Ketersediaan Layanan)**: Pemerintah menjamin pembayaran berkala kepada Badan Usaha Pelaksana berdasarkan performa ketersediaan infrastruktur.
3. **Viability Gap Fund (VGF / Dukungan Kelayakan)**: Simulasi porsi bantuan fiskal APBN/APBD untuk mendongkrak kelayakan finansial proyek strategis.
4. **Analisis Sensitivitas Multidimensi**:
   - Skenario kenaikan biaya konstruksi (*Cost Overrun*: +10%, +20%).
   - Skenario penurunan pendapatan tarif (*Revenue Shortfall*: -10%, -20%).
   - Skenario kenaikan suku bunga pinjaman (*Interest Rate Spikes*).

---

## 💻 Fitur Sistem

- 📊 **Visualisasi Interaktif**: Grafik kumulatif arus kas (Cash Flow Waterfall), kurva pengembalian modal, dan diagram struktur biaya.
- 📑 **Export Berkas Komprehensif**:
  - Export laporan PDF formal berstandar kajian kelayakan (Feasibility Study).
  - Export buku kerja Microsoft Excel (`.xlsx`) lengkap dengan tabel formula arus kas tahunan.
- ⚡ **Zero-Install Client**: Berjalan 100% pada peramban web modern tanpa memerlukan database backend atau instalasi server rumit.

---

## 🚀 Cara Menjalankan Secara Lokal

Cukup buka file `index.html` langsung di Google Chrome atau Microsoft Edge:
```bash
# Clone repositori
git clone https://github.com/hilmithehacker/Benefit-Cost-Analysis-Tools.git
cd Benefit-Cost-Analysis-Tools

# Buka dashboard
start index.html
```

---

<div align="center">
  <b>Developed by <a href="https://github.com/hilmithehacker">@hilmithehacker</a></b><br/>
  <i>Computational Decision Support Systems for Urban & Regional Infrastructure.</i>
</div>
