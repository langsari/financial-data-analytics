# Master Document: Technology Sector Analysis & Comparison

**IDX Composite / IDXTECHNO (อินโดนีเซีย) vs. SET Index / SET Tech (ไทย)**

สถานะเอกสาร: ฉบับร่าง (Draft) | ช่วงข้อมูล: 1 ม.ค. – 11 ธ.ค. 2026 (ข้อมูล ณ 13 ธ.ค. 2026) | ความถี่: รายวัน

## บทสรุปผู้บริหาร

ปี 2026 กลุ่มเทคโนโลยีของสองตลาดเคลื่อนไหวสวนทางกัน: IDXTECHNO ลง 57.95% นับจากต้นปีถึง 9 ธ.ค. ขณะที่ SET Index ขึ้น 14.0% ณ 11 ธ.ค. จากระดับสิ้นปี 2025 ที่ 1,259.67 จุด

IDXTECHNO แย่กว่าดัชนีตลาดรวม IHSG (−39.14%) ส่วนฝั่งไทยพึ่งหุ้นน้ำหนักมากอย่าง DELTA และวัฏจักร AI data center เอกสารนี้ใช้โครงสร้าง 6 ส่วน (โครงสร้างตลาด, ตลาดรวมเทียบเทคโนโลยี, EDA, Diagnostic, Predictive, หุ้นน้ำหนักมาก) ผลวิเคราะห์ราคารายวัน (2 ม.ค. 2025 – 11 ธ.ค. 2026, รันด้วย `analysis.py`) พบว่า IDXTECHNO ผันผวนและเสียหายหนักกว่า SET Tech: ความผันผวน 38.8% ต่อปี และ Max Drawdown −66.7% เทียบกับ 35.7% และ −40.3% ส่วนโมเดล ARIMA ไม่ชนะวิธีใช้ราคาเมื่อวานในทั้งสองดัชนี

## ส่วนที่ 1 โครงสร้างตลาดและจำนวนหุ้น

| ตลาด | ทั้งตลาด | กลุ่มเทคโนโลยี | สัดส่วนโดยประมาณ |
| --- | --- | --- | --- |
| อินโดนีเซีย (IDX) | IHSG 881 หุ้นตั้งแต่ 2 พ.ย. 2026 (เดิม 963 หุ้น ก่อนถอดหุ้นกระจุกตัว HSC 82 ตัว) | IDXTECHNO 33 หุ้น (ก.ค. 2023 จำนวนเปลี่ยนตามเวลา) | ≈ 3.7% (คนละวันที่) |
| ไทย (SET) | 638 บริษัทจดทะเบียน (ธ.ค. 2025) | 29 หุ้นขึ้นไป: ICT 24 + ETRON 5 (รายชื่อบางส่วน) | ≈ 4.5% ขึ้นไป |

