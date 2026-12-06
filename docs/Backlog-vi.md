# Backlog

## [Vừa] Crop vùng nút Export âm khi cửa sổ hẹp hơn 450px
- `TqkLibrary.CapcutAuto/CapcutAutoClickHelper.cs:286`: `new Rectangle(imageBGRA.Width - 450, 0, 450, 80)` cho X âm nếu ảnh chụp < 450px rộng (cửa sổ thu nhỏ), `Image.Copy` sẽ ném lỗi. Tương tự vùng `bottomWindow` (~dòng 363) nằm ngoài màn hình khi cửa sổ Export lệch. Cần quyết cách xử lý (kẹp vùng vào ảnh hay bỏ qua frame).
- Ghi ngày 2026-12-06.

## [Vừa] Bản DEBUG ghi ảnh vào `C:\` mỗi lần OCR
- `TqkLibrary.CapcutAuto/Extensions.cs:135`, `:145`, `:193`: build DEBUG lưu `C:\BlueButtonMark.png`/`C:\FindTextButton.png`; không có quyền ghi gốc ổ C thì ném lỗi làm hỏng luồng debug. Nên chuyển vào thư mục tạm hoặc bỏ.
- Ghi ngày 2026-12-06.

## [Thấp] `CloseAnotherPopupWindowAsync` chạy fire-and-forget
- `TqkLibrary.CapcutAuto/CapcutAutoClickHelper.cs:162`: task bị bỏ (`_ =`), lỗi trong đó (vd `WindowsTree` ném khi process chết) thành unobserved exception. Nên giữ task và await/quan sát khi kết thúc `ClickProjectWhiteCoverAsync`.
- Ghi ngày 2026-12-06.

## [Thấp] `MouseClickAsync` ném `new Exception()` không thông điệp
- `TqkLibrary.CapcutAuto/Extensions.cs:18`: nên ném `CapcutAutoException` có thông điệp; đổi kiểu exception là thay đổi hành vi công khai nên chưa tự sửa. Biến `area` cũng không được dùng.
- Ghi ngày 2026-12-06.

## [Thấp] Vòng chờ popup Auto captions quay `Task.Delay(1)`
- `TqkLibrary.CapcutAuto/CapcutAutoClickHelper.cs:585`, `:603`: mỗi vòng liệt kê toàn bộ cửa sổ của process gần như liên tục, tốn CPU. Nên tăng lên ~100ms.
- Ghi ngày 2026-12-06.
