# Hướng dẫn cho AI – Bóc tách bài học PREP và cập nhật đánh giá học viên

File này dành cho AI (Claude hoặc trợ lý khác) khi được nhờ **thêm buổi học mới từ app.prepedu.com vào repo này**, **cập nhật đánh giá học viên** hoặc **luyện nói, luyện dịch với học viên** (mục 7). Đọc hết file trước khi làm. Giữ đúng định dạng của các file đã có để mọi buổi đồng nhất.

## 1. Cấu trúc repo

| File | Vai trò |
|---|---|
| `Buổi XX - <Kỹ năng> - <Chủ đề ngắn>.md` | Nội dung một buổi: câu hỏi, đáp án, lựa chọn sai của học viên, giải thích, bài viết/nói và điểm. |
| `Common.md` | Mục lục + tổng hợp kết quả mọi buổi. |
| `Đánh giá học viên.md` | Điểm mạnh, điểm yếu, lỗi lặp lại, ưu tiên luyện tập, nhật ký nhận xét. AI đọc file này trước khi dạy hoặc chấm bài. |
| `Luyện dịch.md` | Cách làm bài luyện dịch Việt – Anh; từ khóa "luyện dịch". |
| `CLAUDE.md` | File này. |

Quy trình mỗi lần có buổi mới: **(1) bóc tách nội dung trên Prep → (2) viết file buổi → (3) cập nhật `Common.md` → (4) cập nhật `Đánh giá học viên.md` → (5) commit và push.**

## 2. Bóc tách nội dung trên Prep

Học viên phải tự đăng nhập Prep trong Chrome. AI không nhập mật khẩu, không làm lại bài, không bấm "Làm lại", "Gửi bài" hay bất cứ nút nào làm thay đổi kết quả. Chỉ xem lại kết quả đã làm.

### 2.1. Đường đi

1. Dashboard: `https://app.prepedu.com/vi/learning-dashboard`. Mỗi thẻ "Buổi N" ghi ngày, chủ đề, kỹ năng. Bấm vào **phần thân thẻ** (không phải nhãn "Buổi N") để mở bài.
2. Trang bài học có thanh bên liệt kê các section và số bài, vd: "Luyện có kiểm soát – 9/9 Exercises". Nếu thanh bên bị ẩn, mở lại URL bài học với tham số `expanded_section_sidebar=true`.
3. Bấm từng section trên thanh bên để vào trang xem lại kết quả. Dùng nút **"Bài tiếp"** ở góc dưới phải để sang bài kế tiếp trong section. Ở bài cuối nút này đổi thành "Hoàn thành": **không bấm**, quay lại trang bài học để mở section tiếp theo.
4. Nút "Thoát" ở góc trên trái đưa về dashboard.

### 2.2. Các section theo loại buổi

| Loại buổi | Section | Ghi chú |
|---|---|---|
| Phát âm | Video – Nghe mẫu | **Bỏ qua.** |
| | Luyện nghe – Phân biệt âm | Mở ra trang "Kết quả" với các thẻ Exercise. Bài 1 hiện sẵn bên dưới dạng danh sách. Các Exercise khác: bấm "Xem kết quả Exercise N" → "Xem kết quả Exercise N" lần nữa → mỗi câu một trang, chuyển bằng nút "Question N →". |
| | Luyện nói – AI chấm | Gồm trắc nghiệm, chọn từ nhấn mạnh và thu âm có điểm. |
| Từ vựng | Flashcard – Ghi nhớ từ · Luyện nhận diện từ · Đọc hiểu & Viết ngắn · Vocab in Action – Từ nền tảng · Vocab Challenge – Từ mở rộng | Lấy hết. |
| Ngữ pháp | Video – Giải thích cấu trúc | **Bỏ qua**, kể cả câu hỏi tương tác trong video. |
| | Luyện nhận dạng cấu trúc · Luyện có kiểm soát | Lấy hết. |
| | Viết & Nói tự do | Mở ra một trang video. Bấm **"Xem kết quả"** ở dưới video để vào chế độ xem lại. Trang đầu là câu hỏi tương tác trong video, ghi thành **Bài 1**. Sau đó "Bài tiếp" để lấy các bài còn lại. |

### 2.3. Đọc trang kết quả

