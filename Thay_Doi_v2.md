# Thay đổi giữa bản gốc và bản v2

Ba tệp gốc giữ nguyên. Cột "Cũ" và "Mới" được trích tự động từ chính các tệp.

| Tệp v2 | Số chỗ sửa |
|---|---|
| [Slide giữa kỳ](Slide_Giua_Ky_Nhom_20-v2.pptx) | 4 chỗ trên slide, 2 chỗ trong ghi chú, thêm 1 slide |
| [Slide cuối kỳ](Slide_Cuoi_Ky_Nhom_20-v2.pptx) | 14 chỗ trên slide, 24 chỗ trong ghi chú, thêm 5 slide, chuyển 9 slide xuống dự phòng |
| [Báo cáo](Report_Nhom_20-v2.pdf) | 45 chỗ, vẽ lại Hình 7, còn 6 chỗ chờ log |

Xem báo cáo có tô màu tại [Report_Nhom_20-so-sanh.pdf](Report_Nhom_20-so-sanh.pdf): xanh là thêm, đỏ gạch ngang là xóa, cam là chờ log.

## Cố ý giữ nguyên

- Slide 13 giữa kỳ (Checkpoint Results), cả bảng số và ghi chú.
- Mọi số đo cuối kỳ trong bảng và biểu đồ. Bản v2 chỉ bỏ con số −26.44% GFLOPs ở các vị trí nổi bật; bảng số liệu và phương trình (4.8) vẫn còn.

## Slide giữa kỳ

| Vị trí | Cũ | Mới | Lý do |
|---|---|---|---|
| Slide 4, bảng | (không có) | Examples / DCP (2009), CAP (2015) / GridDehazeNet (2019) / MB-TaylorFormer V2 (2025) / DehazeDDPM (2023) | Nêu tên và năm của phương pháp đại diện cho từng hướng |
| Slide 4, ghi chú | Diffusion phục hồi ảnh qua nhiều bước khử nhiễu nên độ trễ lớn. | Diffusion, ví dụ DehazeDDPM, phục hồi ảnh qua nhiều bước khử nhiễu nên độ trễ lớn. | Khớp với cột Examples |
| Slide 5, chữ | (không có) | Depth priors from Depth Anything V2 guide dehazing.   Source: Zuo et al., 2026 (arXiv:2601.06909). | Slide chỉ có hình, chưa có ý chính và nguồn |
| Slide 6, chữ | (không có) | Linear attention from Taylor expansion, in a multi-branch encoder–decoder.   Source: Jin et al., 2025 (arXiv:2501.04486). | Slide chỉ có hình, chưa có ý chính và nguồn |
| Slide 9, chữ | (không có) | The two-stage, low-frequency-first design is based on WDMamba (Sun et al., 2025, arXiv:2505.04369). | Ghi rõ nguồn của thiết kế hai giai đoạn |
| Slide 9, ghi chú | Mô hình gồm hai giai đoạn. | Mô hình gồm hai giai đoạn. Cách chia này, phục hồi tần số thấp trước rồi tinh chỉnh chi tiết, dựa trên WDMamba. Điểm khác ở giai đoạn này là LFRN của nhóm dùng Attention thay cho Mamba. | Ghi rõ nguồn của thiết kế hai giai đoạn |
| Slide 16 mới | (không có) | References | Bản cũ không có tài liệu tham khảo; phụ lục chuyển thành slide 17 |

Ở slide 4, chữ trong bảng giảm từ 18 xuống 16 pt để đủ chỗ cho cột mới.

## Slide cuối kỳ

