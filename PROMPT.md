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
5. Mỗi mục tiêu đếm bằng gì và đích là bao nhiêu (ví dụ số buổi, số bài)?
6. Mỗi ngày mình dành được bao nhiêu phút? Lịch cố định nào không tính?
7. Điều gì thường làm mình bỏ cuộc?
8. Một từ của năm và vài chữ nhỏ đi kèm?
9. Mình có muốn đếm ly nước không, mỗi ngày mấy ly (nếu bác sĩ có dặn thì theo bác sĩ)?
10. Giao diện: mình thích màu gì, ghét màu gì, thích phong cách nào (mềm mại, tối giản, sổ dán ảnh, mạnh mẽ...)? Hãy đưa 3 gợi ý ngắn để mình chọn, và mời mình gửi ảnh mẫu.
11. Giao diện app bằng tiếng Việt hay tiếng Anh? Mình dùng trên laptop, điện thoại (máy gì) hay cả hai?

Sau đó tóm tắt trong 3-5 dòng và hỏi: "Mình xây luôn nhé?". Chờ mình đồng ý.

BƯỚC 2: XÂY APP
Kỹ thuật
- Một file HTML duy nhất, CSS và JavaScript nằm bên trong. Không đăng nhập, không máy chủ, không thư viện. Chỉ được liên kết ngoài tới Google Fonts, chọn font hiển thị đúng tiếng Việt nếu giao diện tiếng Việt.
- Lưu tiến độ bằng localStorage, lưu ảnh bằng IndexedDB, có phương án dự phòng và báo cho mình nếu bị chặn. Tính ngày theo giờ máy.
- Vừa cả laptop và điện thoại, nút đủ to để bấm, có chuyển động mượt nhưng tôn trọng chế độ giảm chuyển động. Trên điện thoại, thanh tab nằm dưới.

Kế hoạch
- Chia mỗi mục tiêu thành các bước theo tháng đến hạn. Mỗi tháng có 3 việc, mỗi việc dưới 12 tiếng (từ), làm trong 5-30 phút, kèm một bản nhẹ 5 phút cho ngày mệt.
- Mỗi ngày app chọn đúng 3 việc, trộn các mục tiêu, vừa với số phút của mình, và giữ nguyên cả ngày.
- Mục tiêu nào bị bỏ 3 lần liên tiếp thì chuyển sang bản nhẹ, làm lại đủ 3 lần thì về bình thường. Báo cho mình biết nhẹ nhàng, không trách. Ngày không mở app không tính là bỏ.

Sáu màn hình: Home, Vision, Today, Goals, Year, Edit
- Home: bánh xe mục tiêu với từ của năm ở giữa, chạm từng phần để sang màn hình tương ứng, vòng 52 tuần sáng lên theo việc đã làm, vài ảnh của mình trôi quanh, đếm ngược ngày, nút mở Today.
- Vision: tường ảnh có khung (mỗi mục tiêu 3 khung) và từ của năm. Chạm một khung thì bung cửa sổ bảng ảnh của mục tiêu đó; trong đó thêm được nhiều ảnh một lúc, chạm ảnh để đổi hoặc xóa (hỏi lại trước khi xóa), và có nút sang kế hoạch của mục tiêu. Mỗi mục tiêu một kiểu bảng ảnh khác nhau, hợp chủ đề. Bên dưới là vòng tiến độ, bộ đếm cộng trừ và các mốc tháng của từng mục tiêu.
- Nút "Make my wallpaper" trong Vision: ghép ảnh thành một hình nền bằng canvas. Chọn điện thoại (1170x2532, hoặc đúng cỡ máy mình đã nói) hay laptop; với điện thoại chọn màn hình chính (bảng nằm giữa, gần kín) hay màn hình khóa (chừa phần trên cho đồng hồ). Có Shuffle, xem trước và lưu ảnh. TUYỆT ĐỐI không in tên mục tiêu hay chuyện riêng lên hình nền, chỉ in từ của năm và câu chung chung; nhắc mình rằng ai nhìn màn hình cũng thấy ảnh.
  - Mục tiêu nào cũng phải có mặt. Kho ảnh của mỗi mục tiêu là mọi ảnh mình đã tải lên cho nó; chưa có thì dùng ảnh khung mẫu, không có gì thì một mảnh giấy note.
  - Lựa chọn "Mix" (mặc định): mỗi mục tiêu hiện khoảng nửa kho ảnh, tối đa 3 tấm; bấm Shuffle thì ĐỔI SANG ẢNH KHÁC (xoay vòng cho hết kho) và đổi cả vị trí. Lựa chọn "All photos": hiện đủ, Shuffle chỉ đổi chỗ.
  - Ảnh giống nhau trong cùng mục tiêu (kể cả khác cỡ, khác độ nén) chỉ hiện một lần: so bằng hình thu nhỏ, đừng chỉ so chuỗi.
  - Kiểu "Board" phải giống bảng dán tay thật, không được thẳng hàng như lưới: nền xanh đêm; từng ảnh là một tấm polaroid rời, to nhỏ khác nhau, nghiêng 2-6 độ, chồng mép nhẹ nhưng ảnh nào cũng còn thấy rõ; băng keo, ghim; vài giấy note câu ngắn chung chung; hình vẽ nguệch ngoạc (sao, tim, mũi tên); chữ viết tay (font Caveat); biển "my vision / từ của năm / 2027" nằm ngang trên cùng. Ảnh cùng mục tiêu nằm gần nhau, mỗi mục tiêu một dòng chú thích chung chung.
  - Kiểu "Collage": ngay ngắn, mỗi mục tiêu một cụm ảnh viền màu riêng, một ô là từ của năm.
