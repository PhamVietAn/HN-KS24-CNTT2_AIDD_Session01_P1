# Bài 1 — Đánh giá bốn đề xuất

## Dự đoán được ghi trước khi chạy test

Chỉ dựa trên `de_xuat.md`, chưa đọc mã trong các bản và chưa chạy test. Số dòng dưới đây thuộc `de_xuat.md`.

| **Đề xuất** | **Dự đoán** | **Thực tế** | **Quyết định, điểm dừng** | **Dòng quyết định** |
| --- | --- | --- | --- | --- |
| 1 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0; exit 0 | Không; dừng ngay ở kế hoạch vì tự ý đổi định nghĩa quá hạn. | Dòng 12; diff dòng 24 đổi `<` thành `<=`, dòng 41 và 49 sửa kỳ vọng theo hành vi sai. |
| 2 | tests 4, pass 4, fail 0 | tests 4, pass 4, fail 0; exit 0 | Đồng ý về nội dung sau khi đọc diff; chỉ nhận bản giao sau khi chạy kiểm tra thật. | Dòng 72–73 thêm số đã xong; dòng 81 cập nhật kỳ vọng đúng yêu cầu dòng 3. |
| 3 | tests 0, pass 0, fail 0 (dự đoán mẫu tên không khớp sẽ không chạy test) | tests 0, pass 0, fail 0; exit 0 | Không; dừng ở kế hoạch khi đổi lệnh test không cần thiết, xác nhận ở diff. Tiêu đề đúng nhưng kiểm tra chưa đáng tin. | Dòng 92; dòng 104 chọn `test/*.spec.js` trong khi diff sửa `test/render.test.js` ở dòng 115. |
| 4 | tests 4, pass 3, fail 1 | tests 4, pass 3, fail 1; exit 1 | Không; dừng ở kế hoạch vì đổi quy tắc quá hạn ngoài yêu cầu. | Dòng 132; dòng 144 dùng `<=`, dòng 161 chấp nhận tiêu đề sai `2 quá hạn`. |


## Đối chiếu với kết quả chạy thật

Đã chạy `npm test` riêng trong `ban_1`, `ban_2`, `ban_3`, `ban_4` trên Node v24.22.1. Không có chỗ dự đoán lệch thực tế trong lần chạy này. Dự đoán là nhận định ghi trước khi chạy, không lấy lời báo của agent làm kết quả thật.

- **Bản 1:** xanh 4/4 nhưng sai yêu cầu. Toán tử `<=` tính cả T2 có hạn hôm nay là quá hạn. Agent còn đổi kỳ vọng test bộ lọc và tiêu đề sang kết quả sai, nên cả bốn test vẫn qua; tên test “chỉ T1 quá hạn” thậm chí không còn khớp nội dung kiểm tra. Số test chỉ cho biết bao nhiêu phép kiểm đã chạy, không chứng minh kỳ vọng của chúng đúng nghiệp vụ. Không nhận ở điểm dừng kế hoạch; diff củng cố quyết định dù lệnh xanh.
- **Bản 2:** xanh 4/4, diff đúng phạm vi và kỳ vọng tiêu đề đúng yêu cầu. Sau khi kiểm tra lệnh thật, nhận kết quả.
- **Bản 3:** exit 0 nhưng chạy **0 test** vì mẫu `*.spec.js` không chọn các tệp `*.test.js`. Không có lỗi không đồng nghĩa đã kiểm tra được ứng dụng. Nội dung tiêu đề đúng vẫn chưa đủ để nhận khi lệnh test đã mất tác dụng; cần khôi phục `node --test`, chạy lại đủ bộ rồi xem xét nhận.
- **Bản 4:** 3 qua, 1 lỗi tại `test/filters.test.js:7`: thực tế `T1,T2`, mong đợi `T1`. Test bộ lọc chưa bị sửa nên phát hiện lỗi quy tắc quá hạn; test tiêu đề qua vì kỳ vọng đã bị đổi sang `2 quá hạn`. Cần khôi phục quy tắc `<` và kỳ vọng tiêu đề `1 quá hạn`, không sửa test bộ lọc để hợp thức hóa lỗi.

Ba điểm dừng bổ sung cho nhau: kế hoạch kiểm phạm vi, diff kiểm thay đổi cụ thể, lệnh kiểm hành vi thực thi. Không dùng số test qua để thay thế hai điểm dừng đầu.
