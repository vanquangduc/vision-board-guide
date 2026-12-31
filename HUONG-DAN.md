# Tự làm vision board 2027 của riêng bạn

Bạn không cần biết lập trình. Bạn trả lời vài câu hỏi, AI dựng cho bạn một trang web, rồi bạn nhờ nó sửa dần đến khi ưng. Xem video giới thiệu (tiếng Anh, có tiếng) trước nhé:

{video}

Muốn xem cách bấm từng màn hình thì mở tab [How to use](#how-to-use) (tiếng Anh).

## App sẽ có gì {#tinh-nang}

Các prompt ở [cuối trang](#prompt) yêu cầu đủ những phần dưới đây. AI làm mỗi lần một khác, nên app của bạn sẽ không giống hệt trong video. Thiếu phần nào thì nhắn nó làm thêm.

- **Home:** bánh xe mục tiêu để đi tới các màn hình, vòng 52 tuần, đếm ngược ngày.
- **Vision:** tường ảnh có khung. Chạm một khung thì bung bảng ảnh của mục tiêu đó; thêm nhiều ảnh một lúc, đổi hoặc xóa ảnh. Mỗi mục tiêu một kiểu bảng riêng. Bên dưới là tiến độ và bộ đếm của từng mục tiêu.
- **Make my wallpaper:** ghép ảnh thành hình nền điện thoại (1170×2532) hoặc laptop. **Board** trông như bảng dán tay (polaroid nghiêng, băng keo, ghim, giấy note), **Collage** thì ngay ngắn. Mục tiêu nào cũng có mặt; **Shuffle** ở chế độ **Mix** đổi cả ảnh lẫn chỗ, **All photos** hiện đủ mọi ảnh. Hình nền **không in tên mục tiêu**.
- **Ảnh đại diện:** trong bảng ảnh, chạm một ảnh rồi chọn **Set as card cover** để làm ảnh của thẻ mục tiêu.
- **Today:** đúng 3 việc, đếm ly nước, mức năng lượng Gentle / Good / Great, chuỗi ngày.
- **Goals:** bảng ảnh và kế hoạch từng tháng của mỗi mục tiêu.
- **Year:** thống kê cả năm.
- **Edit:** đổi tên, hạn, số phút; sao lưu và khôi phục; giao diện ngày / đêm.
- Làm thêm khi muốn: đồng bộ laptop và điện thoại, thêm vào màn hình chính, đăng bản có khóa mật khẩu.

**Mục tiêu của bạn là chuyện riêng.** App chứa mục tiêu và ảnh của bạn, nên chỉ được đăng lên mạng **bản đã khóa bằng mật khẩu**.

## Chọn một trong hai cách

| | Cách A: Claude web | Cách B: Claude Code |
|---|---|---|
| Phí | Dùng được gói Free (có giới hạn lượt) | **Cần gói trả phí** (Pro trở lên), gói Free không dùng được |
| Cài đặt | Không cần cài gì | Cài app Claude trên máy tính |
| Ai làm | Bạn tự tải file, tự bấm | Claude tự tạo file, tự kiểm tra, tự đẩy lên GitHub khi bạn đồng ý |

Chưa chắc thì chọn **cách A**. App nhiều tính năng nên file khá dài: gói Free có thể hết lượt giữa chừng, lúc đó đợi rồi bảo "làm tiếp".

Chuẩn bị chung: vài tấm ảnh bạn thích (thêm sau cũng được) và 1–3 ảnh chụp giao diện bạn thấy đẹp.

## Cách A: Claude web {#cach-a}

1. Mở [claude.ai](https://claude.ai), đăng ký hoặc đăng nhập, tạo cuộc trò chuyện mới.
2. Chép prompt **Tiếng Việt** (hoặc **English**) ở [cuối trang](#prompt), dán vào rồi gửi.
3. Trả lời từng câu. Cứ viết như nói chuyện.
4. Đọc bản tóm tắt, thấy đúng thì bảo "xây đi".
5. Tải file `.html` về, bấm đúp để mở bằng Chrome hoặc Edge.
6. Dùng thử, rồi nhắn sửa. Mỗi lần nói 1–3 ý cụ thể.

## Cách B: Claude Code (tự động hơn) {#cach-b}

1. Cài app Claude cho [Windows](https://claude.ai/claude-code/desktop-download?platform=win) hoặc [macOS](https://claude.ai/claude-code/desktop-download?platform=mac), đăng nhập bằng tài khoản có gói trả phí, mở tab **Code**.
2. Tạo một thư mục trống, ví dụ `vision-board`, rồi chọn thư mục đó trong app.
3. Chép prompt **Claude Code** (tiếng Việt hoặc English) ở [cuối trang](#prompt), dán vào rồi gửi.
4. Trả lời câu hỏi. Claude tự viết file, tự mở thử, tự sửa.
5. Khi Claude xin phép chạy lệnh, **đọc rồi mới bấm đồng ý**. Không hiểu thì hỏi "lệnh này làm gì?".

Thích dùng terminal hơn app? Cài bằng một trong hai lệnh rồi gõ `claude` trong thư mục đó.

Windows (PowerShell):

```
irm https://claude.ai/install.ps1 | iex
```

macOS:

```
curl -fsSL https://claude.ai/install.sh | bash
```

### Bạn đưa gì cho Claude để nó làm hộ

| Đưa được | Không bao giờ đưa |
|---|---|
| Tên đăng nhập GitHub | Mật khẩu (kể cả mật khẩu khóa app), mã xác nhận, token |
| Project URL và publishable key của Supabase | `secret` key, `service_role` key |
| Ảnh, mục tiêu, sở thích màu sắc | Số thẻ, số tài khoản, giấy tờ |

Đăng nhập thì **bạn tự làm** trong cửa sổ trình duyệt mà công cụ mở ra. Mật khẩu khóa app thì bạn tự gõ trong terminal hoặc trong trang khóa, không gõ vào khung chat.

## Cách nhờ sửa cho trúng ý

| Đừng nói | Nên nói |
|---|---|
| "Xấu quá" | "Màu hơi gắt, muốn nhạt như ảnh mình gửi" |
| "Sửa cho đẹp hơn" | "Bo góc tròn hơn, chữ tiêu đề nhỏ lại" |
| "Không chạy" | "Bấm tick việc thứ 2 thì không có gì xảy ra" |

Gửi kèm ảnh chụp màn hình khi báo lỗi. Trước khi gửi, che những gì bạn không muốn AI thấy.

## Giữ an toàn

- File app chứa mục tiêu và chuyện riêng của bạn. **Đừng đăng bản chưa khóa** lên mạng hay gửi cho người bạn không muốn đọc.
- Đừng gõ mật khẩu, số thẻ, số tài khoản vào cuộc trò chuyện.
- Trước khi thay bằng file mới, bấm **Download backup** (tải bản sao lưu) trong tab Edit. File này không mã hóa và **không chứa ảnh trong các bảng ảnh**, nên giữ cả ảnh gốc.
- Ai nhìn thấy màn hình của bạn cũng thấy ảnh trên hình nền. Xem kỹ trước khi đặt.

## Tạo tài khoản GitHub và đưa app lên mạng {#github}

Chỉ cần khi bạn muốn mở app trên điện thoại hoặc ở máy khác. Dùng trên một máy thì bỏ qua.

### 1. Tạo tài khoản

1. Mở [github.com/signup](https://github.com/signup), nhập email, mật khẩu và tên đăng nhập. Tên này sẽ hiện trong link của bạn.
2. Nhập mã xác nhận GitHub gửi vào email, rồi đăng nhập. Gói miễn phí là đủ.
3. Nên bật xác thực hai lớp: **Settings → Password and authentication**.

### 2. Nhớ trước khi đăng

- Gói miễn phí chỉ bật GitHub Pages cho repo **công khai**, nên ai cũng tải được file bạn đăng. Vì vậy **chỉ đăng bản đã khóa bằng mật khẩu** (mã hóa). Không đăng file app gốc, thư mục ảnh hay file sao lưu.
- Mật khẩu khóa ít nhất 12 ký tự, nên là 4–5 từ ngẫu nhiên. Đừng dùng tên, ngày sinh hay mật khẩu đang dùng nơi khác: mật khẩu dễ đoán có thể bị dò ra.
- Đặt tên repo không gợi nội dung, ví dụ `planner`.
- Lỡ đăng nhầm bản chưa khóa thì xóa cả repository (xóa file thôi vẫn còn trong lịch sử).

### 3a. Nhờ Claude Code đăng (cách B)

Nhắn: "Đưa bản khóa lên GitHub Pages giúp mình, tên GitHub của mình là ...". Claude sẽ xin phép cài công cụ `gh`, bảo bạn tự đăng nhập GitHub, rồi đưa lệnh để bạn tự gõ mật khẩu khóa trong terminal.

### 3b. Tự đăng bằng tay (cách A)

1. Vẫn trong cuộc trò chuyện làm app, dán prompt **Khóa mật khẩu để đăng** ở [cuối trang](#prompt). Bạn nhận một trang khóa chạy trên máy mình: mở nó, chọn file app, gõ mật khẩu, tải về `index.html` đã khóa. Mở thử file này: **phải hỏi mật khẩu** rồi mới hiện app.
2. Trên GitHub bấm **+ → New repository**, đặt tên, chọn **Public**, bấm **Create repository**.
3. Bấm **uploading an existing file**, kéo `index.html` đã khóa vào, bấm **Commit changes**.
4. Vào **Settings → Pages → Deploy from a branch**, chọn **main** và **/ (root)**, bấm **Save**.
5. Đợi vài phút, mở `https://TEN-CUA-BAN.github.io/TEN-REPO/`.

Cập nhật app: khóa file mới **bằng cùng mật khẩu**, tải đè `index.html` lên repo. Địa chỉ không đổi thì tiến độ trên điện thoại vẫn còn.

## Đồng bộ laptop và điện thoại bằng Supabase (làm sau, khi đã ưng app)

Đồng bộ cả tiến độ lẫn ảnh. Supabase là kho dữ liệu trên mạng, có gói miễn phí. Gói này có thể **tạm dừng** project khi lâu không dùng (khoảng một tuần); vào trang Supabase bấm Restore là chạy lại.

### 0. Đăng ký tài khoản Supabase (miễn phí, không cần thẻ)

1. Mở [trang đăng ký Supabase](https://supabase.com/dashboard/sign-up).
2. Chọn **một** trong hai cách: bấm **Continue with GitHub** (nếu đã có GitHub), hoặc điền **Email**, **Password** rồi bấm **Sign up**.
3. Nếu đăng ký bằng email: mở hộp thư, bấm link xác nhận Supabase gửi (không thấy thì xem mục Spam), rồi đăng nhập.
4. Lần đầu vào, Supabase có thể yêu cầu tạo **Organization** (nhóm chứa project): đặt tên tùy ý, loại **Personal**, gói **Free**.

Mật khẩu ở bước này là của **tài khoản Supabase**. Nó khác mật khẩu database (bước 1) và khác mật khẩu đăng nhập app (bước 3). Cả ba cũng khác mật khẩu khóa app. Nên lưu trong trình quản lý mật khẩu.

### 1. Tạo project

1. Trong Supabase, bấm **New project**.
2. Đặt tên, ví dụ `vision-2027`, chọn vùng Singapore. Đặt mật khẩu database và lưu lại.
3. Bấm **Create new project**, đợi một hai phút cho máy chủ sẵn sàng.

### 2. Tạo bảng lưu dữ liệu

Vào **SQL Editor → New query**, dán toàn bộ đoạn dưới đây rồi bấm **Run**. Đoạn này tạo hai bảng (tiến độ và ảnh) và chỉ cho đúng tài khoản của bạn đọc dữ liệu.

```
create table if not exists public.vision_state (
  user_id    uuid primary key default auth.uid() references auth.users (id) on delete cascade,
  data       jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.vision_state enable row level security;

drop policy if exists "chi chu tai khoan" on public.vision_state;
create policy "chi chu tai khoan" on public.vision_state
  for all to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);

revoke all on public.vision_state from anon;
grant select, insert, update, delete on public.vision_state to authenticated;

-- Ảnh trong bảng của từng mục tiêu (mỗi ảnh một dòng; xóa thì đánh dấu deleted để máy khác xóa theo)
create table if not exists public.vision_photos (
  user_id    uuid not null default auth.uid() references auth.users (id) on delete cascade,
  id         text not null,
  goal       text not null,
  data       text not null default '' check (length(data) < 600000),
  deleted    boolean not null default false,
  updated_at timestamptz not null default now(),
  primary key (user_id, id)
);
alter table public.vision_photos enable row level security;
drop policy if exists "chi chu tai khoan" on public.vision_photos;
create policy "chi chu tai khoan" on public.vision_photos
  for all to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);
revoke all on public.vision_photos from anon;
grant select, insert, update, delete on public.vision_photos to authenticated;
```

### 3. Tạo tài khoản đăng nhập cho app

1. **Authentication → Users → Add user**: nhập email, mật khẩu, chọn **Auto Confirm User**.
2. Trong cài đặt đăng nhập của Authentication, tắt **Allow new users to sign up** để người lạ không đăng ký được.

### 4. Lấy hai thông tin để nối app

Bạn cần **Project URL** và **publishable key** (hoặc `anon` key). Hai thứ này được phép để trong app.

**Đừng bao giờ** gửi cho AI hay bỏ vào app: mật khẩu, `secret` key, `service_role` key.

### 5. Nhờ AI thêm đồng bộ

Chép prompt **Thêm đồng bộ Supabase** ở [cuối trang](#prompt), dán vào đúng cuộc trò chuyện đã làm app. Nhận file mới thì mở lên, vào tab **Edit**, đăng nhập bằng email và mật khẩu ở bước 3, trên cả hai máy. Nếu đã đăng app lên mạng thì khóa lại và đăng bản mới.

Trước khi thay file, nhớ tải bản sao lưu. Đổi một thứ và thêm một ảnh trên máy này, xem máy kia có nhận được không rồi mới yên tâm dùng.

## Mở app trên điện thoại

Mở link GitHub Pages ở trên bằng điện thoại và nhập mật khẩu khóa. iPhone không mở được file `.html` từ app Tệp, nên cần đi qua link.

- **iPhone:** mở bằng **Safari** → nút Chia sẻ → **Thêm vào MH chính** (Add to Home Screen).
- **Android:** mở bằng **Chrome** → menu ⋮ → **Cài đặt ứng dụng** hoặc **Thêm vào màn hình chính**.

Trên iPhone, app ngoài màn hình chính có **kho dữ liệu riêng**, khác với Safari. Vậy nên thêm vào màn hình chính **trước**, rồi mở từ biểu tượng và mới nhập tiến độ. Nếu chọn **Remember on this device** thì ai cầm máy đang mở khóa cũng xem được; muốn bỏ, bấm **Lock and forget this device** trong tab Edit.

Chưa làm đồng bộ thì mỗi máy giữ tiến độ riêng. Trong tab Edit, mục **Move to another device** cho chép tay từ máy này sang máy kia (máy nhận bị thay toàn bộ, không gộp; ảnh trong các bảng ảnh không đi theo). Đã đăng nhập đồng bộ thì đừng dùng cách chép tay.
