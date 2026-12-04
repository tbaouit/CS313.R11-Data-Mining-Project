# K1-POI: Kết quả tái lập

Đối chiếu Xu et al., KDD 2026 (DOI: 10.1145/3770855.3817836). Các giá trị là điểm trên thang 0–1.

Các lượt huấn luyện đầy đủ dùng seed 42, 100 epoch, batch 1024, Adam với learning rate 0,0003 và weight decay 0,000005. Cấu hình K1-POI mặc định dùng k=1, top-200 ứng viên và 20.000 lượt tìm trọng số trên validation. Chỉ có một seed cho mỗi cấu hình huấn luyện; không ước lượng độ biến thiên qua các seed.

Bảng 1 dưới đây tập trung vào các cấu hình K1-POI. Điểm của 12 dòng baseline học máy là số tham chiếu từ paper; bộ mã tác giả không phát hành các bản baseline đã sửa theo giao thức của họ.

## Bảng 1 — K1-POI trên NYC, TKY và CA

Thứ tự chỉ số: Acc@1 · Acc@5 · Acc@10 · Acc@20 · MRR.

| Bộ | Cấu hình | Paper | Tái lập |
|---|---|---:|---:|
| NYC | Ours w/o Reranker | 0.2129 · 0.5148 · 0.6397 · 0.7303 · 0.3496 | 0.2105 · 0.5166 · 0.6425 · 0.7297 · 0.3480 |
| NYC | Ours | 0.2289 · 0.5247 · 0.6415 · 0.7288 · 0.3626 | 0.2286 · 0.5255 · 0.6417 · 0.7282 · 0.3618 |
| NYC | Ours w/o CL | 0.2264 · 0.5203 · 0.6370 · 0.7225 · 0.3583 | 0.2246 · 0.5205 · 0.6417 · 0.7259 · 0.3580 |
| NYC | Ours w/ category embedding | 0.2271 · 0.5210 · 0.6399 · 0.7259 · 0.3606 | 0.2227 · 0.5244 · 0.6372 · 0.7261 · 0.3565 |
| TKY | Ours w/o Reranker | 0.2393 · 0.5010 · 0.6044 · 0.6842 · 0.3586 | 0.2396 · 0.5017 · 0.6051 · 0.6848 · 0.3593 |
| TKY | Ours | 0.2496 · 0.5121 · 0.6100 · 0.6872 · 0.3682 | 0.2508 · 0.5127 · 0.6106 · 0.6875 · 0.3694 |
| TKY | Ours w/o CL | 0.2477 · 0.5112 · 0.6056 · 0.6833 · 0.3674 | 0.2473 · 0.5090 · 0.6046 · 0.6836 · 0.3665 |
| TKY | Ours w/ category embedding | 0.2513 · 0.5131 · 0.6109 · 0.6862 · 0.3698 | 0.2510 · 0.5127 · 0.6109 · 0.6868 · 0.3694 |
| CA | Ours w/o Reranker | 0.1539 · 0.3465 · 0.4342 · 0.5178 · 0.2472 | 0.1608 · 0.3474 · 0.4351 · 0.5200 · 0.2527 |
| CA | Ours | 0.1739 · 0.3576 · 0.4442 · 0.5242 · 0.2632 | 0.1777 · 0.3602 · 0.4438 · 0.5280 · 0.2663 |
| CA | Ours w/o CL | 0.1763 · 0.3547 · 0.4379 · 0.5174 · 0.2630 | 0.1771 · 0.3557 · 0.4340 · 0.5138 · 0.2630 |
| CA | Ours w/ category embedding | 0.1754 · 0.3593 · 0.4403 · 0.5216 · 0.2637 | 0.1756 · 0.3647 · 0.4465 · 0.5253 · 0.2658 |

## Bảng 2 — Bỏ từng thành phần reranker

Thứ tự chỉ số: Acc@1 · MRR.

| Bộ | Cấu hình | Paper | Tái lập |
|---|---|---:|---:|
| NYC | no_cl_sim | 0.2270 · 0.3616 | 0.2264 · 0.3603 |
| NYC | no_time | 0.2195 · 0.3530 | 0.2156 · 0.3510 |
| NYC | no_user | 0.2257 · 0.3607 | 0.2279 · 0.3615 |
| NYC | no_dist | 0.2247 · 0.3602 | 0.2251 · 0.3598 |
| NYC | no_st_prior | 0.2140 · 0.3498 | 0.2113 · 0.3483 |
| TKY | no_cl_sim | 0.2494 · 0.3682 | 0.2508 · 0.3693 |
| TKY | no_time | 0.2412 · 0.3603 | 0.2429 · 0.3615 |
| TKY | no_user | 0.2491 · 0.3673 | 0.2496 · 0.3682 |
| TKY | no_dist | 0.2497 · 0.3683 | 0.2507 · 0.3694 |
| TKY | no_st_prior | 0.2400 · 0.3588 | 0.2400 · 0.3593 |
| CA | no_cl_sim | 0.1745 · 0.2636 | 0.1754 · 0.2648 |
| CA | no_time | 0.1534 · 0.2469 | 0.1596 · 0.2518 |
| CA | no_user | 0.1750 · 0.2645 | 0.1779 · 0.2668 |
| CA | no_dist | 0.1750 · 0.2645 | 0.1772 · 0.2662 |
| CA | no_st_prior | 0.1537 · 0.2472 | 0.1603 · 0.2524 |