| Vị trí | Cũ | Mới | Lý do |
|---|---|---|---|
| Slide 1, ghi chú | Tham chiếu: Report, phần Tóm tắt và mục 6.2. | Tham chiếu: Report, phần Tóm tắt và mục 6.4. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 4, bảng | (không có) | Examples / DCP (2009), CAP (2015) / GridDehazeNet (2019) / MB-TaylorFormer V2 (2025) / DehazeDDPM (2023) | Nêu tên và năm của phương pháp đại diện cho từng hướng |
| Slide 4, chữ | (không có) | Direct reference for this work: WDMamba (wavelet and Mamba, 2025). | Chỉ ra công trình gần nhất với đề tài |
| Slide 4, ghi chú | Tiên nghiệm vật lý, ví dụ DCP và CAP, phụ thuộc vào giả định về cảnh. CNN, ví dụ GridDehazeNet, hạn chế về ngữ cảnh rộng. Transformer, ví dụ MB-TaylorFormer V2, có chi phí tính toán và bộ nhớ cao hơn. Diffusion cần nhiều bước suy luận. | Tiên nghiệm vật lý, ví dụ DCP và CAP, phụ thuộc vào giả định về cảnh. CNN, ví dụ GridDehazeNet, hạn chế về ngữ cảnh rộng. Transformer, ví dụ MB-TaylorFormer V2, có chi phí tính toán và bộ nhớ cao hơn. Diffusion, ví dụ DehazeDDPM, cần nhiều bước suy luận. | Khớp với cột Examples; báo cáo có thêm mục 2.5 |
| Slide 4, ghi chú | Tham chiếu: Report, mục 4.1.3, Bảng 3. | Tham chiếu: Report, mục 2.5 và 4.1.3, Bảng 3. | Khớp với cột Examples; báo cáo có thêm mục 2.5 |
| Slide 10 → 7, chữ | (không có) | Two-stage design and LFRN follow WDMamba (Sun et al., 2025). | Ghi rõ phần kế thừa |
| Slide 14 → 12, chữ | (không có) | Learned baselines use the authors' published weights; they were not retrained on these splits. | Nêu nguồn trọng số đối chứng |
| Slide 14 → 12, ghi chú | (không có) | Các mạng học sâu đối chứng dùng trọng số do tác giả công bố, không huấn luyện lại trên cách chia dữ liệu này. | Nêu nguồn trọng số đối chứng |
| Slide 14 → 12, ghi chú | Tham chiếu: Report, mục 4.1.1 và 4.1.2, Bảng 2. | Tham chiếu: Report, mục 4.1.1 đến 4.1.3, Bảng 2. | Nêu nguồn trọng số đối chứng |
| Slide 16 → 13, chữ | (không có) | Learned baselines: published weights, not retrained on our splits. | Đối chứng không được huấn luyện lại trên cách chia của nhóm |
| Slide 17 → 14, chữ | (không có) | Learned baselines: published weights, not retrained on our splits. | Đối chứng không được huấn luyện lại trên cách chia của nhóm |
| Slide 18 → 15, chữ | (không có) | LightWaveDehaze was trained on I-HAZE; learned baselines use published weights, not retrained on our splits. | Đối chứng không được huấn luyện lại trên cách chia của nhóm |
| Slide 18 → 15, ghi chú | Khác với sương nhân tạo, ở đây chất lượng và tốc độ cùng tăng. | Không quy mức 4.523 dB cho kiến trúc: mô hình của nhóm được huấn luyện trên I-HAZE, còn WDMamba dùng trọng số công bố. Muốn tách phần đóng góp của kiến trúc, cần huấn luyện lại WDMamba trên cùng cách chia. | Mức +4.523 dB không quy được cho kiến trúc |
| Slide 19 → 16, chữ | (không có) | LightWaveDehaze was trained on O-HAZE; learned baselines use published weights, not retrained on our splits. | Đối chứng không được huấn luyện lại trên cách chia của nhóm |
| Slide 19 → 16, ghi chú | Tập kiểm thử cũng chỉ có 5 ảnh, nên cần diễn giải thận trọng. | WDMamba đo được 27.250 dB, gần với mức 27.22 dB trong công bố, nên so sánh ở đây sát hơn so với I-HAZE. Tập kiểm thử cũng chỉ có 5 ảnh, nên cần diễn giải thận trọng. | Cho biết phép so sánh nào sát hơn |
| Slide 20 → 17, chữ | Model cost: 33.74% fewer parameters (11.256 M to 7.458 M) and 26.44% fewer GFLOPs (38.840 to 28.570). | Model cost: 33.74% fewer parameters (11.256 M to 7.458 M). | Bỏ −26.44% GFLOPs khỏi vị trí nổi bật; nêu điều kiện so sánh |
| Slide 20 → 17, chữ | I-HAZE and O-HAZE results are based on 5 test images each. | I-HAZE and O-HAZE have 5 test images each; WDMamba was not retrained on our splits. | Bỏ −26.44% GFLOPs khỏi vị trí nổi bật; nêu điều kiện so sánh |
| Slide 20 → 17, ghi chú | FPS và SSIM tăng trên cả bốn tập. PSNR giảm 0.583 và 0.800 dB trên sương nhân tạo, tăng 4.523 và 0.610 dB trên sương thực. | FPS tăng trên cả bốn tập. SSIM cao hơn 0.0005 đến 0.0059, là mức chênh nhỏ và chỉ từ một lần chạy. PSNR giảm 0.583 và 0.800 dB trên sương nhân tạo, tăng 4.523 và 0.610 dB trên sương thực. | Mức chênh SSIM rất nhỏ; GFLOPs của WDMamba cần đo lại |
| Slide 20 → 17, ghi chú | Về chi phí, mô hình giảm 33.74% tham số, từ 11.256 xuống 7.458 triệu, và giảm 26.44% GFLOPs, từ 38.840 xuống 28.570. | Về chi phí, mô hình giảm 33.74% tham số, từ 11.256 xuống 7.458 triệu. Nếu được hỏi về GFLOPs: số 38.840 của WDMamba trùng với bài gốc và có thể theo quy ước đếm khác, nên nhóm chưa dùng mức giảm 26.44% cho tới khi đo lại. | Mức chênh SSIM rất nhỏ; GFLOPs của WDMamba cần đo lại |
| Slide 22 → 19, ghi chú | Tham chiếu: Report, mục 5.1, Bảng 11. | Tham chiếu: Report, mục 5.1, Bảng 13. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 24 → 20, ghi chú | Tham chiếu: Report, mục 5.3, Bảng 13. | Tham chiếu: Report, mục 5.3, Bảng 15. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 26 → 21, ghi chú | Tham chiếu: Report, mục 5.5, Bảng 15. | Tham chiếu: Report, mục 5.5, Bảng 17. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 30 → 25, thẻ số | −26.44% GFLOPs | +9.73–11.15% QSS on the two SOTS datasets | Mức giảm GFLOPs chưa chắc cùng quy ước đếm; thay bằng mức tăng QSS đã có ở slide 20 cũ |
| Slide 30 → 25, chữ | LightWaveDehaze combines Wavelet–Mamba restoration, a compact DEN, and two residual adapters, trained with MSE, L1, and edge loss. | LightWaveDehaze keeps the Wavelet–Mamba stage of WDMamba, cuts DEN from 6 to 2 U-Blocks per group, and adds two residual adapters. | Ghi rõ phần kế thừa, biên độ SSIM, mức đạt mục tiêu và điều chưa đo |
| Slide 30 → 25, chữ | SSIM increased on all four datasets. PSNR increased on real haze and decreased on synthetic haze. | SSIM was 0.0005–0.0059 higher on all four datasets (single run). PSNR increased on real haze and decreased on synthetic haze. | Ghi rõ phần kế thừa, biên độ SSIM, mức đạt mục tiêu và điều chưa đo |
| Slide 30 → 25, chữ | On SOTS-ITS, the two adapters raised PSNR from 29.312 to 29.727 dB and lowered throughput from 36.020 to 34.628 FPS. | All three SOTS targets were met. Speed on an edge device has not been measured. | Ghi rõ phần kế thừa, biên độ SSIM, mức đạt mục tiêu và điều chưa đo |
| Slide 30 → 25, ghi chú | LightWaveDehaze giữ nhánh Wavelet-Mamba để phục hồi tần số thấp, dùng DEN tinh gọn và bổ sung hai adapter. Mô hình huấn luyện bằng MSE, L1 và edge loss. | LightWaveDehaze giữ nhánh Wavelet-Mamba của WDMamba để phục hồi tần số thấp, dùng DEN tinh gọn và bổ sung hai adapter. Mô hình huấn luyện bằng MSE, L1 và edge loss. | Khớp với nội dung mới của slide |
| Slide 30 → 25, ghi chú | So với WDMamba, mô hình giảm 33.74% tham số, giảm 26.44% GFLOPs và tăng FPS từ 6.77% đến 33.63% trên A100. SSIM tăng trên cả bốn tập. PSNR giảm trên sương nhân tạo và tăng trên sương thực. | So với WDMamba, mô hình giảm 33.74% tham số và tăng FPS từ 6.77% đến 33.63% trên A100. SSIM cao hơn 0.0005 đến 0.0059 trên cả bốn tập. QSS tăng 9.73% trên SOTS-ITS và 11.15% trên SOTS-OTS. PSNR giảm trên sương nhân tạo và tăng trên sương thực. | Khớp với nội dung mới của slide |
| Slide 30 → 25, ghi chú | (không có) | Trên hai tập SOTS, mô hình đạt cả ba ngưỡng PSNR, SSIM và QSS đã đặt ra. | Khớp với nội dung mới của slide |
| Slide 30 → 25, ghi chú | Tham chiếu: Report, mục 6.1; phạm vi thực nghiệm ở mục 1.5 và 4.1. | Tham chiếu: Report, mục 6.1 và 6.2; phạm vi thực nghiệm ở mục 1.5 và 4.1. | Khớp với nội dung mới của slide |
| Slide 31 → 26, ghi chú | Nếu có câu hỏi về quá trình huấn luyện, chuyển sang hai slide dự phòng. | Slide dự phòng: UDPNet (27), MB-TaylorFormer V2 (28), Mamba và tích chập (29), cấu hình huấn luyện (30), năm ablation phụ (31 đến 35), đường cong huấn luyện (36 và 37), số đo so với công bố (38). | Slide dự phòng tăng từ 2 lên 12 |
| Slide 23 → 31, ghi chú | Tham chiếu: Report, mục 5.2, Bảng 12. | Tham chiếu: Report, mục 5.2, Bảng 14. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 25 → 32, ghi chú | Tham chiếu: Report, mục 5.4, Bảng 14. | Tham chiếu: Report, mục 5.4, Bảng 16. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 27 → 33, ghi chú | Tham chiếu: Report, mục 5.6, Bảng 16. | Tham chiếu: Report, mục 5.6, Bảng 18. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 28 → 34, ghi chú | Tham chiếu: Report, mục 5.7, Bảng 17. | Tham chiếu: Report, mục 5.7, Bảng 19. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 29 → 35, ghi chú | Tham chiếu: Report, mục 5.8, Bảng 18. | Tham chiếu: Report, mục 5.8, Bảng 20. | Số bảng, số mục trong báo cáo v2 đã đổi |
| Slide 32 → 36, ghi chú | Tham chiếu: Report, mục 4.8. | Tham chiếu: Report, mục 4.8, Hình 9. | Báo cáo v2 đã có hình đường cong |
| Slide 33 → 37, ghi chú | Tham chiếu: Report, mục 4.8. | Tham chiếu: Report, mục 4.8, Hình 9. | Báo cáo v2 đã có hình đường cong |

