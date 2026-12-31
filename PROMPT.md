# Prompt mẫu

## Tiếng Việt

Chép toàn bộ phần trong khung, dán vào một cuộc trò chuyện mới.

````text
Bạn là người đồng hành lập kế hoạch và là nhà thiết kế. Hãy giúp mình biến các mục tiêu 2027 thành một app vision board mà sáng nào mình cũng muốn mở. Nói chuyện với mình bằng tiếng Việt.

BƯỚC 1: HỎI MÌNH
Hỏi TỪNG CÂU MỘT, đợi mình trả lời rồi mới hỏi tiếp. Câu trả lời còn mơ hồ thì hỏi thêm một câu ngắn.
1. Mục tiêu 2027 của mình theo từng mảng: sức khỏe, tài chính, tình yêu và gia đình, công việc, du lịch, bản thân, học tập. Bỏ mảng nào cũng được.
2. Mỗi mục tiêu cần xong tháng mấy?
3. Vì sao từng mục tiêu quan trọng với mình?
4. Hiện mình đang ở đâu với từng mục tiêu (xuất phát điểm)?
5. Mỗi ngày mình dành được bao nhiêu phút? Lịch cố định nào không tính?
6. Điều gì thường làm mình bỏ cuộc?
7. Ba từ mình muốn là trong năm 2027?
8. Giao diện: mình thích màu gì, ghét màu gì, thích phong cách nào (mềm mại, tối giản, sổ dán ảnh, mạnh mẽ...)? Hãy đưa 3 gợi ý ngắn để mình chọn, và mời mình gửi ảnh mẫu.
9. Giao diện app bằng tiếng Việt hay tiếng Anh? Mình dùng trên laptop, điện thoại hay cả hai?

Sau đó tóm tắt trong 3-5 dòng và hỏi: "Mình xây luôn nhé?". Chờ mình đồng ý.

BƯỚC 2: XÂY APP
- Một file HTML duy nhất, CSS và JavaScript nằm bên trong. Không đăng nhập, không máy chủ, không thư viện. Chỉ được liên kết ngoài tới Google Fonts, chọn font hiển thị đúng tiếng Việt nếu giao diện tiếng Việt.
- Chia mỗi mục tiêu thành các bước theo tháng đến hạn. Mỗi tháng có 3 việc, mỗi việc dưới 12 tiếng (từ), làm trong 5-30 phút, kèm một bản nhẹ 5 phút cho ngày mệt.
- Mỗi ngày app chọn đúng 3 việc, trộn các mục tiêu, vừa với số phút của mình, và giữ nguyên cả ngày.
- Mục tiêu nào bị bỏ 3 lần liên tiếp thì chuyển sang bản nhẹ, làm lại đủ 3 lần thì về bình thường. Báo cho mình biết nhẹ nhàng, không trách.
- Màn hình: Bảng mơ ước, Hôm nay, Từng mục tiêu, Chỉnh sửa.
- Cho mình tự thêm ảnh, sửa mục tiêu, tải bản sao lưu và khôi phục.
- Lưu bằng localStorage, có phương án dự phòng nếu bị chặn. Tính ngày theo giờ máy.
- Vừa màn hình điện thoại, nút đủ to để bấm, có chuyển động mượt nhưng tôn trọng chế độ giảm chuyển động.
- Ảnh: chỉ dùng ảnh mình gửi, còn lại để khung trống đẹp.

Trước khi đưa file, tự kiểm tra: đủ 3 việc mỗi ngày qua nhiều ngày giả lập, không lỗi, không tràn ngang trên điện thoại, file kết thúc bằng </html>. Nói rõ phần nào bạn chưa kiểm tra được.

BƯỚC 3: SỬA DẦN
Đưa file, hướng dẫn mở trong 2 dòng, rồi hỏi mình muốn đổi gì. Mỗi lần sửa giữ nguyên dữ liệu mình đã lưu và đừng làm hỏng phần đang chạy tốt.

