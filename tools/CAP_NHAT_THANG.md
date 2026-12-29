# Quy trình cập nhật trang tổng kết tháng (Phú Yên – kho 33286)

Anh chỉ cần nhắn "cập nhật" → làm trọn các bước dưới, đẩy lên link, mở trang kiểm tra rồi báo lại.

## Nguồn số
| Phần trên trang | Nguồn | Cách lấy |
|---|---|---|
| Kết quả bảo hành (319) | report.mwgroup.vn/home/dashboard/319 | API `/Home/FilterDataDynamicReport`, kho `v_STOREID=33286`, tối đa 15 ngày/lần |
| Đúng hẹn, SCDV, 1Đ1 / trọn đời | report.mwgroup.vn/home/dashboard/3268 | kho 33286, tối đa 7 ngày/lần, tối đa 5 lần/60 giây. SCDV = YCVC 1126, 1194, 1195, 1196, 1197. 1184 → 1 Đổi 1 (3 ngày), 1094 → Bảo hành trọn đời (7 ngày) |
| Doanh thu Bên Trong | report.mwgroup.vn/home/dashboard/4260 | Loại DV = 1, Dịch vụ = 4, 5, 81; lấy từng ngày; giữ dòng có "Tên kho nhập bill cp" chứa PYE. Đổi tên DV: "CE - Bảo hành tại nhà Chuyển hãng" → "Bảo hành tại nhà Chuyển hãng", "…Chuyển kỹ thuật" → "Bảo hành tại nhà Chuyển kỹ thuật", "CE - Tổng đài tư vấn từ xa (CRM)" → "CE_TAINHA_TUVAN". Ngày có phiếu bill lại (cùng Chứng từ bill + DV đã có ngày khác) thì bỏ |
| 1 Đổi 1 & BHMR theo siêu thị | File vùng "BC 1Đ1 - BHMR VTB-DH-BTB – SIÊU THỊ T{m}.{yyyy} - đến {dd.mm}.xlsx" anh gửi | Lấy dòng Phú Yên ở sheet CHI TIẾT (cột F:AJ = ngày, AL = số đơn, AM = tình trạng, AN = bán gói nào), chuyển sang khuôn rsm (xem dưới). Không dùng 4252 cho doanh thu 1Đ1 |
| Sao phục vụ kho | crm.thegioididong.com/diem-phuc-vu-tan-tam | Khu vực BHSC → BHSC CE - Vùng Duyên Hải → kho 33286 → Điểm hài lòng BHTN → Kiểm tra. Ghi vào `seed.saoKho` |
| Sao từng thợ | crm.thegioididong.com/diem-hai-long-ThoDMX | Chỉ xem được trước 8h hoặc sau 18h. Dịch vụ BHSC, phòng ban 1204 (BHSC tại nhà) và 1471 (BDĐK) |
| KPI sao phục vụ T11/2026 | anh báo | 3,90 → `seed.meta.kpiPv` |

## Khuôn rsm (file vùng → PIPE)
- Sheet `TỔNG QUAN`: dòng 2 phải có chữ, dòng 3 = `[None,'Ngày chốt',<ngày chốt>,…,<cột H>=0.45]`, dòng 4 = `[None,'Phú Yên','33286 – VDH_PYE Tuy Hòa']`.
- Sheet `CHI TIẾT`: dòng 'I.', dòng tiêu đề 'MIỀN', 2 dòng kho (cột E = '1 Đổi 1' / 'Bảo Hành Mở Rộng', F:AJ ngày, AM số đơn), dòng 'IV.', dòng 'MIỀN', rồi từng siêu thị (C mã, D tên, E gói, F:AJ ngày, AM số đơn, AN tình trạng, AO bán gói nào).
- Sau khi chạy PIPE đặt `rsm.tq.tgD11 = tgBh = None` nếu chưa có target.

## Chạy
```
node tools/pipe_run.js <tháng> <năm> <ngày chốt> r.json "data 319 YYYY-MM.xlsx" "DATA 3268 ….xlsx" "DATA 4260 ….xlsx" "BÁO CÁO DOANH THU 1Đ1 - BHMR … (PYE).xlsx"
```
Rồi ghi `thang/YYYY-MM/seed.json` (giữ tên thợ theo roster cũ, thêm `meta.kpiPv`, `saoKho`), chạy `python3 tools/dung_thang.py`, commit, push, mở `…/thang/YYYY-MM/?v=<số bất kỳ>#tongquan` kiểm tra.

