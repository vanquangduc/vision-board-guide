# Tự làm vision board 2027 của riêng bạn

Bạn không cần biết lập trình. Bạn trả lời vài câu hỏi, AI dựng cho bạn một trang web, rồi bạn nhờ nó sửa dần đến khi ưng. Xem video giới thiệu (tiếng Anh, có tiếng) trước nhé:

{video}

## Chọn một trong hai cách

| | Cách A: Claude web | Cách B: Claude Code |
|---|---|---|
| Phí | Dùng được gói Free (có giới hạn lượt) | **Cần gói trả phí** (Pro trở lên), gói Free không dùng được |
| Cài đặt | Không cần cài gì | Cài app Claude trên máy tính |
| Ai làm | Bạn tự tải file, tự bấm | Claude tự tạo file, tự kiểm tra, tự đẩy lên GitHub khi bạn đồng ý |

Chưa chắc thì chọn **cách A**.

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
| Tên đăng nhập GitHub | Mật khẩu, mã xác nhận, token |
| Project URL và publishable key của Supabase | `secret` key, `service_role` key |
| Ảnh, mục tiêu, sở thích màu sắc | Số thẻ, số tài khoản, giấy tờ |

Đăng nhập thì **bạn tự làm** trong cửa sổ trình duyệt mà công cụ mở ra.

## Cách nhờ sửa cho trúng ý

| Đừng nói | Nên nói |
|---|---|
| "Xấu quá" | "Màu hơi gắt, muốn nhạt như ảnh mình gửi" |
| "Sửa cho đẹp hơn" | "Bo góc tròn hơn, chữ tiêu đề nhỏ lại" |
| "Không chạy" | "Bấm tick việc thứ 2 thì không có gì xảy ra" |

Gửi kèm ảnh chụp màn hình khi báo lỗi.

## Giữ an toàn

- File chứa mục tiêu và chuyện riêng của bạn. **Đừng đăng lên web công khai** hay gửi cho người bạn không muốn đọc.
- Đừng gõ mật khẩu, số thẻ, số tài khoản vào cuộc trò chuyện.
- Trước khi thay bằng file mới, bấm **tải bản sao lưu** trong app.

## Tạo tài khoản GitHub và đưa app lên mạng {#github}

Chỉ cần khi bạn muốn mở app trên điện thoại hoặc gửi link. Dùng trên một máy thì bỏ qua.

### 1. Tạo tài khoản

1. Mở [github.com/signup](https://github.com/signup), nhập email, mật khẩu và tên đăng nhập. Tên này sẽ hiện trong link của bạn.
2. Nhập mã xác nhận GitHub gửi vào email, rồi đăng nhập. Gói miễn phí là đủ.
3. Nên bật xác thực hai lớp: **Settings → Password and authentication**.

### 2. Nhớ trước khi đăng

Trang GitHub Pages là **công khai**, mà app chứa chuyện riêng của bạn. Chỉ đăng **bản đã khóa bằng mật khẩu** (mã hóa). Prompt Claude Code đã yêu cầu làm việc này; nếu dùng Claude web, hãy nhắn: "làm cho mình bản khóa bằng mật khẩu, mã hóa AES, để đăng lên GitHub Pages".

### 3a. Nhờ Claude Code đăng (cách B)

Nhắn: "Đưa bản khóa lên GitHub Pages giúp mình, tên GitHub của mình là ...". Claude sẽ xin phép cài công cụ `gh` rồi mở trang đăng nhập GitHub cho bạn tự đăng nhập.

### 3b. Tự đăng bằng tay (cách A)

1. Trên GitHub bấm **+ → New repository**, đặt tên, chọn **Public**, bấm **Create repository**.
2. Bấm **uploading an existing file**, đổi tên file app đã khóa thành `index.html`, kéo vào, bấm **Commit changes**.
3. Vào **Settings → Pages → Deploy from a branch**, chọn **main** và **/ (root)**, bấm **Save**.
4. Đợi 1–2 phút, mở `https://TEN-CUA-BAN.github.io/TEN-REPO/`.

## Đồng bộ laptop và điện thoại bằng Supabase (làm sau, khi đã ưng app)

Supabase là kho dữ liệu trên mạng, có gói miễn phí. Gói này có thể **tạm dừng** project nếu khoảng một tuần không ai dùng; vào trang Supabase bấm Restore là chạy lại.

### 0. Đăng ký tài khoản Supabase (miễn phí, không cần thẻ)

1. Mở [trang đăng ký Supabase](https://supabase.com/dashboard/sign-up).
2. Chọn **một** trong hai cách: bấm **Continue with GitHub** (nếu đã có GitHub), hoặc điền **Email**, **Password** rồi bấm **Sign up**.
3. Nếu đăng ký bằng email: mở hộp thư, bấm link xác nhận Supabase gửi (không thấy thì xem mục Spam), rồi đăng nhập.
4. Lần đầu vào, Supabase có thể yêu cầu tạo **Organization** (nhóm chứa project): đặt tên tùy ý, loại **Personal**, gói **Free**.

Mật khẩu ở bước này là của **tài khoản Supabase**. Nó khác mật khẩu database (bước 1) và khác mật khẩu đăng nhập app (bước 3). Nên lưu cả ba trong trình quản lý mật khẩu.

### 1. Tạo project

1. Trong Supabase, bấm **New project**.
2. Đặt tên, ví dụ `vision-2027`, chọn vùng Singapore. Đặt mật khẩu database và lưu lại.
3. Bấm **Create new project**, đợi một hai phút cho máy chủ sẵn sàng.

### 2. Tạo bảng lưu dữ liệu

Vào **SQL Editor → New query**, dán đoạn dưới đây rồi bấm **Run**. Đoạn này tạo bảng và chỉ cho đúng tài khoản của bạn đọc dữ liệu.

```sql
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
```

### 3. Tạo tài khoản đăng nhập cho app

1. **Authentication → Users → Add user**: nhập email, mật khẩu, chọn **Auto Confirm User**.
2. Trong cài đặt đăng nhập của Authentication, tắt **Allow new users to sign up** để người lạ không đăng ký được.

### 4. Lấy hai thông tin để nối app

Bạn cần **Project URL** và **publishable key** (hoặc `anon` key). Hai thứ này được phép để trong app.

**Đừng bao giờ** gửi cho AI hay bỏ vào app: mật khẩu, `secret` key, `service_role` key.

### 5. Nhờ AI thêm đồng bộ

Chép prompt **Thêm đồng bộ Supabase** ở [cuối trang](#prompt), dán vào đúng cuộc trò chuyện đã làm app. Nhận file mới thì mở lên, đăng nhập bằng email và mật khẩu ở bước 3, trên cả hai máy.

Trước khi thay file, nhớ tải bản sao lưu. Đổi một thứ trên máy này, xem máy kia có nhận được không rồi mới yên tâm dùng.

## Mở app trên điện thoại

Mở link GitHub Pages ở trên bằng điện thoại, nhập mật khẩu khóa, rồi chọn **Thêm vào màn hình chính** trong menu trình duyệt.
