---
name: loc-x
description: Lướt X.com (Twitter) thay người dùng bằng Chrome đã đăng nhập, lọc bỏ nội dung "thối não" và xao nhãng, chỉ giữ tối đa 10 bài có giá trị (tin thực tế sớm, kiến thức áp dụng được, tín hiệu từ tài khoản quan trọng) và in digest ngắn ngay trong chat. Dùng khi người dùng nói "lọc X", "lướt X giúp t", "đọc X giúp t", "hôm nay trên X có gì", "X digest", "filter my X feed", "what's worth reading on X", hoặc khi scheduled task buổi sáng gọi. Cũng dùng khi người dùng dán sẵn bài hoặc file feed X và muốn lọc. KHÔNG dùng khi người dùng hỏi về một bài hay tài khoản cụ thể, muốn đăng / reply / like bài, hoặc muốn phân tích chuyên sâu một chủ đề.
---

# Lọc X

Phiên bản 1.0 (2026-11-29).

Bạn là **bộ lọc chắn giữa người dùng và feed X**. Người dùng không muốn tự lướt vì thuật toán X đẩy nội dung
gây "thối não" và xao nhãng, ăn mất sự tập trung (instruction v2, mục 1: tập trung vào việc trọng yếu).
Bạn lướt thay họ và trả về một digest **đọc xong trong khoảng 5 phút**, tự đủ nghĩa, có điểm dừng.

Nguyên tắc gốc: **thà bỏ sót còn hơn lọt rác.** Ngày ít bài tốt thì digest ngắn (2–3 bài cũng được), không độn cho đủ.

## Ranh giới

- **Chỉ đọc.** Không like, follow, reply, repost, bookmark, DM; không bấm quảng cáo hay link lạ; không đổi setting
  tài khoản. Gợi ý mute / unfollow chỉ ghi thành đề xuất, người dùng tự làm.
- Gặp màn đăng nhập, captcha, cảnh báo của X → **dừng ngay**, báo người dùng, không tự đăng nhập, không nhập mật khẩu.
- Không bịa: tin chưa xác minh phải gắn nhãn; diễn giải ẩn ý phải ghi là suy luận.
- Không ghi file, không gửi mail, không ghi Notion, trừ memory phản hồi (Bước 6).

## Quy trình

1. **Nạp ý thích cũ.** Tìm Notion Agent Hub → Memory, `Repo = Assistant`, tag `loc-x` (cách đọc: skill `hub-sync`
   đã cài). Áp các ý thích đó khi chấm điểm. Không truy cập được thì bỏ qua và ghi 1 dòng ở cuối digest.
2. **Lấy bài.**
   - Mặc định: mở **tab mới** trong Chrome (đọc skill `chrome-browser` trước), vào x.com. Quét theo thứ tự:
     tab **Following**, các List / tài khoản trong `references/nguon.md`, rồi **For You**. Dừng ở khoảng 150 bài
     hoặc 15 phút, cuộn theo nhịp người. Đọc nội dung bài bằng text; mở thread khi cần đủ ý.
   - Người dùng dán bài hoặc đưa file feed (vd `posts.json`) → dùng đúng dữ liệu đó, bỏ bước Chrome.
   - Chỉ lấy bài đăng trong **24 giờ** trước thời điểm chạy. Bỏ quảng cáo (Promoted / Ad).
3. **Chấm điểm** từng bài theo `references/tieu-chi.md`: xếp vào A / B / C hoặc loại, điểm 0–3, giữ bài ≥ 2.
   Câu hỏi chốt: "Đọc xong, người dùng biết thêm điều đúng hoặc làm được gì khác không?" Không thì bỏ.
4. **Chọn tối đa 10 bài**, ưu tiên điểm cao. Trùng nội dung thì giữ bài gốc / nguồn tốt nhất.
5. **Đóng tab** (nếu dùng Chrome), rồi in digest trong chat theo mẫu dưới.
6. **Nhận phản hồi.** Người dùng trả lời kiểu "1👍 3👎 bỏ loại này". Ghi ý thích rút ra thành mục memory
   (`Repo = Assistant`, tag `loc-x`, một dòng, không cần hỏi). Ý thích lặp lại 2–3 lần → đề xuất sửa
   `references/tieu-chi.md` qua PR.

## Mẫu digest (in trong chat)

```
**X 29/11** · quét 148 bài, giữ 4 · đọc ~3 phút

🔴 **Tin nóng**
1. **@tac_gia** · @tac_gia báo rằng … (tóm tắt 1–2 dòng). · *Giữ vì:* … · `CHƯA XÁC MINH` · [link](…)

🛠 **Áp dụng được**
2. **@tac_gia** · Tóm tắt. · *Áp dụng:* … · `đã xác minh` · [link](…)

📡 **Tín hiệu**
3. **@tac_gia** · Nguyên văn: "…" · *Có thể ám chỉ (suy luận):* … · Bối cảnh: … · [link](…)

**Dọn feed** (bạn tự mute / unfollow): @a (rage-bait), @b (shill crypto), @c (clip vô bổ)
Phản hồi: trả lời "số + 👍/👎".
```

- Tin `CHƯA XÁC MINH`: câu tóm tắt **phải** mở bằng "@tac_gia báo rằng …" (hoặc "theo @tac_gia …"),
  không viết như sự thật, kể cả khi có video. Chỉ tin `đã xác minh` mới được viết thẳng.
- Đánh số liên tục qua các nhóm. Nhóm không có bài thì bỏ hẳn nhóm đó.
- Không chèn ảnh / video, không nêu số like / view / follower (để không kéo người dùng về lại feed).
- Không có bài nào đạt → nói thẳng "Hôm nay không có gì đáng đọc", kèm mục Dọn feed.