Ngày chốt doanh thu = ngày cuối mà 4260 có phiếu (thường là hôm qua).

## Ghi chú từ 12/2026
- Kho 33286 đổi tên thành "NTB_DLA - Kho CN BHSC CE Tuy Hòa (KGP)" (Phú Yên nhập Đắk Lắk). Lọc SCDV 3268 đã sửa để nhận theo mã kho 33286. Khi nạp 4260 cần kiểm tra lại: bộ lọc 4260/1994 vẫn dò mã tỉnh PYE trong tên kho.
- Lấy 319/3268 bằng trình duyệt đã đăng nhập report.mwgroup.vn: lấy scope Angular `DashboardController` (ListCondition, objectDynamicReport), POST `../../Home/FilterDataDynamicReport` với listParam như hàm `u()` của trang, `v_STOREID=33286`, `pageSize` lớn. Tên cột tiếng Việt lấy từ `/Home/GetDataTranslate`. 319 lọc theo Ngày giao hàng (expecteddeliverydate).
- Ngày chốt T12 tạm = hôm qua; dòng 02/12 đã có trong kho dòng 319 và vận đơn, chỉ doanh thu SCDV cắt theo ngày chốt.
- 4260 từ 12/2026: tên kho đang lẫn PYE/DLA (ví dụ TGD_DLA_THO - 244B Trần Hưng Đạo = mã 818). Lọc theo "Kho nhập bill CP" thuộc danh sách mã kho Phú Yên (lấy từ các tháng trước, 36 mã: 818, 2238, 1103, 2418, 10837, 12707, 14920, 34713, 14156, 12366, 957, 7266, 30181, 2022, 5672, 33250, 2601, 2327, 11881, 9978, 9883, 7720, 12226, 9870, 9430, 1101, 8340, 12086, 9354, 7721, 9060, 10120, 1102, 1670, 33286, 34290). Một ngày toàn quốc ~22.000 dòng, truy vấn mất ~2 phút.
- CRM (sao phục vụ) đòi OTP khi đăng nhập ngoài IP siêu thị/văn phòng: anh xác thực OTP trong trình duyệt trước.

## Nguồn bổ sung (anh gửi 02/12/2026)
| Phần | Báo cáo | Cách lấy |
|---|---|---|
| Tay nghề, 5S, phiếu trừ sao | 394 BC DATA GÓP Ý BẢO HÀNH TẬN TÂM | `p_fromdate/p_todate` cả tháng, `p_pagesize` lớn. Toàn quốc → đối chiếu thợ (roster), mã siêu thị Phú Yên, mã đơn 319/3268. Phiếu ICT trùng mã siêu thị thì bỏ |
| Chất lượng bên ngoài (1Đ1 tại nhà 3 ngày, trọn đời 7 ngày) | 4167 Báo cáo máy đã hoàn tất | Lấy 2 ngày/lần (lớn quá báo lỗi). Giữ LOAIJC "Bảo hành đổi trả 1 đổi 1 NH dịch vụ - Thợ ĐMX (tại nhà)" / "Bảo hành trọn đời", KHOHIENTAIJC mã 14156 (Kho CN ĐMX Tuy Hòa) + 12366 (Sông Cầu). Tên kho đã đổi sang DLA nên lọc theo MÃ kho, ghi lại tên có "VDH_PYE" cho PIPE |
| KSNB đúng hẹn | 4074 Lịch sử cập nhật thời gian hẹn giao | 5 ngày/lần, giữ MÃ KHO ĐIỀU PHỐI 33286. Đơn đổi giờ (TT ĐỔI GIỜ GIAO ≠ KHÔNG ĐỔI) mà "TT Khách xác nhận" ≠ "Khách xác nhận" → tính trễ. Ghi `seed.ksnb` |
| (tham khảo) | 4152 lịch sử đổi hẹn có ý kiến KH, 4182 máy tồn chưa hoàn tất, 3977 chi tiết xuất bán dịch vụ (chứng nhận BHMR), 4252 phiếu xuất 1994 | Chưa đưa lên trang: 1Đ1/BHMR lấy theo file vùng |