## Bảng 3 — Xếp hạng không cộng điểm backbone

Thứ tự chỉ số: Acc@1 · MRR.
Backbone vẫn chọn top ứng viên; chỉ bỏ điểm backbone khỏi bước xếp hạng lại. Các lượt reranker dùng trọng số được chọn trên validation.

| Bộ | Cấu hình | Paper | Tái lập |
|---|---|---:|---:|
| NYC | Chỉ CL similarity | 0.1907 · 0.3002 | 0.1887 · 0.2997 |
| NYC | Chỉ prior không gian–thời gian | 0.0295 · 0.0893 | 0.0326 · 0.0968 |
| NYC | Tất cả điểm reranker | 0.0424 · 0.1165 | 0.0558 · 0.1376 |
| TKY | Chỉ CL similarity | 0.2283 · 0.3426 | 0.2292 · 0.3436 |
| TKY | Chỉ prior không gian–thời gian | 0.0297 · 0.0750 | 0.0332 · 0.0805 |
| TKY | Tất cả điểm reranker | 0.0541 · 0.1161 | 0.0464 · 0.1035 |
| CA | Chỉ CL similarity | 0.1395 · 0.2257 | 0.1381 · 0.2245 |
| CA | Chỉ prior không gian–thời gian | 0.0351 · 0.0799 | 0.0358 · 0.0801 |
| CA | Tất cả điểm reranker | 0.0711 · 0.1274 | 0.0677 · 0.1189 |

## Bảng 4 — Baseline thống kê

Thứ tự chỉ số: Acc@1 · MRR.
Cấu hình được dựng lại theo mô tả của paper; tác giả không cung cấp toàn bộ cấu hình riêng của bảng này.
Đếm từ tập train; khi dự đoán dùng các check-in đã quan sát. Với hai POI cùng số đếm, sắp theo mã POI; các POI vắng trong bảng đếm đang dùng xếp sau, theo Global Popularity.

| Bộ | Cấu hình | Paper | Tái lập |
|---|---|---:|---:|
| NYC | Global Popularity | 0.0058 · 0.0162 | 0.0058 · 0.0162 |
| NYC | User Popularity | 0.1704 · 0.2973 | 0.1704 · 0.2973 |
| NYC | Global Markov-1 | 0.1438 · 0.2334 | 0.1438 · 0.2334 |
| NYC | User Markov-1 | 0.1662 · 0.2575 | 0.1662 · 0.2569 |
| TKY | Global Popularity | 0.0296 · 0.0690 | 0.0296 · 0.0690 |
| TKY | User Popularity | 0.1623 · 0.2837 | 0.1623 · 0.2837 |
| TKY | Global Markov-1 | 0.1451 · 0.2368 | 0.1451 · 0.2368 |
| TKY | User Markov-1 | 0.2052 · 0.3061 | 0.2052 · 0.3022 |
| CA | Global Popularity | 0.0132 · 0.0239 | 0.0132 · 0.0239 |
| CA | User Popularity | 0.1114 · 0.1972 | 0.1114 · 0.1972 |
| CA | Global Markov-1 | 0.1184 · 0.1810 | 0.1184 · 0.1810 |
| CA | User Markov-1 | 0.1323 · 0.1950 | 0.1323 · 0.1907 |

## Bảng 5 — Độ dài lịch sử và user embedding

Thứ tự chỉ số: Acc@1 · MRR.
Cấu hình được dựng lại theo mô tả của paper; tác giả không cung cấp toàn bộ cấu hình riêng của bảng này.