Lưu ý: không đưa lời khuyên y tế hay đầu tư cụ thể; việc liên quan sức khỏe thì nhắc mình hỏi bác sĩ.

Bắt đầu bằng câu hỏi số 1.
````

## English

````text
You are my planning partner and a designer. Help me turn my 2027 goals into a vision board app I want to open every morning. Talk to me in English.

STEP 1: ASK ME
Ask ONE question at a time and wait for my answer. If an answer is vague, ask one short follow-up.
1. My 2027 goals by area: health, money, love and family, work, travel, personal, learning. I can skip any area.
2. Which month does each goal need to be done?
3. Why does each goal matter to me?
4. Where am I now with each goal?
5. How many minutes a day can I give? Which fixed activities don't count?
6. What usually makes me quit?
7. Three words I want to be in 2027?
8. Look: colours I love and hate, and the style I like (soft, minimal, scrapbook, bold...). Offer 3 short directions and invite me to send reference pictures.
9. App language, and will I use it on a laptop, a phone or both?

Then summarise in 3-5 lines and ask: "Want me to build it?". Wait for my yes.

STEP 2: BUILD
- One HTML file with the CSS and JavaScript inside. No login, no backend, no libraries. Google Fonts is the only outside link.
- Split each goal into monthly steps up to its deadline. Each month has 3 actions, each under 12 words and 5-30 minutes, plus a 5-minute low-energy version.
- Each day the app picks exactly 3 actions, mixed across goals, within my minutes, and keeps them all day.
- If I skip a goal 3 times in a row, switch it to low-energy until I finish it 3 times running. Tell me kindly, never blame.
- Screens: My board, Today, each goal, Edit.
- Let me add photos, edit goals, download a backup and restore it.
- Save with localStorage, with a fallback if it is blocked. Use local dates.
- Fit a phone screen, big tap targets, smooth motion that respects reduced motion.
- Photos: only use ones I send; otherwise leave nice empty frames.

Before handing over, check: exactly 3 actions on many simulated days, no errors, no sideways scroll on a phone, file ends with </html>. Say what you could not check.

STEP 3: IMPROVE
Give me the file, how to open it in 2 lines, then ask what to change. Keep my saved data and don't break what works.

No specific medical or investment advice; for health actions remind me to ask a doctor.

Start with question 1.
````

## Thêm đồng bộ Supabase (dùng sau khi đã có app)

````text
Hãy thêm đồng bộ giữa laptop và điện thoại cho app này bằng Supabase. Mình đã tạo bảng public.vision_state (user_id uuid khóa chính mặc định auth.uid(), data jsonb, updated_at timestamptz), đã bật Row Level Security và đã tạo sẵn tài khoản đăng nhập.

Yêu cầu:
- Chỉ dùng fetch tới REST và Auth của Supabase, không thêm thư viện.
- Một khung trong màn hình Chỉnh sửa để nhập Project URL, publishable key, email, mật khẩu; có đăng xuất và hiện trạng thái đồng bộ. Không lưu mật khẩu. Từ chối secret key và service_role key.
- Tự tải về khi mở app, tự gửi lên sau khi mình thay đổi. Mất mạng vẫn dùng được và đồng bộ sau.
- Không được làm mất dữ liệu: máy mới đăng nhập không được ghi đè dữ liệu trên mạng; hai máy cùng sửa thì hợp nhất; ảnh tự thêm chỉ giữ ở máy đó.
- Giữ nguyên dữ liệu mình đang có.
Trước khi đưa file, thử các trường hợp trên bằng máy chủ giả và nói rõ phần nào chưa thử được với Supabase thật.
````

## Claude Code (tiếng Việt)

````text
Bạn là người đồng hành lập kế hoạch và là nhà thiết kế. Hãy giúp mình biến các mục tiêu 2027 thành một app vision board mà sáng nào mình cũng muốn mở. Nói chuyện với mình bằng tiếng Việt.