Lưu ý: tool Chrome cắt kết quả dài và chặn chuỗi base64 → tải số lớn bằng trình duyệt tích hợp, hoặc tổng hợp gọn ngay trong trang rồi mới lấy ra.
- Từ 02/12/2026: đã tạo sẵn trang 12 tháng 2027 (chỉ có target, chưa có số). Ô "Chọn năm" liệt kê mỗi năm đủ Tháng 1–12. dung_thang.py lấy trang gốc = tháng mới nhất CÓ SỐ (meta.has có ít nhất một mục true), không phải tháng cuối cùng có thư mục. Nạp số cho tháng 2027 bằng các tool như thường (seed tạo sẵn được ghi đè/bổ sung).

- 07/12/2026: KPI chất lượng 2027 theo tháng (sao PV, đúng hẹn, tay nghề, 5S) nằm ở bảng `KPI_CL` trong app.html (file "NTB-ĐNB – PHÂN BỔ TARGET CHẤT LƯỢNG-DOANH THU 2027"). Target doanh thu Tuy Hòa (KGP 15240) ở `TARGET_PYE`, đã đối chiếu khớp file Target Phạm Văn Lâm T12.2026 & 2027. Sao từng thợ: `seed.sao.nv[u].nay` có thêm `spv` (sao PCL), `seed.sao.pcl` = sao chi nhánh 33286/34290.
- 12/12/2026: report 4260 bị khóa ("Bạn không có quyền truy cập", chuyển sang baocao.dienmayxanh.com – grossprofit-day / revenue-bystore-exp / output-detail), nên Bên Trong T12 dừng ở 01–02/12. Trang 319 báo dữ liệu sau 07/12 cần xin quyền mới (63638 - Thà) nhưng 12/12 vẫn trả đủ 01–11/12; 3268 vẫn chạy (tối đa 7 ngày/lần).
- meta.chotDt (seed): ngày chốt riêng cho từng dòng doanh thu, ví dụ {"ch":2,"ckt":2,"tv":2,"bt":2} khi 4260 dừng sớm còn SCDV/319/3268 chạy tới meta.chot. Tổng dự kiến = cộng dự kiến từng dòng.
- Chuyển data lớn từ trình duyệt: tải JSON bằng Blob về ~/Downloads của anh (cần anh bấm Save), rồi device_stage_files vào /mnt/user-data/uploads/Downloads/.

- 23/12/2026: Siêu thị 1Đ1 & BHMR T12 lấy từ report 3977 (BÁO CÁO CHI TIẾT XUẤT BÁN DỊCH VỤ MWG NEW). File xuất ~27 MB (parquet → xlsx trong trình duyệt) bị Chrome hủy khi tải, nên lấy thẳng bằng API của trang: bắt body của `Home/ExportExcelDynamicReport` khi bấm Xuất excel, đổi `isExportOnly=false, isGridView=true, pageSize=200000`, POST `../../Home/FilterDataDynamicReport` TỪNG NGÀY (p_fromdate = p_todate), nghỉ ~13 giây giữa các lần (gọi dồn thì trả rỗng). Lọc siêu thị theo mã trong `devicepurchaseordercode` (^0*(\d+)SO) thuộc 23 mã ĐMX Phú Yên của seed.st; `service_type` bắt đầu "Dịch vụ bảo hành 1 đổi 1" → 1Đ1 (giá trị 100%, thực đạt 45%), "Dịch vụ bảo hành mở rộng" → BHMR; bỏ `service_cert_status` có "hủy"; mỗi máy (đơn thiết bị + IMEI) 1 gói/loại. Ghi đè seed.st (d11_days/bh_days/sl/tt/ao), dt.d11 (days 45%, goc 100%), dt.bhmr, meta.chotDt.d11/bhmr. Đối chiếu 01–14/12 khớp bản cũ trừ 2 gói 1Đ1 đã hủy sau đó.
- 23/12/2026: Trang 3268 và 319 có thêm ô Ngành hàng / Nhóm hàng. Mặc định ("1 item(s) selected", kể cả "Chọn tất cả") vẫn bỏ sót một số ngành (1756, 1754, 484, 16, 1214…) → file xuất thiếu ~một nửa đơn. Cách đúng: bắt body `ExportExcelDynamicReport` khi bấm Xuất excel, đặt `v_maingroupidlist = '-1'`, `v_subgroupidlist = '-1'` (và ngày cần lấy), POST lại `../../Home/ExportExcelDynamicReport` → file đủ hiện trong Lịch sử xuất excel. 319 dùng `tools/cap_nhat_319.py` (đưa các file theo thứ tự cũ → mới). 3268: gộp các file trong tháng (file MỚI NHẤT đặt trước vì PIPE giữ dòng gặp đầu), chạy `tools/pipe_run.js 12 2026 <chốt> r.json "<3268 gộp>.xlsx" "<319 từ d319_rows>.xlsx"`, rồi thay `scdv, dung, bhDon, bhDonTong, jc, dt.scn` + meta.chot trong seed (giữ dt.ch/ckt/tv/d11/bhmr, st, gopy, ksnb, saoKho).
- 26/12/2026: Report 3977 (xuất bán dịch vụ) trả về RỖNG cho user 26381 (cả FilterDataDynamicReport lẫn file xuất, kể cả hôm nay toàn quốc) – có thể đã bị đổi phân quyền theo thông báo trên trang. Siêu thị 1Đ1/BHMR T12 giữ số đến 22/12 (meta.chotDt.d11/bhmr = 22). CRM bắt xác thực OTP khi máy ở ngoài IP siêu thị/văn phòng.