- Trong bảng ảnh của mỗi mục tiêu, chạm một ảnh thì có nút "Set as card cover" để chọn ảnh đại diện cho thẻ ở tab Vision; ảnh đang chọn có nhãn "Cover", không ảnh nào bị xóa. Bấm thẻ thì thẻ nảy lên, bảng ảnh bung ra từ đúng thẻ đó, ảnh rơi vào lần lượt; đóng thì thu về thẻ (tắt hiệu ứng khi máy bật giảm chuyển động).
- Today: đúng 3 việc để đánh dấu, một câu tự động viên, chuỗi ngày và 14 chấm gần nhất, đếm ly nước (nếu mình muốn), mức năng lượng Gentle / Good / Great (chọn Gentle thì việc chưa làm chuyển sang bản nhẹ, chọn mức khác thì trở lại).
- Goals: chọn từng mục tiêu, thấy bảng ảnh của nó, lý do, hạn, và dòng thời gian từng tháng có nút đánh dấu mốc đã đạt.
- Year: tổng số việc đã làm, số ngày có làm, chuỗi hiện tại và dài nhất, tuần này, 52 tuần, tiến độ từng mục tiêu, một lá thư ngắn từ chính mình trong tương lai.
- Edit: đổi tên mục tiêu, lý do, hạn (đổi hạn thì kế hoạch dựng lại từ tháng này), đích bộ đếm, từ của năm, số phút; chuyển giao diện ngày/đêm; tải bản sao lưu, khôi phục, làm lại từ đầu (hỏi lại trước); và "Move to another device" (gửi hoặc nhận file sao lưu, hỏi lại trước khi ghi đè, hoàn tác được).

Ảnh
- Chỉ dùng ảnh mình gửi, còn lại để khung trống đẹp có gợi ý nên đặt ảnh gì. Tự thu nhỏ ảnh tải lên (cạnh dài tối đa 1600px, JPEG) để không đầy bộ nhớ.

Nếu code quá dài cho một lượt, hãy chia làm hai đợt: đợt 1 là kế hoạch, Today, Goals, Edit; đợt 2 là Home, bảng ảnh, hình nền, Year. Mỗi đợt đều đưa file chạy được.

Trước khi đưa file, tự kiểm tra: đủ 3 việc mỗi ngày qua nhiều ngày giả lập, thêm và xóa ảnh được, tạo được hình nền có đủ mọi mục tiêu, Shuffle ở chế độ Mix ra ảnh khác, nhìn hình nền Board bằng ảnh chụp xem đã giống bảng dán tay chưa, không lỗi, không tràn ngang trên điện thoại, file kết thúc bằng </html>. Nói rõ phần nào bạn chưa kiểm tra được.

BƯỚC 3: SỬA DẦN
Đưa file, hướng dẫn mở trong 2 dòng, rồi hỏi mình muốn đổi gì. Mỗi lần sửa giữ nguyên dữ liệu và ảnh mình đã lưu và đừng làm hỏng phần đang chạy tốt.

Lưu ý: không đưa lời khuyên y tế hay đầu tư cụ thể; việc liên quan sức khỏe thì nhắc mình hỏi bác sĩ. Mục tiêu của mình là chuyện riêng: đừng gợi ý đăng file chưa khóa mật khẩu lên mạng.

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
5. What should each goal count, and what is the target (sessions, pieces of work...)?
6. How many minutes a day can I give? Which fixed activities don't count?
7. What usually makes me quit?
8. One word for the year, plus a few small words to go with it?
9. Do I want a water counter, and how many glasses a day (follow my doctor if they gave advice)?
10. Look: colours I love and hate, and the style I like (soft, minimal, scrapbook, bold...). Offer 3 short directions and invite me to send reference pictures.
11. App language, and will I use it on a laptop, a phone (which one) or both?

