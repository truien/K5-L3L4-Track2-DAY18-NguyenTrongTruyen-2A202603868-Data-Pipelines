# Báo cáo cá nhân — Lab 18


## 1. Thông tin

- Họ và tên:Nguyễn Trọng Truyền
- MSSV:2A202603868
- Lớp:H202
- Repo bài nộp:https://github.com/truien/K5-L3L4-Track2-DAY18-NguyenTrongTruyen-2A202603868-Data-Pipelines
- Commit được nộp: 84acf6b (code và log kiểm thử).
- Python, hệ điều hành và phiên bản dependency thực tế:Python 3.12.10; Windows 11 Home (10.0.26300); pytest 8.4.2.

## 2. Tóm tắt cách làm

Em đã hoàn thành M1–M5: so sánh batch với CDC, ghi vận đơn và outbox nguyên tử, định tuyến vào Kafka, xử lý sink, quản lý WAL và kiểm tra schema BACKWARD. Bốn lượt đối chứng cho thấy merge có crash/replay vẫn khớp Golden; append tăng từ 12 lên 16 dòng, thêm 4 dòng do replay. Toàn bộ 33 test pass, 17/17 file FROZEN nguyên vẹn. Lab mô phỏng bằng SQLite và Python cục bộ, chưa kiểm chứng trên hệ thống PostgreSQL/Kafka/Debezium thật.

## 3. Kết quả và bằng chứng

Code: [template.py](../../lab/src/template.py).
Log: [core](../../lab/results/pytest-core.txt), [edge/FROZEN](../../lab/results/pytest-edge.txt).
Commit code và log: `84acf6b`.

Lệnh kiểm tra:
- `python lab/tools/test_lab.py lab/tests/autograder -q`
- `python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q`

### M1 — Delete Visibility

Batch không thấy LX-DEL-001 và DELIVERY_FAILED của vận đơn hop; CDC có lịch sử trạng thái, delete và tombstone.

### M2 — Transactional Outbox

Ghi thành công có cả hai bảng; lỗi thì rollback cả hai. Routing đúng topic, key và headers.

### M3 — Crash-and-Replay Proof

Merge không crash và có replay đều có 5 dòng, tổng 2.650.000 VND và cùng SHA-256. Append không crash có 12 dòng; có replay có 16 dòng, tăng thêm 4 dòng do replay.

### M4 — Replication Slot Hygiene

Lag đạt 50.918 byte, vượt ngưỡng 32.768 byte. Heartbeat đưa lag về 0; drop slot và reclaim đưa retained WAL về 0.

### M5 — Schema Evolution BACKWARD

Chấp nhận v1/v2. Từ chối v3 vì customs_clearance_code bắt buộc thiếu default; từ chối v4 vì đổi kiểu cod_amount_vnd.

### Tham khảo Docker/dbt

Em chưa thực hiện phần tham khảo Docker/dbt; bài làm tập trung vào M1–M5 với engine mô phỏng cục bộ.

## 4. Quyết định kỹ thuật

Em ghi sink trước khi commit offset để tránh bỏ sót sự kiện khi crash. Đổi lại, sự kiện có thể được xử lý lặp; merge giữ kết quả đúng, append tạo thêm dòng. Lab dùng engine cục bộ, chưa kiểm chứng lỗi và tải trên hệ thống production.

## 5. Khó khăn và cách xử lý

Em gặp lỗi đặt sai nhánh else khiến sink merge gọi append, quên nạp dữ liệu Golden và thiếu khóa trong return. Em sửa điều kiện, bổ sung lượt Golden và các trường trả về, sau đó chạy lại test.

## 6. Tự đánh giá và sử dụng AI

Em đã hoàn thành M1–M5 theo kiểm thử: 33 test pass, FROZEN 17/17; chưa thực hiện Docker/dbt. Em dùng ChatGPT để giải thích kiến thức, hướng dẫn và cung cấp code, phân tích lỗi, hỗ trợ diễn đạt báo cáo. Em tự chạy chương trình và test để kiểm chứng. Kết quả test chưa thay thế đánh giá đầy đủ theo rubric và vấn đáp.

## 7. Tài liệu tham khảo

- README.md và tài liệu hướng dẫn trong docs/.
- Mã nguồn pipeline_engine.py được cấp.