## Sao từng thợ – TMS v2/QualityAssessPoint (từ 29/12/2026)
- Trang: https://tms.thodienmayxanh.com/v2/QualityAssessPoint (đăng nhập TMS bằng tài khoản anh Phụng trên trình duyệt).
- API trang gọi: POST https://gwtms.dmx.vn/tmsapi/api/QualityAssessPoint/Search, body
  `[{"SearchKey":"@WORKSTOREIDLST","SearchValue":"33286,34290"},{"SearchKey":"@USERNAME","SearchValue":""},{"SearchKey":"@AREAIDLST","SearchValue":""},{"SearchKey":"@ASSESSDATE","SearchValue":"2026-12-01T00:00:00"}]`.
  Header (Authendata, DeviceID) lấy bằng cách bọc window.fetch rồi bấm "Tìm kiếm" một lần, gọi lại bằng chính header đó trong trang (không in header ra).
- Trường: UserName, FullName, WorkStoreName, DepartmentName, OneStar..FiveStar, TotalShipmentOrder (= ĐH đánh giá), TotalGPAQualityAssess (= điểm KH hài lòng, TB sao), UpdatedDate.
- Ghi vào seed: `sao = {has:true, src:'tms', tms:{ky, ngay}, nv:{u:{nay:{s:[5★..1★], notifi:0, dg, spv:GPA}}}}`; thợ BDĐK (kho 34290) thêm vào roster với pb 'BDĐK'.
- App: khi `sao.src==='tms'` thì KPI Phục vụ vẫn lấy `saoKho.spv` (CRM, công thức có tiếp cận), cột Sao PV từng thợ = GPA TMS; TMS không có notifi nên Tiếp cận/Xếp loại để trống.


## "cập nhập" = làm đủ phần SAO PHỤC VỤ TỪNG THỢ (anh dặn 29/12/2026)
1. TMS QualityAssessPoint (kho 33286 + 34290): số lượt 1–5 sao, số đánh giá. Chọn kho qua Vùng 74 rồi BỎ vùng, giữ kho, mới ra dữ liệu.
2. File "BAO CAO SAO PHUC VU NHAN VIEN BHSC - BDDK DNB - NTB T{m}" anh gửi: tổng đơn, đã gửi, tiếp cận, điểm, than phiền, đơn trễ, sao, xếp loại. Tháng trước cấp kho: CRM diem-phuc-vu-tan-tam.
3. Ghi `sao.nv[u].nay` {s, notifi, dg, spv, dp, d5, tp, tre, don, hang, xl, gpa}, `sao.nv[u].truoc` = tháng trước, `sao.pcl.grp`, `sao.vung` = tên file vùng. Có `sao.vung` thì trang dùng xếp loại chính thức; KPI kho vẫn theo CRM (`saoKho`).
4. Cập nhật cùng lúc: trang này, link Google + Excel "TONG QUAN T11-T12…" (sheet SPV.Nv, CL TỪNG NV, TỔNG QUAN TỪNG NV) và ảnh "SAO PHUC VU NHAN VIEN TUY HOA PHU YEN".
