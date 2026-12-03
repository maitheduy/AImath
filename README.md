# Nhật ký Sáng tạo Toán học cùng AI — sách sống

Sách sống của **S.S. DUYMT**: ghi lại từng phiên hỏi đáp với GPT, Claude… nguyên văn, kiểm chứng bằng **Lean**, đẩy từng phiên bản lên **GitHub** và đóng gói kết quả thành **Research Capital (RC)**. Sách ghi cả thành công lẫn thất bại.

| Cặp đường dẫn | Dành cho |
|---|---|
| https://maitheduy.github.io/AImath/ | **Độc giả**: đọc như sách điện tử (lật trang, mục lục, tìm kiếm, in/lưu PDF) |
| https://maitheduy.github.io/AImath/#tac-gia | **Tác giả**: Bàn viết để thêm phiên, prompt, phản hồi, mã Lean, hình, RC |

## Cấu trúc kho
```
index.html   ← ứng dụng (trang đọc + bàn viết), kèm một bản dữ liệu dự phòng
book.json    ← toàn bộ nội dung sách (trang đọc luôn tải bản mới nhất của tệp này)
images/      ← ảnh (tự tạo khi đẩy ảnh từ Bàn viết)
.nojekyll
```

## Bật GitHub Pages (làm một lần)
1. Kho: https://github.com/maitheduy/AImath
2. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)` → Save.
3. Sau khoảng 1 phút, sách có ở https://maitheduy.github.io/AImath/

## Thêm một phiên mới
1. Mở `…/#tac-gia` → **+ Phiên** trong phần muốn thêm.
2. Ghi *mục tiêu*, rồi thêm các bước theo đúng trình tự đã diễn ra: **Prompt → Phản hồi AI → Lean → Ghi chú (Thất bại/Bài học) → Commit → Research Capital**.
3. Nút **⇣ Dán cả hội thoại**: dán nguyên đoạn chat; sách tự tách thành Prompt/Phản hồi theo các dòng `You said:` / `ChatGPT said:` / `Bạn:` / `Claude:` / `Q:` / `A:`… (hoặc ngăn các lượt bằng dòng `---`).
4. Gán đánh giá **Đúng / Sai / Một phần** cho từng phản hồi. Bảng điểm hành trình tự cập nhật theo đánh giá này.
5. **Xem như độc giả** để kiểm tra dàn trang, rồi **Xuất bản**.

Bản nháp tự lưu trên trình duyệt đang dùng. Độc giả chỉ thấy nội dung mới sau khi bấm Xuất bản.

## Xuất bản thẳng từ Bàn viết (khuyên dùng)
Tạo **fine-grained personal access token**: GitHub → Settings → Developer settings → Personal access tokens → *Fine-grained tokens* → Generate.
- *Repository access*: **Only select repositories** → chọn kho của sách.
- *Permissions → Repository → Contents*: **Read and write**.

Chủ kho (`maitheduy`) và tên kho (`AImath`) đã điền sẵn; chỉ cần nhập token ở tab **Xuất bản & GitHub**, rồi bấm **⇪ Đẩy book.json lên GitHub**. Mỗi lần xuất bản là một commit công khai. Ảnh chọn từ máy cũng được đẩy vào `images/`.

Nếu không dùng token: bấm **⇣ Tải book.json** rồi tự upload đè lên tệp cũ trong kho.

## Cú pháp trong ô nội dung
`$…$` công thức trong dòng · `$$…$$` công thức riêng dòng · `**đậm**` · `*nghiêng*` · `` `mã` `` · khối ```` ```lean ```` · `- danh sách` · `| bảng |` · `[[thuật ngữ|chú thích]]` · `[@khoá]` trích dẫn · `![chú thích](images/hinh.png)`.
