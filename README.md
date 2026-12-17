# Nhận diện cảm xúc qua giọng nói

Phân loại 4 cảm xúc (giận, vui, trung tính, buồn) trên bộ dữ liệu IEMOCAP. Đồ án chạy lại baseline emotion2vec, sau đó gắn ELP-Adapter vào backbone để cải thiện kết quả.

## Dữ liệu

[IEMOCAP](https://sail.usc.edu/iemocap/) gồm 10 người nói trong 5 phiên. Đồ án dùng 5.531 câu, gộp nhãn `excited` vào `happy`.

Dữ liệu cần đăng ký với USC để được cấp quyền nên không kèm trong repo.

## Mô hình

| | Baseline | ELP-Adapter |
|---|---|---|
| Backbone | emotion2vec_base, đóng băng | emotion2vec_base, đóng băng |
| Phần huấn luyện | Bộ phân loại | Adapter, LayerNorm và bộ phân loại |
| Tham số huấn luyện | 0,20 triệu | 9,66 triệu |

## Kết quả

Đánh giá 5 fold, mỗi fold lấy một phiên làm tập test nên người nói trong tập test không có trong tập huấn luyện.

| Mô hình | WA | UA | Weighted F1 |
|---|---|---|---|
| emotion2vec (bài báo) | 71,79 | – | – |
| Baseline | 72,37 | 73,15 | 72,38 |
| ELP-Adapter | **74,78** | **75,18** | **74,59** |

Kết quả tính bằng %, chạy với một seed. WA là accuracy, UA là trung bình recall của các lớp.

<img src="images/confusion_matrix.png" width="480">

Lớp trung tính dễ bị nhầm nhất, chỉ đúng 68,3% ở cả hai mô hình.

## Cách chạy

- `01_baseline_emotion2vec.ipynb`: chạy trên Google Colab, đặt file IEMOCAP trong Google Drive.
- `02_emotion2vec_elp_adapter.ipynb`: chạy trên Kaggle với GPU T4, thêm IEMOCAP dưới dạng dataset riêng tư.

## Tài liệu tham khảo

- Z. Ma et al., "emotion2vec: Self-Supervised Pre-Training for Speech Emotion Representation", Findings of ACL 2024. [Mã nguồn](https://github.com/ddlBoJack/emotion2vec)
- N. Inoue et al., "ELP-Adapters: Parameter Efficient Adapter Tuning for Various Speech Processing Tasks", 2024.
- C. Busso et al., "IEMOCAP: Interactive emotional dyadic motion capture database", 2008.

Đồ án thiết kế, Đại học Bách khoa Hà Nội.