- **Mở giải thích:** các mục "Giải thích đáp án" và "Bài mẫu" bị thu gọn. Chạy đoạn JavaScript dưới đây trong tab để mở hết và đánh dấu lựa chọn của học viên, rồi đọc toàn bộ chữ trên trang (get_page_text).

  ```js
  const els=[...document.querySelectorAll('*')].filter(e=>e.childElementCount===0&&['Giải thích đáp án','Bài mẫu'].includes(e.textContent.trim())&&e.offsetParent!==null);
  els.forEach(e=>e.click());
  document.querySelectorAll('label').forEach(l=>{if(l.dataset.mk)return;const i=l.querySelector('input');if(i&&i.checked){l.dataset.mk=1;l.insertAdjacentText('afterbegin','[CHỌN] ')}});
  await new Promise(r=>setTimeout(r,2000)); els.length
  ```

- **Lựa chọn của học viên** = phương án có `[CHỌN]`. So với "Đáp án đúng: X" hoặc dòng "Đáp án:" trong giải thích. Khác nhau thì là câu sai.
- **Sắp xếp câu:** "Câu trả lời của bạn" là bài làm. Nếu có thêm "Câu trả lời đúng" thì câu đó sai. "+N câu trả lời đúng" nghĩa là còn cách sắp xếp khác cũng đúng, xem trong giải thích.
- **Điền từ / viết câu trả lời:** khi sai, trang hiện bài làm rồi đến đáp án đúng dính liền nhau, vd: `The between two rooms is bathroomThe bathroom is between the two bedrooms`.
- **Bài nối và bài chọn từ cho đoạn văn:** trang chỉ hiện đáp án đúng; nếu không thấy dấu sai thì coi là đúng hết.
- **Trang từng câu (Exercise 2, 3 ở Luyện nghe):** phương án đúng có viền xanh. Nếu Exercise đạt điểm tối đa thì mọi câu đều đúng; nếu chưa, chụp màn hình để xem phương án học viên chọn (viền đỏ).
- **Điểm từng bài:** tự đếm số câu đúng / tổng số câu. **Không tin dòng "Số Questions đúng" ở đầu trang**: nó hay giữ số của bài trước khi chuyển bài.
- **Bài AI chấm (viết, nói, thu âm):** ghi "Score/Điểm số", "Bài làm của bạn" hoặc "Bản ghi câu trả lời", phần "Feedback" (lấy bản tiếng Việt nếu có, hoặc tóm tắt bản tiếng Anh) và "Bài mẫu" nếu có. Với thu âm từng từ: ghi điểm và Đạt/Chưa đạt của từng từ.

## 3. Viết file buổi học

### 3.1. Tên file và phần đầu

- Tên: `Buổi XX - <Phát âm|Từ vựng|Ngữ pháp> - <Chủ đề ngắn>.md`, số buổi 2 chữ số. Chỉ dùng chữ cái, chữ số, dấu cách, `.`, `_`, `-`. Không dùng `/`, `:`, `+`, ký hiệu IPA trong tên file.
- Phần đầu file (giữ nguyên câu ghi chú):

  ```markdown
  # Buổi 8 – Từ vựng: <Chủ đề đầy đủ như trên Prep>

  _Trích từ app.prepedu.com (chặng Bản lề) – bỏ qua phần video. Mỗi câu ghi đáp án đúng; câu nào bạn làm sai thì ghi kèm lựa chọn của bạn. Phần nói (AI chấm) ghi điểm bạn đạt._

  [← Buổi 7](<Buổi 07 - Phát âm - e và ae.md>) · [Tổng hợp](Common.md) · [Buổi 9 →](<Buổi 09 - ....md>)
  ```

  Khi thêm buổi mới, sửa luôn dòng điều hướng của buổi liền trước để có link "Buổi N →" trỏ sang buổi mới.

### 3.2. Cấp tiêu đề

- `#` Buổi → `##` Section (đúng tên trên thanh bên Prep) → `### Bài N. <Đề bài tiếng Việt> _(kết quả: đúng/tổng)_`. Đánh số Bài lại từ 1 trong mỗi section. Bài viết/nói AI chấm ghi `_(kết quả: 1/1)_`.

### 3.3. Mẫu từng dạng câu

Trắc nghiệm (câu sai thì thêm phần _(bạn chọn: …)_):