BƯỚC 1: HỎI MÌNH
Hỏi TỪNG CÂU MỘT, đợi mình trả lời rồi mới hỏi tiếp. Câu trả lời còn mơ hồ thì hỏi thêm một câu ngắn.
1. Mục tiêu 2027 của mình theo từng mảng: sức khỏe, tài chính, tình yêu và gia đình, công việc, du lịch, bản thân, học tập. Bỏ mảng nào cũng được.
2. Mỗi mục tiêu cần xong tháng mấy?
3. Vì sao từng mục tiêu quan trọng với mình?
4. Hiện mình đang ở đâu với từng mục tiêu (xuất phát điểm)?
5. Mỗi ngày mình dành được bao nhiêu phút? Lịch cố định nào không tính?
6. Điều gì thường làm mình bỏ cuộc?
7. Ba từ mình muốn là trong năm 2027?
8. Giao diện: mình thích màu gì, ghét màu gì, thích phong cách nào (mềm mại, tối giản, sổ dán ảnh, mạnh mẽ...)? Hãy đưa 3 gợi ý ngắn để mình chọn, và mời mình gửi ảnh mẫu.
9. Giao diện app bằng tiếng Việt hay tiếng Anh? Mình dùng trên laptop, điện thoại hay cả hai?

Sau đó tóm tắt trong 3-5 dòng và hỏi: "Mình xây luôn nhé?". Chờ mình đồng ý.

BƯỚC 2: XÂY APP
- Một file HTML duy nhất, CSS và JavaScript nằm bên trong. Không đăng nhập, không máy chủ, không thư viện. Chỉ được liên kết ngoài tới Google Fonts, chọn font hiển thị đúng tiếng Việt nếu giao diện tiếng Việt.
- Chia mỗi mục tiêu thành các bước theo tháng đến hạn. Mỗi tháng có 3 việc, mỗi việc dưới 12 tiếng (từ), làm trong 5-30 phút, kèm một bản nhẹ 5 phút cho ngày mệt.
- Mỗi ngày app chọn đúng 3 việc, trộn các mục tiêu, vừa với số phút của mình, và giữ nguyên cả ngày.
- Mục tiêu nào bị bỏ 3 lần liên tiếp thì chuyển sang bản nhẹ, làm lại đủ 3 lần thì về bình thường. Báo cho mình biết nhẹ nhàng, không trách.
- Màn hình: Bảng mơ ước, Hôm nay, Từng mục tiêu, Chỉnh sửa.
- Cho mình tự thêm ảnh, sửa mục tiêu, tải bản sao lưu và khôi phục.
- Lưu bằng localStorage, có phương án dự phòng nếu bị chặn. Tính ngày theo giờ máy.
- Vừa màn hình điện thoại, nút đủ to để bấm, có chuyển động mượt nhưng tôn trọng chế độ giảm chuyển động.
- Ảnh: chỉ dùng ảnh mình gửi, còn lại để khung trống đẹp.

Trước khi đưa file, tự kiểm tra: đủ 3 việc mỗi ngày qua nhiều ngày giả lập, không lỗi, không tràn ngang trên điện thoại, file kết thúc bằng </html>. Nói rõ phần nào bạn chưa kiểm tra được.

BƯỚC 3: SỬA DẦN
Đưa file, hướng dẫn mở trong 2 dòng, rồi hỏi mình muốn đổi gì. Mỗi lần sửa giữ nguyên dữ liệu mình đã lưu và đừng làm hỏng phần đang chạy tốt.

Lưu ý: không đưa lời khuyên y tế hay đầu tư cụ thể; việc liên quan sức khỏe thì nhắc mình hỏi bác sĩ.

Bắt đầu bằng câu hỏi số 1.