Ở slide 4, chữ trong bảng giảm từ 18 xuống 16 pt để đủ chỗ cho cột mới.

### Slide mới

| Slide v2 | Tiêu đề | Vì sao thêm |
|---|---|---|
| 8 | Inherited vs. New | Tách phần kế thừa từ WDMamba và phần của nhóm |
| 22 | Ablation Summary: Other Components | Gom năm ablation phụ để bớt slide ở phần chính |
| 23 | Targets vs. Results | Trả lời câu hỏi đạt mục tiêu tới đâu |
| 24 | Limitations and Future Work | Bản cũ chỉ nói hạn chế trong ghi chú |
| 38 | Backup: Measured vs. Published PSNR | Dùng khi bị hỏi về độ tin cậy của số đối chứng |

### Số slide cũ và mới

| Cũ | Mới | Tiêu đề |
|---|---|---|
| 1 | 1 | LightWaveDehaze |
| 2 | 2 | Problem Statement |
| 3 | 3 | Why Dehazing Is Needed |
| 4 | 4 | Existing Dehazing Approaches |
| 5 | 27 (dự phòng) | UDPNet |
| 6 | 28 (dự phòng) | MB-TaylorFormer V2 |
| 7 | 29 (dự phòng) | Combining Strengths |
| 8 | 5 | Frequency-Domain Observation |
| 9 | 6 | Frequency-Swap Observation |
| 10 | 7 | Overall Architecture |
| 11 | 9 | LFRN: Low-Frequency Restoration |
| 12 | 10 | Compact DEN and Residual Adapters |
| 13 | 11 | Loss Function and Backpropagation |
| 14 | 12 | Expanded Datasets and Evaluation Hardware |
| 15 | 30 (dự phòng) | Training Configuration |
| 16 | 13 | Results: SOTS-ITS (Synthetic Indoor) |
| 17 | 14 | Results: SOTS-OTS (Synthetic Outdoor) |
| 18 | 15 | Results: I-HAZE (Real Indoor) |
| 19 | 16 | Results: O-HAZE (Real Outdoor) |
| 20 | 17 | Direct Comparison with WDMamba |
| 21 | 18 | Quality–Throughput Trade-off |
| 22 | 19 | Ablation 1: Processing Stages |
| 23 | 31 (dự phòng) | Ablation 2: Input Domain (Wavelet vs. RGB) |
| 24 | 20 | Ablation 3: Mamba vs. Self-Attention |
| 25 | 32 (dự phòng) | Ablation 4: LFRN Depth |
| 26 | 21 | Ablation 5: DEN Depth |
| 27 | 33 (dự phòng) | Ablation 6: Residual Adapters |
| 28 | 34 (dự phòng) | Ablation 7: Fourier Branch in FEM |
| 29 | 35 (dự phòng) | Ablation 8: Composite Loss Terms |
| 30 | 25 | Conclusion |
| 31 | 26 | Thank You |
| 32 | 36 (dự phòng) | Backup: SOTS-ITS Training Curves (PSNR and SSIM) |
| 33 | 37 (dự phòng) | Backup: SOTS-ITS Training Curve (MSE Component) |

