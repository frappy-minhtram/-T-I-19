# Phạm vi Dự án: EpiNet (Đề tài 19)

## 1. Tên đề tài và Mục tiêu
- **Tên đề tài:** EpiNet: mô phỏng lây lan dịch bệnh theo mô hình SIR trên mạng tiếp xúc và so sánh chiến lược tiêm chủng, kèm chứng minh hình thức bằng Lean 4.
- **Mục tiêu:** Xây dựng phần mềm hoàn chỉnh mô phỏng sự lây lan dịch bệnh trên mạng lưới người quen biết theo mô hình SIR, từ đó so sánh hiệu quả của 5 chiến lược chọn người tiêm chủng trong điều kiện thiếu vaccine, đi kèm hệ thống chứng minh toán học (T1–T6) và kiểm chứng hình thức bằng Lean 4.

## 2. Câu hỏi nghiên cứu
- **Câu hỏi chính:** Với ngân sách tối đa $k$ liều vaccine, nên chọn tiêm cho những ai để kỳ vọng số người từng nhiễm bệnh là ít nhất trên từng loại mạng?
- **Câu hỏi phụ:** Vì sao mạng phi tỷ lệ (scale-free, có một số ít nút "hub" bậc rất cao) lại dễ tổn thương trước các chiến lược tấn công/tiêm chủng có chủ đích?

## 3. Ranh giới phạm vi (Trong phạm vi / Ngoài phạm vi)

| Khía cạnh | Trong phạm vi (In-Scope) | Ngoài phạm vi (Out-of-Scope) |
| :--- | :--- | :--- |
| **Đối tượng & Mô hình dịch** | Mạng tiếp xúc tĩnh (đỉnh là người, cạnh là tiếp xúc). Mô hình chính: SIR rời rạc; mở rộng bắt buộc (F5): SEIR, SIR thời gian liên tục, mạng nhiều lớp. | Mạng thay đổi theo thời gian (temporal network), dữ liệu y tế thật của một bệnh cụ thể. |
| **Loại mạng lưới** | Mạng tự sinh: Erdős–Rényi $G(n,p)$, Watts–Strogatz, Barabási–Albert. Hai mạng dữ liệu thật: SocioPatterns và 1 mạng SNAP cỡ nhỏ. | Các bộ dữ liệu mạng khác ngoài danh sách trên. |
| **Quy mô xử lý** | Tối đa đến $10^6$ đỉnh (đảm bảo 1 lần mô phỏng mạng $10^6$ cạnh dưới 2 giây). | Mạng quy mô lớn hơn $10^6$ đỉnh. |
| **Can thiệp (Tiêm chủng)** | Chọn tối đa $k$ người để tiêm; người được tiêm miễn nhiễm hoàn toàn (đặt sẵn trạng thái $R$). So sánh 5 chiến lược (Ngẫu nhiên, Theo bậc, Theo độ trung gian, Theo đỉnh cắt, Tiêm cho láng giềng) và tham lam CELF. | Bài toán tìm tập tiêm tối ưu tuyệt đối (NP-hard), vaccine có hiệu lực một phần. |
| **Thời gian & Mở rộng** | Thực hiện trong 10 ngày (17/12/2026 – 26/12/2026). Đáp ứng đầy đủ F1–F5, T1–T6, N1–N4 và Lean 4 (M6). | Các hạng mục thuộc phần "Hướng mở rộng" của đề (network dismantling, truy vết nguồn lây). |

## 4. Phát biểu mô hình hình thức (M1)

### 4.1. Ký hiệu toán học
- **Dữ liệu vào (Input):**
  - Đồ thị vô hướng biểu diễn mạng tiếp xúc $G = (V, E)$, trong đó $\vert{}V\vert{} = n$ là số người, $\vert{}E\vert{} = m$ là số cặp tiếp xúc.
  - Xác suất lây nhiễm qua một cạnh trong mỗi bước thời gian: $\beta \in [0, 1]$.
  - Xác suất hồi phục của một đỉnh đang nhiễm trong mỗi bước thời gian: $\gamma \in [0, 1]$.
  - Ngân sách vaccine (số liều tối đa): $k \in \mathbb{N}$ ($0 \le k \le n$).
  - Tập đỉnh nguồn lây ban đầu: $I_0 \subseteq V$ ($I_0 \neq \emptyset$).
- **Biến quyết định & Ràng buộc (Decision Variable & Constraints):**
  - Tập đỉnh được chọn tiêm chủng $W \subseteq V$ thỏa mãn ràng buộc ngân sách $\vert{}W\vert{} \le k$ (và thông thường $W \cap I_0 = \emptyset$).
  - Trạng thái của mỗi đỉnh $v \in V$ tại bước $t \ge 0$ thuộc tập $\{S, I, R\}$:
    - $t = 0$: $v \in W \implies \text{state}_0(v) = R$; $v \in I_0 \setminus W \implies \text{state}_0(v) = I$; các đỉnh còn lại ở trạng thái $S$.
- **Quy tắc chuyển trạng thái mỗi bước $t \to t+1$:**
  - Mỗi đỉnh $u$ đang ở trạng thái $I$ sẽ lây cho từng láng giềng $v$ đang ở trạng thái $S$ (với $(u, v) \in E$) một cách độc lập với xác suất $\beta$.
  - Mỗi đỉnh $u$ đang ở trạng thái $I$ chuyển sang trạng thái $R$ với xác suất $\gamma$.
  - Các đỉnh ở trạng thái $R$ giữ nguyên trạng thái $R$ (miễn nhiễm vĩnh viễn). Quá trình dừng khi không còn đỉnh nào ở trạng thái $I$.
- **Dữ liệu ra & Hàm mục tiêu (Output & Objective):**
  - Gọi $T(W)$ là tập các đỉnh từng ở trạng thái $I$ tính từ $t = 0$ đến khi dịch kết thúc.
  - Mục tiêu của chiến lược tiêm chủng là chọn $W$ (với $\vert{}W\vert{} \le k$) sao cho **cực tiểu hóa kỳ vọng số đỉnh từng nhiễm bệnh**: $\min_{\vert{}W\vert{} \le k} \mathbb{E}[\vert{}T(W)\vert{}]$.

### 4.2. Bảng ánh xạ Thực tiễn ↔ Toán học

| Đối tượng thực tiễn | Đối tượng toán học |
| :--- | :--- |
| Một cá nhân trong cộng đồng | Một đỉnh $v \in V$ |
| Sự tiếp xúc có khả năng lây bệnh giữa hai người | Một cạnh $e = (u, v) \in E$ |
| Tình trạng sức khỏe (Khỏe / Đ )