```markdown
**Câu 3.** Where is Ben's fridge?
- Lựa chọn: A. It is on the wall. | B. It is near the window. | C. It is under the table. | D. It is between the sink and the microwave.
- ✅ **Đáp án: It is between the sink and the microwave.** — _(bạn chọn: It is on the wall.)_
- 💡 "His fridge is between the sink and the microwave."
```

True / False / Not Given: bỏ dòng "Lựa chọn", giữ `✅ **Đáp án: Not Given**` và 💡 lý do. Đoạn văn đặt trước các câu: `📖 **Đoạn văn: <tiêu đề>**` rồi trích bằng `>`. Đoạn văn đã chép ở bài trước thì chỉ ghi "(Mia's New Apartment – ở Bài 1)".

Sắp xếp câu:

```markdown
**Câu 2.**
- Các từ: . / is / bed / lamp / desk / between / and / the / Ella's / the
- ✅ **Đáp án: Ella's lamp is between the bed and the desk.** — _(bạn chọn: Ella's bed is between the lamp and the desk.)_
- 💡 (Đèn của Ella ở giữa chiếc giường và bàn học.) Cũng đúng: Ella's lamp is between the desk and the bed.
```

Điền từ hoặc câu trả lời ngắn: danh sách đánh số `1. <câu> → ✅ **<đáp án>** _(bạn viết: …)_`.
Chọn từ cho đoạn văn có chỗ trống: bảng `| Chỗ trống | Lựa chọn | Đáp án | Giải thích |`, hoặc chép lại đoạn văn với từ đúng in đậm.
Nối từ: bảng hai cột.
Phân loại âm hoặc phát âm từng từ: bảng `| Từ | Đáp án | Giải thích |` (dùng `**/e/**`).
Thu âm từng từ: bảng `| Từ | Điểm bạn đạt | Kết quả |` hoặc `| Từ | Điểm bạn đạt | Lưu ý |`.
Chọn từ nhấn mạnh: danh sách `1. She sent him a MESSAGE. → ✅ **message** _(bạn chọn: sent)_`.

Bài viết / bài nói AI chấm:

```markdown
**Câu 1.** <Đề bài đầy đủ>
- ✍️ Bài làm của bạn: <chép nguyên văn, giữ cả lỗi>      (bài nói: - 🗣️ Bản ghi câu trả lời: …)
- 🎤 Điểm bạn đạt: 61/100
- 📝 Nhận xét của AI: <tóm tắt Feedback bằng tiếng Việt>
- 💡 Bài mẫu: <nếu có>
```

### 3.4. Nguyên tắc

- Chép nguyên văn câu hỏi, phương án và bài làm của học viên (kể cả lỗi chính tả). Không bịa đáp án hay giải thích.
- Giải thích 💡 viết ngắn gọn bằng tiếng Việt, giữ ý chính của Prep: quy tắc, IPA, nghĩa, câu trích làm bằng chứng.
- Kiểm tra trước khi lưu: số câu sai đánh dấu _(bạn chọn/viết/điền: …)_ phải khớp với điểm `(kết quả: x/y)` của từng bài.

## 4. Cập nhật `Common.md`

- Sửa tiêu đề và dòng ghi chú thành "(Buổi 1–N)".
- Thêm một dòng vào bảng "Danh sách buổi học": `| [Buổi N](<tên file>) | Kỹ năng | Chủ đề | Số bài | đúng/tổng |`. Số bài và đúng/tổng là tổng các `(kết quả: x/y)` trong file buổi đó.
- Thêm mục `### [Buổi N – …](<tên file>)` vào phần "Kết quả từng bài", liệt kê `- **<Section>:** Bài 1: x/y · Bài 2: x/y …`.

## 5. Cập nhật `Đánh giá học viên.md`

Đây là phần quan trọng nhất: AI khác sẽ dựa vào file này để dạy học viên.