| Bộ | Cấu hình | Paper | Tái lập |
|---|---|---:|---:|
| NYC | no_user, k=1 | 0.1425 · 0.2401 | 0.1438 · 0.2419 |
| NYC | user, k=1 | 0.2016 · 0.3356 | 0.2053 · 0.3387 |
| NYC | no_user, k=2 | 0.1610 · 0.2670 | 0.1544 · 0.2640 |
| NYC | user, k=2 | 0.2007 · 0.3369 | 0.1973 · 0.3357 |
| NYC | no_user, k=3 | 0.1597 · 0.2735 | 0.1555 · 0.2712 |
| NYC | user, k=3 | 0.1956 · 0.3337 | 0.1976 · 0.3352 |
| NYC | no_user, k=5 | 0.1525 · 0.2744 | 0.1608 · 0.2824 |
| NYC | user, k=5 | 0.1933 · 0.3306 | 0.1888 · 0.3276 |
| TKY | no_user, k=1 | 0.1424 · 0.2369 | 0.1403 · 0.2350 |
| TKY | user, k=1 | 0.2170 · 0.3394 | 0.2187 · 0.3414 |
| TKY | no_user, k=2 | 0.1576 · 0.2575 | 0.1510 · 0.2530 |
| TKY | user, k=2 | 0.2202 · 0.3415 | 0.2178 · 0.3400 |
| TKY | no_user, k=3 | 0.1631 · 0.2684 | 0.1608 · 0.2663 |
| TKY | user, k=3 | 0.2160 · 0.3380 | 0.2163 · 0.3385 |
| TKY | no_user, k=5 | 0.1706 · 0.2812 | 0.1694 · 0.2808 |
| TKY | user, k=5 | 0.2164 · 0.3387 | 0.2149 · 0.3377 |
| CA | no_user, k=1 | 0.1181 · 0.1892 | 0.1137 · 0.1862 |
| CA | user, k=1 | 0.1504 · 0.2362 | 0.1491 · 0.2362 |
| CA | no_user, k=2 | 0.1184 · 0.1904 | 0.1195 · 0.1940 |
| CA | user, k=2 | 0.1467 · 0.2344 | 0.1453 · 0.2343 |
| CA | no_user, k=3 | 0.1091 · 0.1885 | 0.1170 · 0.1968 |
| CA | user, k=3 | 0.1452 · 0.2326 | 0.1450 · 0.2319 |
| CA | no_user, k=5 | 0.1127 · 0.1940 | 0.1169 · 0.1980 |
| CA | user, k=5 | 0.1410 · 0.2292 | 0.1421 · 0.2302 |

## Bảng 8 — Thống kê ba bộ dữ liệu

| Bộ | User | POI | Danh mục | Check-in |
|---|---:|---:|---:|---:|
| NYC | 1047 | 4980 | 318 | 101760 |
| TKY | 2262 | 7793 | 290 | 358750 |
| CA | 3652 | 9756 | 298 | 221400 |

## Các phân tích theo hình

**Hình 1:** Tương ứng thiết lập `user` (chỉ dùng POI, user và vị trí trong chuỗi) ở Bảng 5 với k=1, 2, 3, 5.

**Hình 3:** Các biến thể bỏ thành phần tương ứng với Bảng 2. Trọng số validation của cấu hình đầy đủ:

| Bộ | CL similarity | Thời gian | Trung tâm người dùng | Khoảng cách |
|---|---:|---:|---:|---:|
| NYC | 0.9707 | 0.9670 | 0.0644 | 0.6361 |
| TKY | 0.5110 | 0.9248 | 0.1652 | 0.0409 |
| CA | 0.9569 | 0.9945 | 0.0036 | 0.0173 |

**Hình 4:** Phân tích Markov dựng lại, với k=1–5. NLL là log tự nhiên (nats/check-in); phân phối dùng một giả đếm theo phân phối phổ biến toàn cục đã làm trơn Laplace.

| Bộ | k | NLL Global | NLL User | User Acc@1 | User MRR |
|---|---:|---:|---:|---:|---:|
| NYC | 1 | 7.0902 | 6.8263 | 0.1662 | 0.2569 |
| NYC | 2 | 7.6053 | 7.4318 | 0.1592 | 0.2233 |
| NYC | 3 | 7.7803 | 7.6096 | 0.1537 | 0.2091 |
| NYC | 4 | 7.8349 | 7.6644 | 0.1509 | 0.2037 |
| NYC | 5 | 7.8493 | 7.6788 | 0.1500 | 0.2022 |
| TKY | 1 | 6.7744 | 6.2739 | 0.2052 | 0.3022 |
| TKY | 2 | 7.0379 | 6.5640 | 0.2037 | 0.2828 |
| TKY | 3 | 7.1298 | 6.6913 | 0.1984 | 0.2712 |
| TKY | 4 | 7.1927 | 6.7555 | 0.1946 | 0.2650 |
| TKY | 5 | 7.2244 | 6.7879 | 0.1933 | 0.2622 |
| CA | 1 | 8.5092 | 8.3075 | 0.1323 | 0.1907 |
| CA | 2 | 8.7635 | 8.5895 | 0.1245 | 0.1690 |
| CA | 3 | 8.8517 | 8.6714 | 0.1208 | 0.1624 |
| CA | 4 | 8.8702 | 8.6897 | 0.1211 | 0.1614 |
| CA | 5 | 8.8757 | 8.6951 | 0.1211 | 0.1611 |
