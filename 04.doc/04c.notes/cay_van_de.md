| Câu hỏi | Nhánh phân tích | Chỉ tiêu | Cách tính |
|---|---|---|---|
| **1. Lời hứa có được giữ?** | Giao đúng hạn so với cam kết không? | On-Time Delivery % | Đơn delivered có ngày nhận ≤ ngày cam kết ÷ đơn delivered có ngày nhận. Loại 8 đơn delivered thiếu ngày nhận. |
|  | Giao đủ so với cam kết không? | In-Full % | Đơn có mọi dòng đã giao ≥ đã đặt ÷ (delivered + unavailable). Unavailable tính là không đủ; số lượng giao để trống ≠ 0. |
|  | Giao đúng hạn và đủ hàng không? | OTIF % | Đơn delivered vừa đúng hạn vừa đủ hàng ÷ (delivered + unavailable). |
|  | Giao nhanh hay chậm so với thường lệ? | Order Cycle Time (trung vị, trung bình) | Ngày nhận − ngày đặt (ngày lịch), chỉ đơn delivered. |
| **2. Không đạt vì trễ hay thiếu hàng?** | Chỉ trễ? | Tỷ trọng đơn (ba nhánh cộng lại = 100% − OTIF) | (Đã giao + trễ + đủ hàng) ÷ (delivered + unavailable) |
|  | Chỉ thiếu hàng? | Tỷ trọng đơn | (Thiếu hàng + không trễ, gồm đơn unavailable) ÷ (delivered + unavailable) |
|  | Vừa trễ vừa thiếu hàng? | Tỷ trọng đơn | (Đã giao + trễ + thiếu hàng) ÷ (delivered + unavailable) |
| **3. Đơn chậm ở khâu nào?** | Chặng 1 (đặt → duyệt) có làm đơn trễ không? | Số ngày chặng 1: trung vị và trung bình, nhóm đơn trễ so với nhóm đúng hạn | Ngày duyệt − ngày đặt (ngày lịch). Chỉ đơn delivered có đủ ngày. Loại đơn thiếu ngày duyệt (14 đơn). |
|  | Chặng 2 (duyệt → bàn giao, do kho) có làm đơn trễ không? | Số ngày chặng 2: trung vị và trung bình, nhóm đơn trễ so với nhóm đúng hạn | Ngày bàn giao − ngày duyệt. Loại khỏi tính chặng: đơn chặng âm (674 đơn) và đơn thiếu ngày bàn giao (2 đơn); vẫn giữ trong OTD và OTIF. |
|  | Chặng 3 (bàn giao → nhận, do hãng) có làm đơn trễ không? | Số ngày chặng 3: trung vị và trung bình, nhóm đơn trễ so với nhóm đúng hạn | Ngày nhận − ngày bàn giao. Loại khỏi tính chặng: đơn chặng âm (16 đơn) và đơn thiếu ngày bàn giao (2 đơn); vẫn giữ trong OTD và OTIF. |
| **4. Khác biệt ở vùng, kho, hãng nào?** | Vùng của khách nào kém hơn? | OTIF %, tỷ lệ trễ, Order Cycle Time (trung vị) | Nhóm theo region_name của khách. OTIF: ÷ (delivered + unavailable); tỷ lệ trễ và Order Cycle Time: chỉ đơn delivered. |
|  | Kho nào bàn giao trễ hoặc giao thiếu? | Handover SLA %, In-Full % theo kho | carrier_handover_ts ≤ handover_deadline, nhóm theo warehouse_code. Loại đơn MULTI (1.278) và đơn không có dòng hàng (775). Chỉ xếp hạng kho từ 30 đơn. Kiểm soát: cờ người bán và khách cùng vùng. |
|  | Hãng nào vận chuyển chậm? | Tỷ lệ trễ, số ngày chặng 3 (trung vị) | So hãng trong cùng vùng khách (hãng × vùng), chỉ ô từ 30 đơn. Kiểm soát: cờ người bán và khách cùng vùng. |