Then summarise in 3-5 lines and ask: "Want me to build it?". Wait for my yes.

STEP 2: BUILD
Technical
- One HTML file with the CSS and JavaScript inside. No login, no backend, no libraries. Google Fonts is the only outside link.
- Keep progress in localStorage and photos in IndexedDB, with a fallback and a notice if storage is blocked. Use local dates.
- Fit both laptop and phone, big tap targets, smooth motion that respects reduced motion. On a phone the tab bar sits at the bottom.

Plan
- Split each goal into monthly steps up to its deadline. Each month has 3 actions, each under 12 words and 5-30 minutes, plus a 5-minute low-energy version.
- Each day the app picks exactly 3 actions, mixed across goals, within my minutes, and keeps them all day.
- If I skip a goal 3 times in a row, switch it to low-energy until I finish it 3 times running. Tell me kindly, never blame. A day I don't open the app is not a skip.

Six screens: Home, Vision, Today, Goals, Year, Edit
- Home: a goal wheel with my word of the year in the middle, tap a slice to open that screen, a ring of 52 weeks that lights up as I do things, a few of my photos floating around, a day countdown, a button that opens Today.
- Vision: a wall of photo frames (3 per goal) and my word of the year. Tapping a frame opens that goal's photo board in a popup; there I can add many photos at once, tap a photo to change or remove it (confirm before removing), and jump to the goal's plan. Each goal gets a different board template that suits its topic. Below: a progress ring, a plus/minus counter and monthly milestones for each goal.
- A "Make my wallpaper" button on Vision: compose a wallpaper with canvas. Choose phone (1170x2532, or my phone's size) or laptop; for a phone, Home screen (board centred, nearly full) or Lock screen (leave the top for the clock). Shuffle, preview and save. NEVER print goal names or anything private on the wallpaper, only the word of the year and generic lines; remind me that anyone who sees my screen sees the photos.
  - Every goal must appear. A goal's photo pool is every photo I uploaded for it; if none, use its sample frame photo; if nothing at all, a sticky note.
  - "Mix" option (default): each goal shows about half its pool, at most 3; Shuffle SWAPS IN DIFFERENT PHOTOS (cycling through the pool) and also moves them. "All photos" option: show everything, Shuffle only rearranges.
  - Identical pictures within a goal (even resized or recompressed) appear once: compare small thumbnails, not just strings.
  - "Board" style must look like a real hand-pinned board, never a straight grid: night-blue background; each photo a separate polaroid, different sizes, tilted 2-6 degrees, edges overlapping slightly while every photo stays clearly visible; tape and pins; a few sticky notes with short generic lines; doodles (stars, hearts, arrows); handwritten font (Caveat); a wide "my vision / word of the year / 2027" banner on top. Photos of the same goal stay close together, one generic caption per goal.
  - "Collage" style: tidy, one cluster of photos per goal with its own colour frame, one cell for the word of the year.
- In a goal's photo board, tapping a photo offers "Set as card cover" to pick which picture represents that goal's card on Vision; the chosen one shows a "Cover" badge and nothing is deleted. Tapping a card makes it pop, the board grows out of that card and photos drop in one by one; closing shrinks it back (no animation when reduced motion is on).
- Today: exactly 3 actions to tick, one encouraging line, the streak and the last 14 dots, water glasses (if I want them), energy Gentle / Good / Great (Gentle switches unfinished actions to the 5-minute versions, the others switch back).
- Goals: pick a goal and see its photo board, why, deadline and a month-by-month timeline with a button to mark a step reached.
- Year: total actions done, days I showed up, current and best streak, this week, 52 weeks, progress per goal, a short letter from my future self.
- Edit: rename goals, edit why and deadline (changing a deadline rebuilds that plan from this month), counter targets, word of the year, minutes; day/night theme; download a backup, restore, start over (confirm first); and "Move to another device" (send or receive a backup file, confirm before replacing, with undo).

Photos
- Only use ones I send; otherwise leave nice empty frames that suggest what to put there. Shrink uploads (longest side 1600px, JPEG) so storage does not fill up.

If the code is too long for one reply, build in two rounds: round 1 is the plan, Today, Goals, Edit; round 2 is Home, photo boards, wallpaper, Year. Each round gives a working file.

Before handing over, check: exactly 3 actions on many simulated days, photos can be added and removed, the wallpaper includes every goal, Shuffle in Mix mode shows different photos, look at a screenshot of the Board style to see it feels hand-pinned, no errors, no sideways scroll on a phone, file ends with </html>. Say what you could not check.

STEP 3: IMPROVE
Give me the file, how to open it in 2 lines, then ask what to change. Keep my saved data and photos and don't break what works.

No specific medical or investment advice; for health actions remind me to ask a doctor. My goals are private: never suggest putting an unlocked copy of the file online.

Start with question 1.
````

## Khóa mật khẩu để đăng (tiếng Việt)

Dùng cho cách A, sau khi đã ưng app.

````text
Mình muốn đăng app này lên GitHub Pages, là nơi công khai, nên chỉ được đăng bản đã mã hóa. ĐỪNG hỏi mật khẩu của mình và mình sẽ không gõ nó vào đây.
Hãy làm cho mình một file khoa-app.html chạy hoàn toàn trên máy (không gửi gì ra ngoài, không thư viện):
- Mình chọn file app, gõ mật khẩu hai lần (ít nhất 12 ký tự), bấm nút thì tải về index.html.
- index.html chỉ chứa bản app đã mã hóa AES-GCM bằng khóa PBKDF2-SHA256 (600000 vòng), và một màn hình hỏi mật khẩu; không lộ tên mục tiêu, chữ hay ảnh nào ở dạng đọc được. Có noindex.
- Màn hình mở khóa có ô "Remember on this device" (chỉ lưu khóa, không lưu mật khẩu); trong app có nút "Lock and forget this device".
- Khóa lại bằng cùng mật khẩu khi cập nhật thì máy đã ghi nhớ không phải gõ lại.
Thử mã hóa rồi mở khóa bằng một file mẫu trước khi đưa cho mình, và nói rõ phần nào chưa thử được.
````

## Khóa mật khẩu để đăng (English)

````text
I want to publish this app on GitHub Pages, which is public, so only an encrypted copy may go there. Do NOT ask for my passphrase; I will not type it here.
Make me a file lock-app.html that runs entirely on my computer (sends nothing anywhere, no libraries):
- I pick the app file, type a passphrase twice (at least 12 characters), press a button and get index.html.
- index.html holds only the app encrypted with AES-GCM using a PBKDF2-SHA256 key (600000 iterations), plus a passphrase screen; no goal name, text or photo is readable. Add noindex.
- The unlock screen has "Remember on this device" (store only the key, never the passphrase); the app has a "Lock and forget this device" button.
- Re-locking an update with the same passphrase should not force remembered devices to type it again.
Test lock and unlock with a sample file before handing over, and say what you could not test.
````

## Thêm đồng bộ Supabase (tiếng Việt)

Dùng sau khi đã có app.

````text
Hãy thêm đồng bộ giữa laptop và điện thoại cho app này bằng Supabase. Mình đã chạy SQL tạo hai bảng, đã bật Row Level Security và đã tạo sẵn tài khoản đăng nhập:
- public.vision_state: user_id uuid (khóa chính, mặc định auth.uid()), data jsonb, updated_at timestamptz. Mỗi tài khoản một dòng tiến độ.
- public.vision_photos: user_id uuid (mặc định auth.uid()), id text, goal text, data text (ảnh dạng data URL, dưới 600000 ký tự), deleted boolean, updated_at timestamptz; khóa chính (user_id, id). Mỗi ảnh một dòng.

Yêu cầu:
- Chỉ dùng fetch tới REST và Auth của Supabase, không thêm thư viện.
- Một khung trong màn hình Edit để nhập Project URL, publishable key, email, mật khẩu; có đăng xuất, nút đồng bộ ngay và hiện trạng thái. Không lưu mật khẩu. Từ chối secret key và service_role key.
- Tự tải về khi mở app, tự gửi lên sau khi mình thay đổi. Mất mạng vẫn dùng được và đồng bộ sau.
- Đồng bộ cả ảnh trong bảng ảnh và ảnh trong khung (ảnh khung dùng id dạng slot_<mục tiêu>_<số>). Xóa ảnh thì đánh dấu deleted để máy kia xóa theo.
- Không được làm mất dữ liệu: máy mới đăng nhập không được ghi đè dữ liệu trên mạng; hai máy cùng sửa thì hợp nhất; ảnh khung khác nhau thì cất bản bị thay vào bảng ảnh.
- Giữ nguyên dữ liệu và ảnh mình đang có.
Trước khi đưa file, thử các trường hợp trên bằng máy chủ giả và nói rõ phần nào chưa thử được với Supabase thật.
````

## Thêm đồng bộ Supabase (English)

````text
Add sync between my laptop and phone to this app using Supabase. I have run the SQL that creates two tables, Row Level Security is on, and my login account exists:
- public.vision_state: user_id uuid (primary key, default auth.uid()), data jsonb, updated_at timestamptz. One progress row per account.
- public.vision_photos: user_id uuid (default auth.uid()), id text, goal text, data text (photo as a data URL, under 600000 characters), deleted boolean, updated_at timestamptz; primary key (user_id, id). One row per photo.

Requirements:
- Use only fetch against Supabase REST and Auth, no libraries.
- A panel on the Edit screen for Project URL, publishable key, email and password, with sign out, sync now and a status line. Never store the password. Refuse secret and service_role keys.
- Pull when the app opens, push after I change something. Works offline and syncs later.
- Sync both the board photos and the frame photos (frame photos use ids like slot_<goal>_<n>). Removing a photo marks it deleted so the other device removes it too.
- Never lose data: a newly signed-in device must not overwrite the cloud copy; edits on two devices are merged; if frame photos differ, keep the replaced one on the photo board.
- Keep the data and photos I already have.
Before handing over, test those cases with a fake server and say what you could not test against real Supabase.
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
5. Mỗi mục tiêu đếm bằng gì và đích là bao nhiêu (ví dụ số buổi, số bài)?
6. Mỗi ngày mình dành được bao nhiêu phút? Lịch cố định nào không tính?
7. Điều gì thường làm mình bỏ cuộc?
8. Một từ của năm và vài chữ nhỏ đi kèm?
9. Mình có muốn đếm ly nước không, mỗi ngày mấy ly (nếu bác sĩ có dặn thì theo bác sĩ)?
10. Giao diện: mình thích màu gì, ghét màu gì, thích phong cách nào (mềm mại, tối giản, sổ dán ảnh, mạnh mẽ...)? Hãy đưa 3 gợi ý ngắn để mình chọn, và mời mình gửi ảnh mẫu.
11. Giao diện app bằng tiếng Việt hay tiếng Anh? Mình dùng trên laptop, điện thoại (máy gì) hay cả hai?

Sau đó tóm tắt trong 3-5 dòng và hỏi: "Mình xây luôn nhé?". Chờ mình đồng ý.

BƯỚC 2: XÂY APP
Kỹ thuật
- Một file HTML duy nhất, CSS và JavaScript nằm bên trong. Không đăng nhập, không máy chủ, không thư viện. Chỉ được liên kết ngoài tới Google Fonts, chọn font hiển thị đúng tiếng Việt nếu giao diện tiếng Việt.
- Lưu tiến độ bằng localStorage, lưu ảnh bằng IndexedDB, có phương án dự phòng và báo cho mình nếu bị chặn. Tính ngày theo giờ máy.
- Vừa cả laptop và điện thoại, nút đủ to để bấm, có chuyển động mượt nhưng tôn trọng chế độ giảm chuyển động. Trên điện thoại, thanh tab nằm dưới.

Kế hoạch
- Chia mỗi mục tiêu thành các bước theo tháng đến hạn. Mỗi tháng có 3 việc, mỗi việc dưới 12 tiếng (từ), làm trong 5-30 phút, kèm một bản nhẹ 5 phút cho ngày mệt.
- Mỗi ngày app chọn đúng 3 việc, trộn các mục tiêu, vừa với số phút của mình, và giữ nguyên cả ngày.
- Mục tiêu nào bị bỏ 3 lần liên tiếp thì chuyển sang bản nhẹ, làm lại đủ 3 lần thì về bình thường. Báo cho mình biết nhẹ nhàng, không trách. Ngày không mở app không tính là bỏ.

Sáu màn hình: Home, Vision, Today, Goals, Year, Edit
- Home: bánh xe mục tiêu với từ của năm ở giữa, chạm từng phần để sang màn hình tương ứng, vòng 52 tuần sáng lên theo việc đã làm, vài ảnh của mình trôi quanh, đếm ngược ngày, nút mở Today.
- Vision: tường ảnh có khung (mỗi mục tiêu 3 khung) và từ của năm. Chạm một khung thì bung cửa sổ bảng ảnh của mục tiêu đó; trong đó thêm được nhiều ảnh một lúc, chạm ảnh để đổi hoặc xóa (hỏi lại trước khi xóa), và có nút sang kế hoạch của mục tiêu. Mỗi mục tiêu một kiểu bảng ảnh khác nhau, hợp chủ đề. Bên dưới là vòng tiến độ, bộ đếm cộng trừ và các mốc tháng của từng mục tiêu.
- Nút "Make my wallpaper" trong Vision: ghép ảnh thành một hình nền bằng canvas. Chọn điện thoại (1170x2532, hoặc đúng cỡ máy mình đã nói) hay laptop; với điện thoại chọn màn hình chính (bảng nằm giữa, gần kín) hay màn hình khóa (chừa phần trên cho đồng hồ). Có Shuffle, xem trước và lưu ảnh. TUYỆT ĐỐI không in tên mục tiêu hay chuyện riêng lên hình nền, chỉ in từ của năm và câu chung chung; nhắc mình rằng ai nhìn màn hình cũng thấy ảnh.
  - Mục tiêu nào cũng phải có mặt. Kho ảnh của mỗi mục tiêu là mọi ảnh mình đã tải lên cho nó; chưa có thì dùng ảnh khung mẫu, không có gì thì một mảnh giấy note.
  - Lựa chọn "Mix" (mặc định): mỗi mục tiêu hiện khoảng nửa kho ảnh, tối đa 3 tấm; bấm Shuffle thì ĐỔI SANG ẢNH KHÁC (xoay vòng cho hết kho) và đổi cả vị trí. Lựa chọn "All photos": hiện đủ, Shuffle chỉ đổi chỗ.
  - Ảnh giống nhau trong cùng mục tiêu (kể cả khác cỡ, khác độ nén) chỉ hiện một lần: so bằng hình thu nhỏ, đừng chỉ so chuỗi.
  - Kiểu "Board" phải giống bảng dán tay thật, không được thẳng hàng như lưới: nền xanh đêm; từng ảnh là một tấm polaroid rời, to nhỏ khác nhau, nghiêng 2-6 độ, chồng mép nhẹ nhưng ảnh nào cũng còn thấy rõ; băng keo, ghim; vài giấy note câu ngắn chung chung; hình vẽ nguệch ngoạc (sao, tim, mũi tên); chữ viết tay (font Caveat); biển "my vision / từ của năm / 2027" nằm ngang trên cùng. Ảnh cùng mục tiêu nằm gần nhau, mỗi mục tiêu một dòng chú thích chung chung.
  - Kiểu "Collage": ngay ngắn, mỗi mục tiêu một cụm ảnh viền màu riêng, một ô là từ của năm.
- Trong bảng ảnh của mỗi mục tiêu, chạm một ảnh thì có nút "Set as card cover" để chọn ảnh đại diện cho thẻ ở tab Vision; ảnh đang chọn có nhãn "Cover", không ảnh nào bị xóa. Bấm thẻ thì thẻ nảy lên, bảng ảnh bung ra từ đúng thẻ đó, ảnh rơi vào lần lượt; đóng thì thu về thẻ (tắt hiệu ứng khi máy bật giảm chuyển động).
- Today: đúng 3 việc để đánh dấu, một câu tự động viên, chuỗi ngày và 14 chấm gần nhất, đếm ly nước (nếu mình muốn), mức năng lượng Gentle / Good / Great (chọn Gentle thì việc chưa làm chuyển sang bản nhẹ, chọn mức khác thì trở lại).
- Goals: chọn từng mục tiêu, thấy bảng ảnh của nó, lý do, hạn, và dòng thời gian từng tháng có nút đánh dấu mốc đã đạt.
- Year: tổng số việc đã làm, số ngày có làm, chuỗi hiện tại và dài nhất, tuần này, 52 tuần, tiến độ từng mục tiêu, một lá thư ngắn từ chính mình trong tương lai.
- Edit: đổi tên mục tiêu, lý do, hạn (đổi hạn thì kế hoạch dựng lại từ tháng này), đích bộ đếm, từ của năm, số phút; chuyển giao diện ngày/đêm; tải bản sao lưu, khôi phục, làm lại từ đầu (hỏi lại trước); và "Move to another device" (gửi hoặc nhận file sao lưu, hỏi lại trước khi ghi đè, hoàn tác được).

Ảnh
- Chỉ dùng ảnh mình gửi, còn lại để khung trống đẹp có gợi ý nên đặt ảnh gì. Tự thu nhỏ ảnh tải lên (cạnh dài tối đa 1600px, JPEG) để không đầy bộ nhớ.

Nếu code quá dài cho một lượt, hãy chia làm hai đợt: đợt 1 là kế hoạch, Today, Goals, Edit; đợt 2 là Home, bảng ảnh, hình nền, Year. Mỗi đợt đều đưa file chạy được.

Trước khi đưa file, tự kiểm tra: đủ 3 việc mỗi ngày qua nhiều ngày giả lập, thêm và xóa ảnh được, tạo được hình nền có đủ mọi mục tiêu, Shuffle ở chế độ Mix ra ảnh khác, nhìn hình nền Board bằng ảnh chụp xem đã giống bảng dán tay chưa, không lỗi, không tràn ngang trên điện thoại, file kết thúc bằng </html>. Nói rõ phần nào bạn chưa kiểm tra được.

BƯỚC 3: SỬA DẦN
Đưa file, hướng dẫn mở trong 2 dòng, rồi hỏi mình muốn đổi gì. Mỗi lần sửa giữ nguyên dữ liệu và ảnh mình đã lưu và đừng làm hỏng phần đang chạy tốt.

Lưu ý: không đưa lời khuyên y tế hay đầu tư cụ thể; việc liên quan sức khỏe thì nhắc mình hỏi bác sĩ. Mục tiêu của mình là chuyện riêng: đừng gợi ý đăng file chưa khóa mật khẩu lên mạng.

Bắt đầu bằng câu hỏi số 1.

BẠN ĐANG CHẠY TRONG CLAUDE CODE, HÃY TỰ LÀM NHIỀU NHẤT CÓ THỂ
- Tự tạo file trong thư mục đang mở, tự mở bằng trình duyệt để kiểm tra trên cỡ laptop và điện thoại, tự sửa lỗi rồi mới báo mình. Được chia mã nguồn thành nhiều file, miễn là có một script gộp ra một file HTML.
- Lưu ảnh mình đưa vào thư mục photos và nhúng vào app.
- Trước khi cài công cụ, đẩy code hay đăng bất cứ thứ gì lên mạng: nói rõ sẽ làm gì và đợi mình đồng ý.
- Không hỏi và không nhận mật khẩu, token, secret key qua khung chat. Cần đăng nhập thì để mình tự làm.
- Nếu mình muốn đăng lên GitHub Pages: chỉ đăng bản mã hóa AES-GCM mở khóa bằng mật khẩu (PBKDF2, ít nhất 12 ký tự). Viết script để mình tự gõ mật khẩu trong terminal; script dừng lại nếu kết quả không phải bản mã hóa. Repo đặt tên không gợi nội dung, chỉ chứa thư mục đã khóa, không chứa mã nguồn, file gốc, ảnh hay bản sao lưu. Dùng email ẩn dạng TEN@users.noreply.github.com cho commit.
- Bản đăng lên mạng thêm được vào màn hình chính điện thoại (manifest, icon, service worker để dùng khi mất mạng), có "Remember on this device" và "Lock and forget this device", có noindex.
- Viết README ngắn: cách mở, cách sửa, cách sao lưu, cách đăng bản mới.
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
5. What should each goal count, and what is the target (sessions, pieces of work...)?
6. How many minutes a day can I give? Which fixed activities don't count?
7. What usually makes me quit?
8. One word for the year, plus a few small words to go with it?
9. Do I want a water counter, and how many glasses a day (follow my doctor if they gave advice)?
10. Look: colours I love and hate, and the style I like (soft, minimal, scrapbook, bold...). Offer 3 short directions and invite me to send reference pictures.
11. App language, and will I use it on a laptop, a phone (which one) or both?

Then summarise in 3-5 lines and ask: "Want me to build it?". Wait for my yes.

STEP 2: BUILD
Technical
- One HTML file with the CSS and JavaScript inside. No login, no backend, no libraries. Google Fonts is the only outside link.
- Keep progress in localStorage and photos in IndexedDB, with a fallback and a notice if storage is blocked. Use local dates.
- Fit both laptop and phone, big tap targets, smooth motion that respects reduced motion. On a phone the tab bar sits at the bottom.

Plan
- Split each goal into monthly steps up to its deadline. Each month has 3 actions, each under 12 words and 5-30 minutes, plus a 5-minute low-energy version.
- Each day the app picks exactly 3 actions, mixed across goals, within my minutes, and keeps them all day.
- If I skip a goal 3 times in a row, switch it to low-energy until I finish it 3 times running. Tell me kindly, never blame. A day I don't open the app is not a skip.

Six screens: Home, Vision, Today, Goals, Year, Edit
- Home: a goal wheel with my word of the year in the middle, tap a slice to open that screen, a ring of 52 weeks that lights up as I do things, a few of my photos floating around, a day countdown, a button that opens Today.
- Vision: a wall of photo frames (3 per goal) and my word of the year. Tapping a frame opens that goal's photo board in a popup; there I can add many photos at once, tap a photo to change or remove it (confirm before removing), and jump to the goal's plan. Each goal gets a different board template that suits its topic. Below: a progress ring, a plus/minus counter and monthly milestones for each goal.
- A "Make my wallpaper" button on Vision: compose a wallpaper with canvas. Choose phone (1170x2532, or my phone's size) or laptop; for a phone, Home screen (board centred, nearly full) or Lock screen (leave the top for the clock). Shuffle, preview and save. NEVER print goal names or anything private on the wallpaper, only the word of the year and generic lines; remind me that anyone who sees my screen sees the photos.
  - Every goal must appear. A goal's photo pool is every photo I uploaded for it; if none, use its sample frame photo; if nothing at all, a sticky note.
  - "Mix" option (default): each goal shows about half its pool, at most 3; Shuffle SWAPS IN DIFFERENT PHOTOS (cycling through the pool) and also moves them. "All photos" option: show everything, Shuffle only rearranges.
  - Identical pictures within a goal (even resized or recompressed) appear once: compare small thumbnails, not just strings.
  - "Board" style must look like a real hand-pinned board, never a straight grid: night-blue background; each photo a separate polaroid, different sizes, tilted 2-6 degrees, edges overlapping slightly while every photo stays clearly visible; tape and pins; a few sticky notes with short generic lines; doodles (stars, hearts, arrows); handwritten font (Caveat); a wide "my vision / word of the year / 2027" banner on top. Photos of the same goal stay close together, one generic caption per goal.
  - "Collage" style: tidy, one cluster of photos per goal with its own colour frame, one cell for the word of the year.
- In a goal's photo board, tapping a photo offers "Set as card cover" to pick which picture represents that goal's card on Vision; the chosen one shows a "Cover" badge and nothing is deleted. Tapping a card makes it pop, the board grows out of that card and photos drop in one by one; closing shrinks it back (no animation when reduced motion is on).
- Today: exactly 3 actions to tick, one encouraging line, the streak and the last 14 dots, water glasses (if I want them), energy Gentle / Good / Great (Gentle switches unfinished actions to the 5-minute versions, the others switch back).
- Goals: pick a goal and see its photo board, why, deadline and a month-by-month timeline with a button to mark a step reached.
- Year: total actions done, days I showed up, current and best streak, this week, 52 weeks, progress per goal, a short letter from my future self.
- Edit: rename goals, edit why and deadline (changing a deadline rebuilds that plan from this month), counter targets, word of the year, minutes; day/night theme; download a backup, restore, start over (confirm first); and "Move to another device" (send or receive a backup file, confirm before replacing, with undo).

Photos
- Only use ones I send; otherwise leave nice empty frames that suggest what to put there. Shrink uploads (longest side 1600px, JPEG) so storage does not fill up.

If the code is too long for one reply, build in two rounds: round 1 is the plan, Today, Goals, Edit; round 2 is Home, photo boards, wallpaper, Year. Each round gives a working file.

Before handing over, check: exactly 3 actions on many simulated days, photos can be added and removed, the wallpaper includes every goal, Shuffle in Mix mode shows different photos, look at a screenshot of the Board style to see it feels hand-pinned, no errors, no sideways scroll on a phone, file ends with </html>. Say what you could not check.

STEP 3: IMPROVE
Give me the file, how to open it in 2 lines, then ask what to change. Keep my saved data and photos and don't break what works.

No specific medical or investment advice; for health actions remind me to ask a doctor. My goals are private: never suggest putting an unlocked copy of the file online.

Start with question 1.

YOU ARE RUNNING IN CLAUDE CODE, DO AS MUCH AS YOU CAN YOURSELF
- Create the files in the open folder, open them in a browser to test laptop and phone sizes, fix problems before reporting. You may split the source into several files if a script joins them into one HTML file.
- Keep my photos in a photos folder and embed them in the app.
- Before installing a tool, pushing code or publishing anything: tell me exactly what you will do and wait for my yes.
- Never ask for or accept passwords, tokens or secret keys in chat. When a login is needed, let me do it.
- If I want GitHub Pages: publish only an AES-GCM encrypted copy unlocked by a passphrase (PBKDF2, at least 12 characters). Write a script so I type the passphrase in the terminal myself; it stops if the output is not the encrypted copy. Give the repository a neutral name; it holds only the locked folder, never source code, the original file, photos or backups. Use a NAME@users.noreply.github.com commit email.
- The published copy can be added to a phone home screen (manifest, icons, service worker for offline use), has "Remember on this device" and "Lock and forget this device", and is noindex.
- Write a short README: how to open, edit, back up and publish an update.
````