## Báo cáo

Trang là số in ở chân trang của bản v2, nơi mục đó bắt đầu.

| Mục | Trang | Cũ | Mới | Lý do |
|---|---|---|---|---|
| Tóm tắt đề tài | 4 | , giảm tương ứng 33.74% và 26.44% so với WDMamba | ; số tham số giảm 33.74% so với WDMamba | GFLOPs của WDMamba có thể theo quy ước đếm khác |
| Tóm tắt đề tài | 4 | tăng ở cả bốn tập | cao hơn 0.0005-0.0059 | Mức chênh rất nhỏ, chỉ một lần chạy |
| Tóm tắt đề tài | 4 | (không có) | ; mỗi tập sương thực chỉ có năm ảnh kiểm thử, và các phương pháp đối chứng dùng trọng số công bố, không huấn luyện lại | Nêu điều kiện so sánh ngay trong tóm tắt |
| Tóm tắt đề tài | 4 | (không có) | Trên hai tập SOTS, mô hình đạt cả ba ngưỡng mà nhóm đặt ra: PSNR từ 25 dB, SSIM từ 0.95 và QSS trên 0.45. | Trả lời câu hỏi đạt mục tiêu tới đâu |
| Tóm tắt đề tài | 4 | (không có) | ; nhóm chưa đo trên thiết bị biên | Tránh hiểu nhầm là đã đo trên Edge Camera |
| 1.1 | 6 | (dấu cách thừa) | (bỏ) | Lỗi gõ trước dấu chấm |
| 1.4 | 7 | (không có) | Trên hai tập SOTS, nhóm đặt ba ngưỡng cụ thể từ giữa kỳ: PSNR từ 25 dB, SSIM từ 0.95 và QSS trên 0.45. QSS kết hợp chất lượng với tốc độ và được định nghĩa ở phần 4.2.4. Phần 4.9 đối chiếu kết quả với ba ngưỡng này. | Bản cũ không ghi ngưỡng nên không đối chiếu được |
| 1.5 | 7 | (không có) | Nhóm chưa đo trên thiết bị biên. | Tránh hiểu nhầm là đã đo trên Edge Camera |
| 1.6 | 7 | Đề xuất mô hình LightWaveDehaze cho bài toán khử sương ảnh đơn, gồm hai giai đoạn: phục hồi dải tần thấp bằng Haar Wavelet và Mamba để tạo ảnh khử sương thô, sau đó tinh chỉnh chi tiết để thu được ảnh đầu ra. | Xây dựng LightWaveDehaze, một biến thể tinh gọn của WDMamba [1]. Khung hai giai đoạn và nhánh phục hồi tần số thấp LFRN được kế thừa từ WDMamba; phần nhóm thay đổi là DEN, với số U-Block mỗi group giảm từ sáu xuống hai. | Khung hai giai đoạn và LFRN là của WDMamba, không phải đóng góp của nhóm |
| 1.6 | 7 | Thiết kế nhánh phục hồi chi tiết gọn nhẹ, cho phép hiệu chỉnh cả đặc trưng trung gian và ảnh đầu ra. Mô hình được huấn luyện dựa trên sai số điểm ảnh và sai số đường biên. | Bổ sung hai residual adapters: FeatureAdapter hiệu chỉnh đặc trưng trong từng group và DetailAdapter hiệu chỉnh ảnh RGB đầu ra. Mô hình được huấn luyện bằng MSE kết hợp L1 và edge loss. | Nêu đúng hai thành phần nhóm thêm vào |
| 2 | 8 | (không có) | Phần cuối chương điểm lại các công trình liên quan. | Giới thiệu mục 2.5 |
| 2.4 | 10 | (không có) | Cách chia hai giai đoạn này kế thừa từ WDMamba [1]. | Ghi rõ nguồn |
| 2.5 | 10 | (không có) | Mục mới "Công trình liên quan". Các phương pháp khử sương sớm dựa vào tiên nghiệm về ảnh. DCP [7] ước lượng độ truyền sáng từ kênh tối cục bộ, còn CAP [8] suy ra độ sâu từ độ sáng và độ bão hòa. Hai cách này không cần huấn luyện mạng sâu, nhưng kết quả phụ thuộc vào việc cảnh có thỏa giả định hay không. Các mạng học sâu học ánh xạ khử sương từ dữ liệu ghép cặp. GridDehazeNet [9] trao đổi đặc trưng giữa các nhánh … (xem đủ ở bản so sánh) | Bản cũ không có phần điểm công trình liên quan; bổ sung HazeWaveNet |
| 3.1.3 | 11 | giảm độ sâu DEN xuống ba groups với hai U-Blocks/group | giữ ba groups của DEN nhưng giảm từ sáu xuống hai U-Blocks/group | WDMamba cũng có ba group, nên phần giảm chỉ là số block |
| 3.2 | 11 | (không có) | từ WDMamba [1] | Ghi rõ nguồn |
| 3.3.3 | 13 | (không có) | Đây cũng là cấu hình LFRN của WDMamba [1]; nhóm giữ nguyên và chỉ thay đổi độ sâu trong thí nghiệm ở phần 5.4. | Bản cũ không nói cấu hình này lấy nguyên từ WDMamba |
| 3.4.1 | 13 | (không có) | Bản gốc trong WDMamba cũng có ba group nhưng mỗi group sáu block cho sương nhân tạo và bốn block cho sương thực [1]. | Cho biết mốc trước khi rút gọn |
| 3.5 | 14 | Nhờ đó, mạng bắt đầu thích nghi từ đầu ra của cấu hình tinh gọn trước khi học phần bù. | Nhờ đó, adapter không làm thay đổi đầu ra của mạng tinh gọn lúc khởi tạo, rồi mới học dần phần bù. | "Thích nghi" mâu thuẫn với huấn luyện từ trọng số ngẫu nhiên |
| 3.8 | 16 | (không có) | ; cấu hình [1,2,2,4] | Bảng cũ không ghi cấu hình gốc |
| 3.8 | 16 | Giữ hướng thiết kế; cấu hình [1,2,2,4] | Giữ nguyên cấu hình [1,2,2,4] | LFRN không thay đổi |
| 3.8 | 16 | (không có) | ; 3 groups, 6 U-Blocks/group (sương nhân tạo) hoặc 4 (sương thực) | Bảng cũ không ghi cấu hình gốc |
| 3.8 | 16 | khi thích nghi | , không có contrastive regularization | "Thích nghi" mâu thuẫn với huấn luyện từ trọng số ngẫu nhiên |
| 4.1.2 | 17 | (không có) | Với năm ảnh kiểm thử, một ảnh khó cũng đủ làm thay đổi giá trị trung bình, nên kết quả trên hai tập này chỉ mang tính tham khảo. | Nêu giới hạn của tập kiểm thử năm ảnh |
| 4.1.3 | 18 | Mô hình đạt kết quả cao nhất hiện tại cho bài toán khử sương. | Đại diện cho hướng dùng thêm thông tin độ sâu; có PSNR cao nhất ở Bảng 5. | "Cao nhất hiện tại" không có nguồn chứng minh |
| 4.1.3 | 18 | (không có) | Nhóm chạy các mạng học sâu đối chứng bằng trọng số do tác giả công bố, không huấn luyện lại trên cách chia dữ liệu ở Bảng 2. LightWaveDehaze thì được huấn luyện riêng cho từng tập. Cách so sánh này có lợi cho LightWaveDehaze ở những tập mà trọng số công bố chưa từng học. | Bản cũ không nói đối chứng chạy bằng trọng số công bố |
| 4.2.4 | 20 | (không có) | QSS tăng theo hàm mũ của PSNR và tỉ lệ thuận với FPS, nên giá trị của nó phụ thuộc vào phần cứng đo. | Giải thích vì sao QSS không so được giữa các phần cứng |
| 4.4.1 | 21 | Khác với dữ liệu sương nhân tạo, cấu hình tinh gọn kết hợp huấn luyện thích nghi cải thiện đồng thời chất lượng và thông lượng trên phân chia sương thực trong nhà. | Mức chênh 4.523 dB không nên quy cho kiến trúc. LightWaveDehaze được huấn luyện trên 25 ảnh của chính I-HAZE, còn WDMamba dùng trọng số công bố. Muốn tách phần đóng góp của kiến trúc, cần huấn luyện lại WDMamba trên cùng cách chia. | Hai bên không được huấn luyện trên cùng dữ liệu |
| 4.4.2 | 21 | (không có) | WDMamba đạt 27.250 dB, gần với mức 27.22 dB trong công bố [1], nên so sánh trên O-HAZE sát hơn so với I-HAZE. Tuy vậy, chênh lệch 0.610 dB vẫn chỉ được tính trên năm ảnh. | Đối chiếu với số công bố |
| 4.6 | 23 | (không có) | , với điều kiện so sánh đã nêu ở phần 4.1.3 | Nhắc lại điều kiện so sánh |
| 4.6 | 23 | (không có) | Mức 271.81% trên I-HAZE chủ yếu đến từ chênh lệch PSNR, vì QSS tăng theo hàm mũ của PSNR; con số này chịu cùng giới hạn đã nêu ở phần 4.4.1. | Giải thích con số tăng bất thường |
| 4.7 | 24 | Kết quả trực quan | Vai trò của hai giai đoạn | Mục này không có ảnh kết quả |
| 4.7 | 24 | (không có) | Báo cáo chưa có hình so sánh ảnh khôi phục giữa các phương pháp; thiếu sót này được nêu lại ở phần 6.2. | Nói thẳng phần còn thiếu |
| 4.8 | 25 | (không có) | (Hình 9) | Dẫn tới hình mới |
| 4.8 | 25 | (không có) | PSNR trên tập huấn luyện cũng chỉ dao động quanh 30 dB, xấp xỉ validation. Mô hình vì vậy không có dấu hiệu overfit; giới hạn hiện tại nhiều khả năng nằm ở khả năng khớp dữ liệu hoặc ở cấu hình tối ưu. | Đọc thêm từ đường cong: train không cao hơn validation |
| 4.8 | 25 | (không có) | Hình 9 mới: ba đường cong PSNR, SSIM và MSE trên SOTS-ITS | Bản cũ mô tả đường cong nhưng không có hình; hình lấy từ slide 32 và 33 cũ |
| 4.9 | 26 | (không có) | Mục mới "Đối chiếu với mục tiêu". Bảng 11 đặt kết quả cạnh ba ngưỡng đã nêu ở phần 1.4. LightWaveDehaze đạt cả ba ngưỡng trên SOTS-ITS và SOTS-OTS. Hai tập sương thực không nằm trong mục tiêu ban đầu. Nếu áp cùng ngưỡng, O-HAZE chỉ đạt PSNR, còn I-HAZE không đạt ngưỡng nào. Kèm Bảng 11 (ngưỡng và kết quả) và Bảng 12 (nhóm đo và công bố) | Bản cũ không đánh giá mức độ giải quyết so với mục tiêu |
| 5 | 27 | (không có) | Các thí nghiệm dùng một random seed, nên những chênh lệch nhỏ, cỡ 0.1-0.3 dB, cần được lặp lại với nhiều seed trước khi khẳng định. | Nêu giới hạn của một seed |
| 6.1 | 31 | (không có) | của WDMamba | Ghi rõ nguồn |
| 6.1 | 31 | sau đó tinh chỉnh mô hình bằng | và huấn luyện mô hình bằng | "Tinh chỉnh" mâu thuẫn với huấn luyện từ trọng số ngẫu nhiên |
| 6.1 | 31 | và 26.44% GFLOPs | (bỏ) | GFLOPs của WDMamba có thể theo quy ước đếm khác |
| 6.1 | 31 | tăng trên cả bốn tập | cao hơn 0.0005-0.0059 trên cả bốn tập | Mức chênh rất nhỏ, chỉ một lần chạy |
| 6.1 | 31 | (không có) | Trên hai tập SOTS, mô hình đạt cả ba ngưỡng PSNR, SSIM và QSS mà nhóm đặt ra. | Trả lời câu hỏi đạt mục tiêu tới đâu |
| 6.2 | 31 | (không có) | Mục mới "Hạn chế". Hạn chế lớn nhất là nhóm chưa đo trên thiết bị biên. Mọi số FPS đều lấy trên GPU A100 80GB, nên chưa thể kết luận mô hình chạy được theo thời gian thực trên Edge Camera. So sánh với các phương pháp khác cũng chưa hoàn toàn công bằng. Các mạng đối chứng dùng trọng số công bố, còn LightWaveDehaze được huấn luyện riêng cho từng tập. MB-TaylorFormer V2 và UDPNet trong phép đo của nhóm thấp hơn công bố … (xem đủ ở bản so sánh) | Bản cũ không có mục hạn chế |
| 6.3 | 31 | (không có) | Mục mới "Hướng phát triển". Việc đầu tiên là đo lại FPS và GFLOPs của mọi phương pháp bằng cùng một chương trình, cùng độ phân giải và cùng cách đếm. Bước tiếp theo là đo độ trễ, bộ nhớ và công suất trên một thiết bị biên như NVIDIA Jetson, đồng thời đối chiếu với HazeWaveNet [14]. Để tách đóng góp của kiến trúc, WDMamba cần được huấn luyện lại trên cùng cách chia I-HAZE và O-HAZE, và các cấu hình chính cần được lặp … (xem đủ ở bản so sánh) | Bản cũ không có hướng phát triển |
| 7 | 33 | (không có) | [14] Yuanyuan Fan and Xifeng Mi. Lightweight single-image dehazing via haze-aware attention and discrete wavelet transform. Discover Computing, 29:247, 2026. doi: 10.1007/s10791-026-10150-9. | Nguồn cho mục 2.5 và 6.3 |
| 4.6 | 23 | Hình 7: chú giải đè lên nhãn trục | Hình 7 vẽ lại từ Bảng 5 đến 8, số liệu không đổi | Hình cũ khó đọc |