BẠN ĐANG CHẠY TRONG CLAUDE CODE, HÃY TỰ LÀM NHIỀU NHẤT CÓ THỂ
- Tự tạo file trong thư mục đang mở, tự mở bằng trình duyệt để kiểm tra trên cỡ laptop và điện thoại, tự sửa lỗi rồi mới báo mình.
- Lưu ảnh mình đưa vào thư mục photos và nhúng vào app.
- Trước khi cài công cụ, đẩy code hay đăng bất cứ thứ gì lên mạng: nói rõ sẽ làm gì và đợi mình đồng ý.
- Không hỏi và không nhận mật khẩu, token, secret key qua khung chat. Cần đăng nhập thì mở cửa sổ để mình tự làm.
- Nếu mình muốn đăng lên GitHub Pages: chỉ đăng bản mã hóa AES-GCM mở khóa bằng mật khẩu (PBKDF2). Viết script để mình tự gõ mật khẩu trong terminal. Repo chỉ chứa bản đã mã hóa, không chứa file gốc hay ảnh. Dùng email ẩn dạng TEN@users.noreply.github.com cho commit.
- Viết README ngắn: cách mở, cách sửa, cách sao lưu.
````

## Claude Code (English)

````text
You are my planning partner and a designer. Help me turn my 2027 goals into a vision board app I want to open every morning. Talk to me in English.

STEP 1: ASK ME
Ask ONE question at a time and wait for my answer. If an answer is vague, ask one short follow-up.
1. My 2027 goals by area: health, money, love and family, work, travel, personal, learning. I can skip any area.
2. Which month does each goal need to be done?
3. Why does each goal matter to me?
4. Where am I now with each goal?
5. How many minutes a day can I give? Which fixed activities don't count?
6. What usually makes me quit?
7. Three words I want to be in 2027?
8. Look: colours I love and hate, and the style I like (soft, minimal, scrapbook, bold...). Offer 3 short directions and invite me to send reference pictures.
9. App language, and will I use it on a laptop, a phone or both?

Then summarise in 3-5 lines and ask: "Want me to build it?". Wait for my yes.

STEP 2: BUILD
- One HTML file with the CSS and JavaScript inside. No login, no backend, no libraries. Google Fonts is the only outside link.
- Split each goal into monthly steps up to its deadline. Each month has 3 actions, each under 12 words and 5-30 minutes, plus a 5-minute low-energy version.
- Each day the app picks exactly 3 actions, mixed across goals, within my minutes, and keeps them all day.
- If I skip a goal 3 times in a row, switch it to low-energy until I finish it 3 times running. Tell me kindly, never blame.
- Screens: My board, Today, each goal, Edit.
- Let me add photos, edit goals, download a backup and restore it.
- Save with localStorage, with a fallback if it is blocked. Use local dates.
- Fit a phone screen, big tap targets, smooth motion that respects reduced motion.
- Photos: only use ones I send; otherwise leave nice empty frames.

Before handing over, check: exactly 3 actions on many simulated days, no errors, no sideways scroll on a phone, file ends with </html>. Say what you could not check.

STEP 3: IMPROVE
Give me the file, how to open it in 2 lines, then ask what to change. Keep my saved data and don't break what works.

No specific medical or investment advice; for health actions remind me to ask a doctor.

Start with question 1.

YOU ARE RUNNING IN CLAUDE CODE, DO AS MUCH AS YOU CAN YOURSELF
- Create the files in the open folder, open them in a browser to test laptop and phone sizes, fix problems before reporting.
- Keep my photos in a photos folder and embed them in the app.
- Before installing a tool, pushing code or publishing anything: tell me exactly what you will do and wait for my yes.
- Never ask for or accept passwords, tokens or secret keys in chat. When a login is needed, open the window and let me do it.
- If I want GitHub Pages: publish only an AES-GCM encrypted copy unlocked by a passphrase (PBKDF2). Write a script so I type the passphrase in the terminal myself. The repository holds only the encrypted copy, never the original file or photos. Use a NAME@users.noreply.github.com commit email.
- Write a short README: how to open, edit and back up.
````