1. **Đầu file:** sửa "Cập nhật lần cuối" (ngày hôm nay) và "Dữ liệu: Buổi 1–N".
2. **Bảng tổng quan:** thêm dòng buổi mới (kết quả, tỷ lệ %), tính lại tổng và cập nhật dòng "Xu hướng" (so với các buổi cùng kỹ năng trước đó).
3. **Điểm mạnh:** thêm điểm mới nổi bật (bài đạt tối đa, kỹ năng từng yếu nay đã ổn).
4. **Điểm yếu và lỗi lặp lại:** với mỗi câu sai và mỗi bài viết/nói, xếp lỗi vào nhóm có sẵn (phát âm, trật tự từ, T/F/NG, viết, nói, từ vựng) hoặc tạo nhóm mới. Ghi ví dụ thật theo dạng `viết "…" → đúng: **…**`. Lỗi nào lặp lại ở buổi mới thì ghi rõ "vẫn lặp lại ở Buổi N".
5. **Nhận xét của AI chấm:** đưa ý chính của mọi phần Feedback (📝) và điểm 🎤 của buổi mới vào mục Viết, Nói hoặc Phát âm tương ứng.
6. **Nhật ký nhận xét theo buổi:** thêm một mục cho buổi mới: kết quả, điểm nổi bật, lỗi chính, nhận xét của AI chấm (3–5 gạch đầu dòng).
7. **Ưu tiên luyện tập:** sắp xếp lại theo mức độ yếu hiện tại.
8. **Dọn lỗi đã khắc phục:** lỗi không còn xuất hiện trong 2 buổi liên tiếp có dạng bài tương ứng thì chuyển sang mục "Đã khắc phục" (một dòng) thay vì giữ ở "Điểm yếu".
9. Giữ file gọn (khoảng 3.000–5.000 token): tóm tắt, không chép lại toàn bộ bài.

## 6. Lưu lên Git

- Repo: `coihau/rep`, nhánh `main`. Commit bằng tiếng Việt, vd: `Thêm nội dung Buổi 8, cập nhật Common và đánh giá học viên`.
- Trước khi commit: kiểm tra mỗi file buổi có đúng số `### Bài` như số exercise trên thanh bên Prep (trừ phần video), và mọi link trong `Common.md` mở được.

## 7. Luyện nói và luyện dịch với học viên

Áp dụng mỗi khi học viên nhờ luyện tiếng Anh (hỏi đáp, trò chuyện, dịch câu).

### 7.1. Chỉ dùng nội dung có trong repo

- Đầu mỗi buổi luyện, đọc bản mới nhất của repo: `Common.md`, `Đánh giá học viên.md` và các file `Buổi XX`. Repo còn được bổ sung, sửa đổi, nên không cố định phạm vi theo số buổi hay theo trí nhớ của lần luyện trước.
- Chỉ hỏi, ra câu và gợi ý câu trả lời bằng chủ đề, từ vựng, ngữ pháp và mẫu câu đang có trong repo.
- Thì hoặc cấu trúc chưa có trong repo thì không dùng (vd: chưa có buổi về thì quá khứ thì không hỏi bằng thì quá khứ).

### 7.2. Nhịp hội thoại và sửa lỗi

- Chờ học viên ngừng khoảng 3 giây rồi mới trả lời; nếu chế độ nói cho chỉnh thời gian chờ thì đặt 3 giây.
- Học viên nói sai: chỉ ra lỗi, đưa câu đúng, cho học viên nói lại đúng 2 lần rồi mới sang câu mới.
- Câu trả lời quá ngắn: gợi ý một câu dài hơn, hợp trình độ A2.
- Hỏi bằng tiếng Anh đơn giản, giải thích bằng tiếng Việt.

### 7.3. Luyện dịch

Khi học viên nói từ khóa **"luyện dịch"**: đọc và làm theo [Luyện dịch.md](<Luyện dịch.md>).

- Soạn một đoạn văn tiếng Việt kết hợp nhiều thì và từ vựng đã học, rồi đưa lần lượt từng câu để học viên dịch sang tiếng Anh.
- Mỗi câu học viên phải nói đúng ít nhất 2 lần (kể cả khi đúng ngay lần đầu) rồi mới sang câu tiếp theo.
- **Bắt buộc:** sau khi học viên nói, luôn đưa lại câu tiếng Việt đang luyện cùng câu tiếng Anh đúng trong khối code (```) để hiện trên màn hình mà giọng đọc không đọc lại. Áp dụng ở mọi lượt: khi khen, khi sửa lỗi và khi yêu cầu nói lại. Câu mới chỉ đọc một lần lúc đưa ra; không viết lại câu tiếng Việt đó ngoài khối code.