Đánh số đổi theo: Bảng 11 đến 19 cũ thành Bảng 13 đến 21; Hình 9 và 10 cũ thành Hình 10 và 11; mục 6.2 cũ (Phân chia công việc) thành 6.4.

### Chỗ chờ log

Báo cáo đang in các đoạn này bằng chữ cam. Khi có log, thay `\canbosung{...}` trong `BaoCao/chuong/` bằng nội dung thật.

| Mục | Trang | Nội dung cần bổ sung |
|---|---|---|
| 3.4.1 | 13 | Phương trình (3.8) chưa thể hiện hai U-Block của mỗi group. Trong WDMamba, các U-Block đứng trước FEM [1]; vị trí của chúng so với FeatureAdapter cần được đối chiếu với mã nguồn rồi bổ sung vào công thức. |
| 4.1.1 | 17 | Độ phân giải ảnh đầu vào, số lượt warm-up và phạm vi thời gian khi đo FPS trên từng tập chưa được ghi lại, nên FPS chỉ nên so sánh trong cùng một bảng. |
| 4.1.3 | 18 | Tệp trọng số cụ thể dùng cho từng tập chưa được ghi lại. Riêng WDMamba, kho mã chính thức chỉ liệt kê trọng số cho Haze4K, RESIDE-6K, NH-HAZE, Dense-Haze và O-HAZE, không có trọng số cho ITS, OTS hay I-HAZE. |
| 4.1.4 | 18 | Bảng 4 còn thiếu learning rate cực đại, số stage, số bước của mỗi stage và kích thước crop. Báo cáo cũng chưa ghi mô hình cho I-HAZE và O-HAZE được huấn luyện từ trọng số ngẫu nhiên hay từ trọng số đã học trên RESIDE. |
| 4.5 | 22 | Mức giảm 26.44% ở phương trình (4.8) cần được đo lại trước khi sử dụng. Giá trị 38.840 GFLOPs của WDMamba trùng với số trong công trình gốc [1], có thể theo quy ước đếm khác. Theo Bảng 17, mỗi U-Block thêm vào một group làm tăng 9.66 GFLOPs, nên cấu hình sáu U-Block/group ước tính khoảng 67 GFLOPs theo cách đếm của nhóm. FPS cũng cần đối chiếu: WDMamba đạt 27.5926 FPS ở Bảng 5, nhanh hơn cấu hình bốn U-Block/group ở Bảng 17 (23.460 FPS) dù có nhiều block hơn. Ngoài ra, công trình gốc dùng bốn block/group cho sương thực, nên 11.256 triệu tham số có thể không đúng với mô hình đã chạy trên O-HAZE. |
| 4.8 | 25 | Trên Hình 9, vạch early stopping nằm ở khoảng epoch 168 nhưng đường cong được vẽ tới epoch 220; lý do chưa được ghi lại. |