รายละเอียดกลุ่มเทคโนโลยีของ SET: ICT 24 รายการ (หุ้นสามัญ 22 ตัว และกองทุนโครงสร้างพื้นฐาน DIF, JASIF) ส่วน ETRON 5 ตัว คือ CCET, DELTA, HANA, KCE, METCO หน้าดัชนี TECH ของ SET แสดง CCET, DELTA, HANA, KCE ในกลุ่ม ETRON ([SET](https://www.set.or.th/en/market/index/set/tech)) จำนวนหุ้นรวม รายชื่อ และ METCO มาจากเอกสารประกอบของอาจารย์ ยังไม่ได้ตรวจซ้ำกับแหล่งทางการ จำนวนหุ้น IHSG มาจาก [Katadata](https://katadata.co.id/finansial/bursa/6ae7d61e7563e/daftar-lengkap-82-saham-dikeluarkan-dari-bobot-ihsg-berlaku-mulai-hari-ini) และ [KAF Sekuritas](https://www.kafsekuritas.co.id/id/post/ipo-anthropic-2026-dan-dampaknya-ke-saham-data-center-indonesia-analisis-lengkap-per-17-november-20)

## ส่วนที่ 2 ตลาดรวมเทียบกับกลุ่มเทคโนโลยี (ผลตอบแทนปี 2026)

| ตัวชี้วัด | IDXTECHNO | SET Tech | IDX Composite | SET Index |
| --- | --- | --- | --- | --- |
| ระดับปิดล่าสุด | 3,923.87 (11 ธ.ค.) | 434.16 (11 ธ.ค.) | 5,194.49 (11 ธ.ค.) | 1,436.03 (11 ธ.ค.) |
| ผลตอบแทนสะสมจากต้นปี | −57.95% (ถึง 9 ธ.ค.) | – | −39.14% (ถึง 9 ธ.ค.) | +14.0% (จาก 1,259.67) |
| เส้นทางระหว่างปี | 9,570 (27 ม.ค.) → 6,511 (6 ก.ค.) → 4,187 (4 ธ.ค.) → 3,924 (11 ธ.ค.); สูงสุดของช่วงข้อมูล 2025–2026 คือ 11,789.47 | – | – | +26.3% ณ สิ้น มิ.ย. (1,591.24); +16.8% ณ สิ้น พ.ย. (1,470.67) |

ที่มา: [IDXTECHNO ต้นปี](https://twelvedata.com/markets/390777/stock/idx/idxtechno/historical-data), [IDXTECHNO 4 ธ.ค.](https://id.tradingview.com/news/kontan:5a7eca35e87ea:0/), [IDXTECHNO สะสมปี](https://www.koranmanado.co.id/saham-teknologi-indonesia-anjlok-2026), [IDXTECHNO 6 ก.ค.](https://swa.co.id/read/474628/indeks-saham-teknologi-menguat-ke-level-6511-kiwoom-sekuritas-cermati-prospeknya), [IHSG 8 ธ.ค.](https://www.mediakompeten.co.id/ihsg-melemah-09-desember-2026), [SET Tech](https://www.set.or.th/en/market/index/set/tech), [SET 11 ธ.ค.](https://finance.yahoo.com/quote/%5ESET.BK/history/), [SET สิ้นปี 2025](https://mondovisione.com/media-and-resources/news/set-market-report-for-december-and-full-year-2025-202618/), [SET มิ.ย.](https://www.set.or.th/en/market/news-and-alert/newsdetails?id=105354000&symbol=SET&t=SET+News+%3A+SET+market+report+for+June+2026), [SET พ.ย.](https://www.kaohooninternational.com/markets/596100) คำนวณ SET Index +14.0% = 1,436.03 ÷ 1,259.67 − 1 ช่อง – คือยังไม่พบตัวเลขที่ตรวจสอบได้

อินโดนีเซีย: IDXTECHNO ลงหนักกว่า IHSG ราว 19 จุดเปอร์เซ็นต์ ไทย: ตลาดรวมบวก SET Tech ปิด 434.16 จุด (−2.52% ในวันที่ 11 ธ.ค.) รายงานของ SET ระบุว่ากลุ่มเทคโนโลยีนำตลาดสะสมถึงสิ้น ก.ย. แต่รายงานเดือน พ.ย. ระบุว่ากลุ่มที่นำสะสมคืออุตสาหกรรม ทรัพยากร และการเงิน ([ก.ย.](https://mondovisione.com/media-and-resources/news/set-market-report-for-september-2026-2026108), [พ.ย.](https://www.kaohooninternational.com/markets/596100))

## ส่วนที่ 3 การวิเคราะห์เชิงสำรวจ (EDA)

**3.1 ระบบจัดหมวดอุตสาหกรรม** (จากเอกสารประกอบของอาจารย์)

| รายการ | SET | IDX (IDX-IC) |
| --- | --- | --- |
| จำนวนระดับ | 2 ระดับ: 8 กลุ่มอุตสาหกรรม → 28 หมวด | 4 ระดับ: 12 เซกเตอร์ → 35 ซับเซกเตอร์ → 69 อุตสาหกรรม → 130 ซับอุตสาหกรรม |
| เทคโนโลยี | 1 กลุ่ม (TECH) มี 2 หมวด คือ ICT และ ETRON (7.1% ของหมวดทั้งหมด) | เซกเตอร์เทคโนโลยี (IDXTECHNO) |

ผลต่อการเปรียบเทียบ: SET Tech รวมอิเล็กทรอนิกส์ที่เน้นส่งออก ส่วน IDXTECHNO เน้นแพลตฟอร์มดิจิทัลและศูนย์ข้อมูล จึงไม่ใช่ธุรกิจชนิดเดียวกัน ต้องตีความผลเทียบอย่างระมัดระวัง

**3.2 สถิติเชิงพรรณนา** (ราคาปิดรายวัน 2 ม.ค. 2025 – 11 ธ.ค. 2026 ผลจาก `analysis.py`)

| ตัวชี้วัด | IDXTECHNO | SET Tech | IDX Composite | SET Index |
| --- | --- | --- | --- | --- |
| จำนวนวันทำการ | 464 | 471 | 464 | 470 |
| ค่าเฉลี่ย | 7,532.17 | 467.50 | 7,048.80 | 1,366.72 |
| มัธยฐาน | 7,136.11 | 455.15 | 7,035.11 | 1,316.60 |
| สูงสุด | 11,789.47 | 722.98 | 9,134.70 | 1,652.97 |
| ต่ำสุด | 3,923.87 | 251.42 | 4,904.29 | 1,062.78 |
| ส่วนเบี่ยงเบนมาตรฐานของราคา | 1,982.63 | 125.97 | 1,016.37 | 162.44 |
| ผลตอบแทนรวมทั้งช่วง | −3.13% | +15.70% | −27.48% | +4.07% |
| ผลตอบแทนเฉลี่ยรายวัน | 0.023% | 0.056% | −0.057% | 0.015% |
| ความผันผวนรายวัน | 2.44% | 2.25% | 1.60% | 1.11% |
| ความผันผวนต่อปี | 38.77% | 35.69% | 25.33% | 17.66% |
| Max Drawdown | −66.72% | −40.34% | −46.31% | −23.59% |
| Skewness | −0.095 | 0.173 | −1.142 | −0.184 |
| Excess kurtosis | 5.25 | 1.52 | 9.03 | 2.38 |
| วันที่ขึ้นแรงสุด | +9.84% | +7.90% | +7.57% | +4.21% |
| วันที่ลงแรงสุด | −12.71% | −9.73% | −11.57% | −5.59% |

ข้อสังเกต

- ผลตอบแทนรวมในตารางเป็นของทั้งช่วง 2 ปี ไม่ใช่ตั้งแต่ต้นปี 2026 (ตัวเลขตั้งแต่ต้นปีอยู่ในส่วนที่ 2) IDXTECHNO ขึ้นไปสูงสุด 11,789 ก่อนตกลงมาเหลือ 3,924 จึงเหลือผลตอบแทนรวมเกือบศูนย์ (−3.13%) แต่ Max Drawdown ลึกที่สุด (−66.7%)
- ดัชนีเทคโนโลยีผันผวนกว่าดัชนีตลาดรวมของประเทศตนเองทั้งสองฝั่ง (38.8% เทียบ 25.3% ของอินโดนีเซีย และ 35.7% เทียบ 17.7% ของไทย)
- ทุกดัชนีมี excess kurtosis เป็นบวก แปลว่าเกิดวันที่ขยับแรงผิดปกติบ่อยกว่าการแจกแจงปกติ โดย IDX Composite สูงสุด (9.03) และ skewness ติดลบ (−1.14) สะท้อนวันที่ลงแรงมากกว่าวันที่ขึ้นแรง
- จำนวนวันทำการต่างกันเล็กน้อยเพราะวันหยุดของสองตลาดไม่ตรงกัน

## ส่วนที่ 4 Diagnostic: ทำไมจึงเกิดขึ้น

**4.1 ภูมิหลังปี 2025**

- SET Index ปี 2025 ลง 10.0% (จาก 1,400.21 เป็น 1,259.67) และนักลงทุนต่างชาติขายสุทธิ 107.1 พันล้านบาท แต่กลุ่มเทคโนโลยีและการเงินทำได้ดีกว่าดัชนีรวม ([SET](https://mondovisione.com/media-and-resources/news/set-market-report-for-december-and-full-year-2025-202618/))
- ตามเอกสารประกอบของอาจารย์ IDXTECHNO ปี 2025 ขึ้น 138.35% (ดีที่สุดในบรรดาเซกเตอร์ของ IDX) และปี 2025 BI Rate ลง 125 bps (6.00% → 4.75%) ส่วน BOT Rate ลง 100 bps (2.25% → 1.25%) ตัวเลขชุดนี้ยังไม่ได้ตรวจซ้ำ ข้อสังเกตของอาจารย์: ดอกเบี้ยลงทั้งสองประเทศ จึงอธิบายความต่างของผลงานสองตลาดไม่ได้

**4.2 เหตุการณ์สำคัญปี 2026**

| วันที่ | ดัชนี | การเคลื่อนไหว | คำอธิบายที่เป็นไปได้ | แหล่ง |
| --- | --- | --- | --- | --- |
| 29 ก.ย. 2026 | IDXTECHNO | −2.95% (ช่วงเช้า) | GOTO ติด ARB −13.95% ที่ 37 รูเปียห์ ฉุดดัชนี | [receh.in](https://www.receh.in/2026/09/goto-arb-lagi-idxtechno-anjlok-295-dan.html) |
| 2 พ.ย. 2026 | IHSG | ปรับวิธีคำนวณ | BEI ถอดหุ้น HSC 82 ตัว รวม DCII (น้ำหนักประมาณ 3.8% ใน IHSG ตาม Mirae Asset) ออกจากการคำนวณ IHSG | [Bloomberg Technoz](https://www.bloombergtechnoz.com/detail-news/126433/daftar-82-saham-yang-dikeluarkan-dari-ihsg-dcii-hingga-bren), [Media Kompeten](https://www.mediakompeten.co.id/bei-keluarkan-saham-hsc-dari-perhitungan-ihsg-mulai-november-1792990290) |
| 30 พ.ย. 2026 | SET | +2.11% เป็น 1,470.67 | เริ่มใช้กฎ uptick rule ชั่วคราว; DELTA และหุ้นใหญ่ฟื้น | [Asia Daily](https://asiadaily.org/news/22025/) |
| 3 ธ.ค. 2026 | SET | +1.37% เป็น 1,477.07 | กลุ่มอิเล็กทรอนิกส์ฟื้น นำโดย DELTA +9% | [Kaohoon](https://www.kaohooninternational.com/markets/596051) |
| 4 ธ.ค. 2026 | IDXTECHNO | −2.40% เป็น 4,187.21 | แรงขายกลุ่มเทคโนโลยี ขณะ IHSG ทรงตัว (−0.05%) | [Kontan/TradingView](https://id.tradingview.com/news/kontan:5a7eca35e87ea:0/) |
| 4 ธ.ค. 2026 | SET | −0.67% เป็น 1,467.22 | DELTA −4.19% หลัง WSJ รายงานรายได้ไตรมาส 4 ของ OpenAI ต่ำกว่าเป้าราว 20% | [The Library](https://thelibraryestate.com/thailand-markets-pre-market-briefing-electronics-selling-weighs-on-set-ahead-of-fed-meeting-dec-7-2026/) |
| 8 ธ.ค. 2026 | IDXTECHNO | −1.71% | กลุ่มเทคโนโลยีกดดัน IHSG ลง 0.1% เป็น 5,352.61 | [Bloomberg Technoz](https://www.mediakompeten.co.id/ihsg-melemah-09-desember-2026) |
| 11 ธ.ค. 2026 | SET | −1.33% เป็น 1,436.03 | หลุดแนวรับ 1,440 กังวลการลงทุน data center ชะลอ และดอลลาร์แข็ง | [Kaohoon](https://www.kaohooninternational.com/markets/596397) |
| 11 ธ.ค. 2026 | SET Tech | −2.52% เป็น 434.16 | กลุ่มอิเล็กทรอนิกส์ถูกขายตามเทคโนโลยีโลก | [SET](https://www.set.or.th/en/market/index/set/tech) |

**4.3 ข้อค้นพบ**

- อินโดนีเซีย: รายงานที่อ้างข้อมูล BEI ระบุว่าแรงกดดันปี 2026 มาจากการเทขายหุ้นใหญ่ในกลุ่ม ดอกเบี้ยสูง และเงินรูเปียห์อ่อน ([Investasi/Koran Manado](https://www.koranmanado.co.id/saham-teknologi-indonesia-anjlok-2026)) วันที่ดัชนีดิ่งแรงมักมาจากหุ้นรายตัวน้ำหนักมาก เช่น GOTO
- DCII: เป็นหุ้นศูนย์ข้อมูลน้ำหนักมากของฝั่งอินโดนีเซีย และถูกถอดจากการคำนวณ IHSG ตั้งแต่ 2 พ.ย. 2026 การถอดจาก IHSG ไม่ได้แปลว่าถอดจาก IDXTECHNO จึงยังสรุปไม่ได้ว่าเป็นสาเหตุของการลง ต้องดูราคา DCII ตลอดปีเพิ่มเติม
- ไทย: ดัชนีผูกกับ DELTA และวัฏจักรการลงทุน data center ของ AI ใน พ.ย. SET ลง 3.2% ตามแรงขายหุ้น AI/เทคโนโลยีทั่วโลก และกำไรบริษัทจดทะเบียน 9 เดือนแรกโต 29.6% ([Kaohoon](https://www.kaohooninternational.com/markets/596100), [Asia Daily](https://asiadaily.org/news/22025/))
- เปรียบเทียบ: ทั้งสองฝั่งไวต่อแรงขายเทคโนโลยีเมื่อความเชื่อมั่นด้าน AI เปลี่ยน แต่ฝั่งไทยมีกำไรและเงินทุนต่างชาติหนุนตลาดรวม ข้อสรุปนี้มาจากข่าวและรายงาน ยังไม่ได้ทดสอบเชิงสถิติ

## ส่วนที่ 5 Predictive: จะเกิดอะไรขึ้น

**5.1 มุมมองและการคาดการณ์ปัจจัยมหภาค**

| หัวข้อ | อินโดนีเซีย | ไทย |
| --- | --- | --- |
| ตลาดหุ้น | นักวิเคราะห์ที่ถูกอ้างถึงมองว่าดัชนีฟื้นได้จำกัดถึงสิ้นปี 2026 แม้มีโอกาสรีบาวด์เชิงเทคนิค ปี 2027 เสี่ยงจาก AI โลกชะลอ กำลังซื้ออ่อน ดอกเบี้ยสูง ([Koran Manado](https://www.koranmanado.co.id/saham-teknologi-indonesia-anjlok-2026)) | UBS ปรับเป็น Overweight ตั้งเป้า SET 1,690 จุดสิ้นปี 2027 และเลื่อนกลุ่มอิเล็กทรอนิกส์เป็น Overweight ([Kaohoon](https://www.kaohooninternational.com/markets/594797)) |
| GDP จริง 2026 / 2027 (ตามเอกสารอาจารย์) | ≈ 5.3% / 5.6% | ≈ 2.4% / 2.1% |

**5.2 ผลโมเดลอนุกรมเวลา**

ขั้นตอน: เตรียมข้อมูลรายวัน → ทดสอบ ADF → แบ่ง train/test ตามลำดับเวลา (80/20) → ARIMA เลือกอันดับด้วย AIC → พยากรณ์ล่วงหน้าทีละวันบนชุดทดสอบ → วัด MAE, RMSE, MAPE เทียบกับวิธีใช้ราคาเมื่อวาน (naive) และ LSTM ถ้าเหมาะสม

| แบบจำลอง | ดัชนี | MAE | RMSE | MAPE | ADF p (ระดับราคา) |
| --- | --- | --- | --- | --- | --- |
| ARIMA(2,1,3) | IDXTECHNO | 78.88 | 111.53 | 1.409% | 0.624 |
| Naive (ราคาเมื่อวาน) | IDXTECHNO | 77.93 | 109.40 | 1.387% | 0.624 |
| ARIMA(3,1,3) | SET Tech | 8.92 | 11.21 | 1.667% | 0.732 |
| Naive (ราคาเมื่อวาน) | SET Tech | 8.89 | 11.16 | 1.662% | 0.732 |
| LSTM | ทั้งสองดัชนี | ไม่ได้รัน | ไม่ได้รัน | ไม่ได้รัน | – |

ชุดทดสอบมี 92 วัน (IDXTECHNO) และ 94 วัน (SET Tech) พยากรณ์ล่วงหน้าทีละวัน ค่า ADF p-value สูงกว่า 0.05 ทั้งสองดัชนี จึงไม่ปฏิเสธว่าราคามี unit root และใช้การหาผลต่างอันดับหนึ่ง (d = 1)

ผลที่ได้

- ARIMA ไม่ชนะวิธีใช้ราคาเมื่อวานในทั้งสองดัชนี ทุกตัวชี้วัดของ ARIMA แย่กว่าเล็กน้อย (เช่น MAPE ของ IDXTECHNO 1.409% เทียบ 1.387%) แปลว่าข้อมูลราคาในอดีตแทบไม่ช่วยพยากรณ์ล่วงหน้าหนึ่งวัน สอดคล้องกับลักษณะราคาหุ้นที่ใกล้เคียง random walk
- ความคลาดเคลื่อนเชิงสัมพัทธ์ของสองดัชนีใกล้กัน (MAPE 1.4–1.7%) แต่ MAE เทียบกันตรงๆ ไม่ได้ เพราะระดับราคาต่างกัน (ราว 4,000 เทียบ 430)
- ไม่ได้รัน LSTM เพราะเครื่องไม่ได้ติดตั้ง tensorflow

ข้อจำกัด: ราคาหุ้นมีลักษณะใกล้เคียง random walk การพยากรณ์ระยะสั้นอาจพอใช้ได้ แต่ระยะยาวไม่แน่นอนสูง และโมเดลคาดการณ์เหตุการณ์ช็อกจากภายนอกไม่ได้

## ส่วนที่ 6 หุ้นน้ำหนักมากและความเสี่ยงกระจุกตัว

| ตลาด | หุ้น | บทบาทและผลต่อดัชนี |
| --- | --- | --- |
| ไทย | DELTA | DELTA ขึ้น 5% เพิ่ม SET ราว 0.8% ([Thai Examiner](https://www.thaiexaminer.com/thai-news-foreigners/2026/09/02/stock-market-2026-recovery-not-built-on-sound-foundations-depends-on-foreign-capital-and-one-company/)) เอกสารอาจารย์ระบุว่าคิดเป็นราว 20% ของ SET ราคา DELTA ขึ้นเพียง 5.78% ในปีนี้ ณ 1 ธ.ค. และ −4.19% ในวันที่ 4 ธ.ค. |
| ไทย | SMT, KCE, HANA | ณ 1 ธ.ค. ขึ้นจากต้นปี +414.02%, +210.44%, +185.28% ตามลำดับ ([Asia Daily](https://asiadaily.org/news/22025/)) |
| อินโดนีเซีย | DCII | หุ้นศูนย์ข้อมูล น้ำหนักประมาณ 3.8% ของ IHSG ก่อนถูกถอดจากการคำนวณวันที่ 2 พ.ย. 2026 ตามกฎ HSC เอกสารอาจารย์ระบุมูลค่าตลาดใน IDX Technology เดือน ส.ค. 2026 ที่ 493.9 ล้านล้านรูเปียห์ เทียบกับ MLPT 70.6 และ GOTO 57.0 |
| อินโดนีเซีย | GOTO | ติด ARB −13.95% ที่ 37 รูเปียห์ เมื่อ 29 ก.ย. 2026 ฉุด IDXTECHNO −2.95% |

ข้อสรุปของส่วนนี้: ทั้งสองดัชนีเทคโนโลยีพึ่งหุ้นไม่กี่ตัว ความเสี่ยงกระจุกตัวสูง

## ส่วนที่ 7 ข้อจำกัดของการศึกษา

- จำนวนหุ้นในดัชนีเทคโนโลยีมีน้อย และน้ำหนักกระจุกตัวที่หุ้นใหญ่ไม่กี่ตัว
- ตัวเลขจากข่าวและหน้าข้อมูลสาธารณะ บางส่วนมาจากเอกสารประกอบของอาจารย์ ควรตรวจซ้ำกับข้อมูลทางการของ IDX/SET ก่อนอ้างอิง
- ค่าสถิติคำนวณจากราคาปิดรายวัน 2 ม.ค. 2025 – 11 ธ.ค. 2026 ผลตอบแทนรวมเป็นของทั้งช่วง ไม่ใช่ตั้งแต่ต้นปี ชุดทดสอบของโมเดลมีเพียง 92–94 วัน และไม่ได้รัน LSTM
- ผลวิเคราะห์ย้อนหลังไม่รับประกันผลในอนาคต และเอกสารนี้ไม่ใช่คำแนะนำการลงทุน

## ส่วนที่ 8 บทสรุป

ในปี 2026 หุ้นเทคโนโลยีอินโดนีเซียให้ผลลัพธ์แย่กว่าไทยอย่างชัดเจน: IDXTECHNO ลง 57.95% ขณะที่ SET Index ขึ้น 14.0% และ IHSG ลง 39.14% ทั้งสองฝั่งไวต่อความเชื่อมั่นด้าน AI แต่ฝั่งอินโดนีเซียมีปัจจัยมหภาคและความเสี่ยงกระจุกตัวในหุ้นรายตัวซ้ำเติม ส่วนฝั่งไทยพึ่ง DELTA และวัฏจักร data center ข้อมูลรายวันยืนยันภาพนี้: IDXTECHNO มี Max Drawdown −66.7% และความผันผวน 38.8% ต่อปี สูงกว่า SET Tech (−40.3% และ 35.7%) ส่วนโมเดล ARIMA ไม่ให้ความแม่นยำดีกว่าวิธีใช้ราคาเมื่อวาน จึงไม่ควรใช้ราคาในอดีตอย่างเดียวพยากรณ์ล่วงหน้า

## ส่วนที่ 9 เอกสารอ้างอิง

- Indonesia Stock Exchange (IDX): <https://www.idx.id/>
- Stock Exchange of Thailand (SET): <https://www.set.or.th/en>
- [SET: ดัชนี TECH](https://www.set.or.th/en/market/index/set/tech) (หน้าเว็บ ณ 12 ธ.ค. 2026)
- [SET Market Report ธ.ค. 2025](https://mondovisione.com/media-and-resources/news/set-market-report-for-december-and-full-year-2025-202618/), [มิ.ย. 2026](https://www.set.or.th/en/market/news-and-alert/newsdetails?id=105354000&symbol=SET&t=SET+News+%3A+SET+market+report+for+June+2026), [ก.ย. 2026](https://mondovisione.com/media-and-resources/news/set-market-report-for-september-2026-2026108)
- [Twelve Data: IDXTECHNO รายวัน](https://twelvedata.com/markets/390777/stock/idx/idxtechno/historical-data)
- ข่าวตลาดอินโดนีเซีย: [Kontan/TradingView 4 ธ.ค.](https://id.tradingview.com/news/kontan:5a7eca35e87ea:0/), [Koran Manado](https://www.koranmanado.co.id/saham-teknologi-indonesia-anjlok-2026), [SWA 6 ก.ค.](https://swa.co.id/read/474628/indeks-saham-teknologi-menguat-ke-level-6511-kiwoom-sekuritas-cermati-prospeknya), [Receh.in 29 ก.ย.](https://www.receh.in/2026/09/goto-arb-lagi-idxtechno-anjlok-295-dan.html), [Monitor Indonesia: HSC](https://monitorindonesia.com/ekonomi/read/2026/11/637879/mulai-hari-ini-saham-hsc-tak-lagi-masuk-penghitungan-ihsg), [Katadata: 82 หุ้น](https://katadata.co.id/finansial/bursa/6ae7d61e7563e/daftar-lengkap-82-saham-dikeluarkan-dari-bobot-ihsg-berlaku-mulai-hari-ini), [Media Kompeten: น้ำหนัก HSC](https://www.mediakompeten.co.id/bei-keluarkan-saham-hsc-dari-perhitungan-ihsg-mulai-november-1792990290)
- ข่าวตลาดไทย: [Kaohoon 11 ธ.ค.](https://www.kaohooninternational.com/markets/596397), [Kaohoon 3 ธ.ค.](https://www.kaohooninternational.com/markets/596051), [Kaohoon: SET พ.ย.](https://www.kaohooninternational.com/markets/596100), [Kaohoon: UBS](https://www.kaohooninternational.com/markets/594797), [The Library 7 ธ.ค.](https://thelibraryestate.com/thailand-markets-pre-market-briefing-electronics-selling-weighs-on-set-ahead-of-fed-meeting-dec-7-2026/), [Asia Daily](https://asiadaily.org/news/22025/), [Thai Examiner](https://www.thaiexaminer.com/thai-news-foreigners/2026/09/02/stock-market-2026-recovery-not-built-on-sound-foundations-depends-on-foreign-capital-and-one-company/)