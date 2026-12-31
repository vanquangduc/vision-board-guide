# Tự làm vision board 2027 của riêng bạn

Bạn không cần biết lập trình. Bạn trả lời vài câu hỏi, AI dựng cho bạn một trang web, rồi bạn nhờ nó sửa dần đến khi ưng.

## Chuẩn bị (5 phút)

- Một tài khoản [claude.ai](https://claude.ai), dùng trên laptop cho dễ.
- Vài tấm ảnh bạn thích (không bắt buộc, thêm sau cũng được).
- Ảnh chụp 1–3 giao diện bạn thấy đẹp (Pinterest, app đang dùng). Rất đáng làm: đỡ phải sửa đi sửa lại.

## Các bước

1. Mở claude.ai, tạo cuộc trò chuyện mới.
2. Mở file `PROMPT.md`, chép **toàn bộ** phần trong khung và dán vào, rồi gửi.
3. Trả lời từng câu. Cứ viết như nói chuyện, không cần hay.
4. Đọc bản tóm tắt, thấy đúng thì bảo "xây đi".
5. Tải file `.html` về, bấm đúp để mở bằng Chrome hoặc Edge.
6. Dùng thử, rồi nhắn AI sửa. Mỗi lần nói 1–3 ý cụ thể.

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

Bấm **Chép prompt đồng bộ** ở cuối trang, dán vào đúng cuộc trò chuyện đã làm app. Nhận file mới thì mở lên, đăng nhập bằng email và mật khẩu ở bước 3, trên cả hai máy.

Trước khi thay file, nhớ tải bản sao lưu. Đổi một thứ trên máy này, xem máy kia có nhận được không rồi mới yên tâm dùng.

## Mở app trên điện thoại

Hỏi AI: "làm sao mở app này trên điện thoại của mình mà không ai khác đọc được?".
