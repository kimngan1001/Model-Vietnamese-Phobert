# Model-Vietnamese-Phobert

Phân loại cảm xúc câu phản hồi của sinh viên bằng PhoBERT (fine-tune trên Kaggle).

Notebook: [model-version-2.ipynb](model-version-2.ipynb)

# Dữ liệu
- Cột 'sentence' (câu phản hồi), 'sentiment' (0: negative, 1: neutral, 2: positive), 'topic' (4 chủ đề).
- Số mẫu: train 11.426 / val 1.583 / test 3.166.
- Phân bố nhãn sentiment (train): negative 5.325, neutral 458, positive 5.643 (lớp neutral rất ít).
- Nguồn dữ liệu: uitnlp/vietnamese_students_feedback

# Phương pháp
- Mô hình: 'vinai/phobert-base-v2', fine-tune cho phân loại 3 lớp.
- Tiền xử lý: tách từ tiếng Việt bằng 'pyvi'.
- Xử lý mất cân bằng: class weights (căn bậc hai nghịch đảo tần suất).
- Huấn luyện: lr 2e-5, batch 32, warmup 100 bước, tối đa 6 epoch, chọn checkpoint theo macro-F1 trên tập val (tốt nhất ở epoch 4).
- Môi trường: Kaggle, GPU Tesla T4.

# Kết quả trên tập test (Version 2)
|    Lớp   | Precision | Recall |   F1   |
|----------|-----------|--------|--------|
| negative |  0.9484   | 0.9645 | 0.9564 |
| neutral  |  0.7414   | 0.5150 | 0.6078 |
| positive |  0.9474   | 0.9635 | 0.9554 |

- Accuracy: 0.9403
- Macro-F1: 0.8399

# Hạn chế
- Lớp 'neutral' có F1 thấp hơn nhiều do ít mẫu và nhãn mơ hồ (nhiều câu neutral bị đoán thành positive/negative).
- Kết quả từ một seed (42), chưa lấy trung bình nhiều seed.

# Cách chạy lại
1. Tạo notebook trên Kaggle, import file '.ipynb', thêm dataset chứa 'train/val/test.parquet'.
2. Bật GPU và Internet, chọn Run All.
