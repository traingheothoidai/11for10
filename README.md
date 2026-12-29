<div align="center">

![11for10](images/banner.png)

# 11for10

**The Windows 11 experience for Windows 10**<br>
Trải nghiệm Windows 11 trên Windows 10

[![Latest release](https://img.shields.io/github/v/release/traingheothoidai/11for10?style=flat-square&label=release&color=0067C0)](https://github.com/traingheothoidai/11for10/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/traingheothoidai/11for10/total?style=flat-square&color=0067C0)](https://github.com/traingheothoidai/11for10/releases)
![Windows 10 x64](https://img.shields.io/badge/Windows%2010-x64-0067C0?style=flat-square)

**[Download / Tải về](https://github.com/traingheothoidai/11for10/releases/latest)** | **[Website](https://huynhkimtoan.io.vn/11for10/)**

[English](#english) | [Tiếng Việt](#tiếng-việt) | [Credits](#credits)

![Demo](images/demo.gif)

</div>

---

## English

11for10 brings the Windows 11 look and a set of focused desktop tools to Windows 10. Everything comes in one installer: choose the parts you need, and update or remove each of them separately.

- [Apps](#apps)
- [Appearance](#appearance)
- [One installer for everything](#one-installer-for-everything)
- [Requirements](#requirements)
- [Installation](#installation)
- [FAQ](#faq)

### Apps

#### Explorer11

Tabs and a bookmarks bar in the File Explorer you already use.

![Explorer11](images/explorer11.png)

- Each tab has its own back and forward history. A closed tab comes back with it.
- Middle-click a folder to open it in a new tab. Drag tabs to reorder them, duplicate one or move it to its own window.
- Keep folders on a bookmarks bar, in groups if you like. The star in the address box adds the folder you are in.
- Taller Windows 11 address bar in matching colors. The width of the search box is remembered.
- After Explorer restarts, your tabs can be restored.

Keys: `Ctrl+T` new tab, `Ctrl+Shift+T` reopen closed tab, `Ctrl+W` close tab, `Ctrl+Tab` next tab, `Ctrl+Shift+D` bookmark this folder, `Ctrl+Shift+B` show or hide the bookmarks bar.

#### Notepad11

A plain text editor with tabs that does not lose your notes.

![Notepad11](images/notepad11.png)

- Unsaved notes are kept as encrypted drafts and are there when you come back.
- Find, replace, go to line and zoom.
- Drop several files into the window to open them in tabs.
- Can open .txt files by default and take the place of Notepad in Start.

Keys: `Ctrl+T` new tab, `Ctrl+H` replace, `Ctrl+G` go to line, `Ctrl+Alt+S` save all changed tabs.

#### TaskManager11

Processes and performance in the Windows 11 layout.

![TaskManager11](images/taskmanager11.png)

- Processes, performance, app history, startup apps, users, details and services.
- Live charts for CPU, GPU, memory, disk and network, with the make-up of your memory.
- Search in any list, end a process, run a new task.
- Opens from the taskbar menu and with the usual keys. Only a small process stays when you close it.

Keys: `Ctrl+Shift+Esc` open, `Ctrl+1 - Ctrl+8` switch page, `Ctrl+F` search, `Alt+N` run new task.

#### ScreenShot11

Capture, record video and take long scrolling pictures with one shortcut.

![ScreenShot11](images/screenshot11.png)

| Record video | Scrolling capture |
| :---: | :---: |
| ![Record video](images/recording.png) | ![Scrolling capture](images/scrolling.png) |

- **Capture** an area, a window or the whole screen. Mark it with a pen, lines, arrows, boxes, ellipses, a highlighter, text and numbers, or blur what is private. Shapes can still be moved and resized.
- **Record** the area or the whole screen to MP4 with computer sound. A glowing red pointer shows people where to look. The buttons do not appear in the video.
- **Scroll** through an article, a chat or a long Word file and get one tall picture. Use your own mouse wheel or let it scroll for you.

Keys: `Ctrl+Shift+S` start, `Enter` copy, `Ctrl+S` save as PNG, `R` record video, `L` scrolling capture, `Ctrl+Shift+X` red pointer while recording.

#### Clipboard11

Collect many things, then paste exactly the one you need.

![Clipboard11](images/clipboard11.png)

- Up to 50 texts, pictures and files. Paste one, or all texts at once.
- Kept in memory only, never written to disk.
- Leaves out what password managers mark as private.
- `Ctrl+C` and `Ctrl+V` keep working as before.

Keys: `Ctrl+Shift+C` collect, `Ctrl+Shift+V` choose and paste, `1 - 9` paste that item.

#### NetSpeed11 + Clock11

Your network speed and your own clock, right on the taskbar.

![NetSpeed11 + Clock11](images/netspeed11-clock11.png)

- **NetSpeed11** shows live upload and download speed. Choose the adapter, unit, decimals, font, colors and how often it updates.
- **Clock11** sets the font, color and format of the taskbar clock, with seconds if you want them. A click still opens the Windows calendar.

### Appearance

![Shadow11 in light and dark](images/shadow11.png)

| Part | What it does |
| --- | --- |
| **Windows 11 Light / Dark** | Complete light and dark themes for windows, menus and the taskbar |
| **Shadow11** | Rounded corners and soft shadows for windows, menus and the taskbar, with adjustable strength. In dark mode, Control Panel and other built-in apps turn dark too |
| **Windows 11 icons** | Replaces the system icons. The originals can be restored at any time |
| **Obsidian cursors** | A matching set of 15 mouse cursors, also on the sign-in screen |
| **OldNewExplorer** | A cleaner File Explorer window |
| **TrayIcon11** | Sharp tray icons for Orca and FxSound that match a light or dark taskbar. The FxSound icon moves with the sound |

### One installer for everything

![Installer](images/setup.png)

- Install, update or remove every app and appearance part on its own.
- Get a notification when there is a new version. Each download is checked by SHA-256 and signature before it is opened.
- Check the restore point and system status before changing the appearance.
- All apps start from a single task when you sign in.
- English and Vietnamese, light and dark.

### Requirements

| | |
| --- | --- |
| **Apps** | Windows 10 64-bit, .NET Framework 4.8 |
| **Appearance** | Windows 10 version 22H2 (build 19045), administrator rights |
| **Language** | English and Vietnamese (Clock11 is in English) |

### Installation

1. Download the `.exe` file from the [latest release](https://github.com/traingheothoidai/11for10/releases/latest) and open it.
2. On the **Apps** page, choose the apps you want.
3. On the **Windows 11** page, choose the appearance parts you want.
4. Click **Install**. To change, update or remove any part later, open **11for10** from the Start menu.

> [!IMPORTANT]
> Some appearance parts change Windows system files. Save your work and create a restore point before you apply them.

### FAQ

<details>
<summary><b>Why does Windows show "Windows protected your PC"?</b></summary>

<br>11for10 is signed with its own certificate, not one issued by a public certificate authority, so SmartScreen does not recognize it. If you downloaded the file from this page, choose **More info**, then **Run anyway**. You can compare its SHA-256 with the one shown on the release page, or drop the file on the [website](https://huynhkimtoan.io.vn/11for10/#verify) to check it.
</details>

<details>
<summary><b>How do updates work?</b></summary>

<br>11for10 checks for a new release after you sign in and once a day, then notifies you. Nothing is installed until you agree.
</details>

<details>
<summary><b>Can a video include my microphone?</b></summary>

<br>No. ScreenShot11 records the sound your PC is playing, not the microphone.
</details>

<details>
<summary><b>Why do I not see the bookmarks bar?</b></summary>

<br>It appears with your first bookmark. Click the star in the address box, or press `Ctrl+Shift+B`. It needs the tall address bar and matching colors, both on by default.
</details>

<details>
<summary><b>How do I change the language?</b></summary>

<br>Open **11for10** from the Start menu, go to **Options** and choose **English** or **Tiếng Việt**. The choice applies to Setup and all apps. Apps that are already open follow when you open them again.
</details>

<details>
<summary><b>Does it work offline?</b></summary>

<br>Yes. Only checking for and downloading updates needs an internet connection.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

<br>Open **11for10** from the Start menu and choose which apps or appearance parts to remove. Your documents and drafts are kept.
</details>

---

## Tiếng Việt

11for10 mang giao diện Windows 11 và bộ công cụ gọn nhẹ lên Windows 10. Tất cả nằm trong một bộ cài: bạn chọn phần cần dùng, cập nhật hoặc gỡ riêng từng phần.

- [Ứng dụng](#ứng-dụng)
- [Giao diện](#giao-diện)
- [Một bộ cài cho tất cả](#một-bộ-cài-cho-tất-cả)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cài đặt](#cài-đặt)
- [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)

### Ứng dụng

#### Explorer11

Thêm tab và thanh dấu trang vào chính File Explorer của Windows.

![Explorer11](images/explorer11.png)

- Mỗi tab có lịch sử lùi và tiến riêng. Mở lại tab vừa đóng thì lịch sử cũng trở lại.
- Nhấn chuột giữa vào thư mục để mở trong tab mới. Kéo để đổi thứ tự tab, nhân đôi hoặc tách tab ra cửa sổ riêng.
- Giữ thư mục hay dùng trên thanh dấu trang, chia nhóm được. Ngôi sao trong ô địa chỉ thêm ngay thư mục đang xem.
- Thanh địa chỉ cao kiểu Windows 11, đồng bộ màu. Độ rộng ô tìm kiếm được ghi nhớ.
- Khi Explorer khởi động lại, các tab có thể được khôi phục.

Phím tắt: `Ctrl+T` tab mới, `Ctrl+Shift+T` mở lại tab vừa đóng, `Ctrl+W` đóng tab, `Ctrl+Tab` tab kế tiếp, `Ctrl+Shift+D` thêm dấu trang, `Ctrl+Shift+B` ẩn hoặc hiện thanh dấu trang.

#### Notepad11

Soạn văn bản thuần, nhiều tab, không làm mất ghi chú.

![Notepad11](images/notepad11.png)

- Ghi chú chưa lưu được giữ thành bản nháp mã hóa, mở lại vẫn còn.
- Tìm, thay thế, tới dòng và phóng to thu nhỏ.
- Thả nhiều tệp vào cửa sổ để mở thành từng tab.
- Có thể mở .txt mặc định và thay Notepad trong menu Start.

Phím tắt: `Ctrl+T` tab mới, `Ctrl+H` thay thế, `Ctrl+G` tới dòng, `Ctrl+Alt+S` lưu mọi tab có thay đổi.

#### TaskManager11

Tiến trình và hiệu suất theo bố cục Windows 11.

![TaskManager11](images/taskmanager11.png)

- Tiến trình, hiệu suất, lịch sử ứng dụng, ứng dụng khởi động, người dùng, chi tiết và dịch vụ.
- Biểu đồ trực tiếp cho CPU, GPU, RAM, ổ đĩa và mạng, kèm thành phần bộ nhớ.
- Tìm trong mọi danh sách, kết thúc tiến trình, chạy tác vụ mới.
- Mở từ menu thanh tác vụ và phím quen thuộc. Khi đóng chỉ còn một tiến trình nhỏ chạy nền.

Phím tắt: `Ctrl+Shift+Esc` mở ứng dụng, `Ctrl+1 - Ctrl+8` chuyển trang, `Ctrl+F` tìm kiếm, `Alt+N` chạy tác vụ mới.

#### ScreenShot11

Chụp ảnh, quay video và chụp cuộn trang dài chỉ với một phím tắt.

![ScreenShot11](images/screenshot11.png)

| Quay video | Chụp cuộn |
| :---: | :---: |
| ![Quay video](images/recording.png) | ![Chụp cuộn](images/scrolling.png) |

- **Chụp** một vùng, một cửa sổ hoặc cả màn hình. Đánh dấu bằng bút, đường thẳng, mũi tên, khung, elip, dạ quang, chữ, số thứ tự hoặc làm mờ phần riêng tư. Hình đã vẽ vẫn dời và đổi cỡ được.
- **Quay** vùng đã chọn hoặc cả màn hình thành MP4, kèm âm thanh máy tính. Chuột thành chấm đỏ phát sáng để người xem dễ theo dõi. Thanh nút không lọt vào video.
- **Cuộn** qua bài báo, đoạn chat hay tệp Word dài để có một ảnh liền. Tự lăn chuột hoặc để ứng dụng tự cuộn.

Phím tắt: `Ctrl+Shift+S` bắt đầu, `Enter` chép ảnh, `Ctrl+S` lưu PNG, `R` quay video, `L` chụp cuộn, `Ctrl+Shift+X` chấm đỏ khi đang quay.

#### Clipboard11

Gom nhiều nội dung rồi dán đúng mục bạn cần.

![Clipboard11](images/clipboard11.png)

- Tối đa 50 đoạn chữ, ảnh và tệp. Dán từng mục hoặc dán mọi đoạn chữ một lần.
- Chỉ nằm trong bộ nhớ RAM, không ghi ra ổ đĩa.
- Bỏ qua nội dung được trình quản lý mật khẩu đánh dấu bảo mật.
- `Ctrl+C` và `Ctrl+V` vẫn hoạt động như cũ.

Phím tắt: `Ctrl+Shift+C` gom nội dung, `Ctrl+Shift+V` chọn để dán, `1 - 9` dán mục tương ứng.

#### NetSpeed11 + Clock11

Tốc độ mạng và đồng hồ theo ý bạn, ngay trên thanh tác vụ.

![NetSpeed11 + Clock11](images/netspeed11-clock11.png)

- **NetSpeed11** hiện tốc độ tải lên và tải xuống trực tiếp. Chọn được card mạng, đơn vị, số lẻ, phông chữ, màu và nhịp cập nhật.
- **Clock11** đổi phông chữ, màu và định dạng đồng hồ, thêm giây nếu muốn. Nhấp vào vẫn mở lịch của Windows.

### Giao diện

![Shadow11 ở nền sáng và nền tối](images/shadow11.png)

| Thành phần | Chức năng |
| --- | --- |
| **Windows 11 Light / Dark** | Trọn bộ theme sáng và tối cho cửa sổ, menu và thanh tác vụ |
| **Shadow11** | Bo góc, đổ bóng mềm cho cửa sổ, menu và thanh tác vụ, chỉnh được độ đậm. Ở chế độ tối, Control Panel và các ứng dụng có sẵn cũng tối theo |
| **Icon Windows 11** | Thay icon hệ thống, khôi phục icon gốc bất cứ lúc nào |
| **Con trỏ Obsidian** | Bộ 15 con trỏ chuột đồng bộ, dùng cả ở màn hình đăng nhập |
| **OldNewExplorer** | Cửa sổ File Explorer gọn hơn |
| **TrayIcon11** | Icon khay sắc nét cho Orca và FxSound, hợp màu thanh tác vụ sáng hoặc tối. Icon FxSound chuyển động theo âm thanh |

### Một bộ cài cho tất cả

![Bộ cài](images/setup.png)

- Cài, cập nhật hoặc gỡ riêng từng ứng dụng và từng phần giao diện.
- Có thông báo khi ra bản mới. Mỗi tệp tải về đều được kiểm tra SHA-256 và chữ ký trước khi mở.
- Kiểm tra điểm khôi phục và tình trạng hệ thống trước khi đổi giao diện.
- Mọi ứng dụng khởi động từ một tác vụ duy nhất khi bạn đăng nhập.
- Tiếng Việt và tiếng Anh, nền sáng và nền tối.

### Yêu cầu hệ thống

| | |
| --- | --- |
| **Ứng dụng** | Windows 10 64-bit, .NET Framework 4.8 |
| **Giao diện** | Windows 10 22H2 (19045), quyền quản trị |
| **Ngôn ngữ** | Tiếng Việt và tiếng Anh (Clock11 dùng tiếng Anh) |

### Cài đặt

1. Tải tệp `.exe` ở [bản mới nhất](https://github.com/traingheothoidai/11for10/releases/latest) rồi mở lên.
2. Ở trang **Ứng dụng**, chọn ứng dụng bạn cần.
3. Ở trang **Windows 11**, chọn phần giao diện bạn muốn.
4. Bấm **Cài đặt**. Khi cần đổi, cập nhật hoặc gỡ từng phần, mở **11for10** trong menu Start.

> [!IMPORTANT]
> Một số phần giao diện thay đổi tệp hệ thống của Windows. Hãy lưu công việc và tạo điểm khôi phục trước khi áp dụng.

### Câu hỏi thường gặp

<details>
<summary><b>Vì sao Windows báo "Windows protected your PC"?</b></summary>

<br>11for10 được ký bằng chứng chỉ riêng, không phải chứng chỉ của tổ chức cấp phép công cộng, nên SmartScreen chưa nhận ra. Nếu bạn tải tệp từ trang này, chọn **More info**, rồi **Run anyway**. Bạn có thể đối chiếu mã SHA-256 trên trang phát hành, hoặc thả tệp vào [trang web](https://huynhkimtoan.io.vn/11for10/#verify) để kiểm tra.
</details>

<details>
<summary><b>Cập nhật hoạt động thế nào?</b></summary>

<br>11for10 kiểm tra bản mới sau khi bạn đăng nhập và mỗi ngày một lần, rồi thông báo. Chỉ cài khi bạn đồng ý.
</details>

<details>
<summary><b>Video có ghi micro không?</b></summary>

<br>Không. ScreenShot11 ghi âm thanh máy tính đang phát, không ghi micro.
</details>

<details>
<summary><b>Vì sao tôi chưa thấy thanh dấu trang?</b></summary>

<br>Thanh hiện ra khi có dấu trang đầu tiên. Bấm ngôi sao trong ô địa chỉ hoặc nhấn `Ctrl+Shift+B`. Thanh cần bật thanh địa chỉ cao và đồng bộ màu, cả hai đều bật sẵn.
</details>

<details>
<summary><b>Đổi ngôn ngữ thế nào?</b></summary>

<br>Mở **11for10** trong menu Start, vào **Tùy chọn** rồi chọn **Tiếng Việt** hoặc **English**. Lựa chọn áp dụng cho bộ cài và mọi ứng dụng. Ứng dụng đang mở sẽ đổi khi mở lại.
</details>

<details>
<summary><b>Có dùng được khi không có mạng không?</b></summary>

<br>Có. Chỉ việc kiểm tra và tải bản mới cần internet.
</details>

<details>
<summary><b>Gỡ cài đặt thế nào?</b></summary>

<br>Mở **11for10** trong menu Start rồi chọn ứng dụng hoặc phần giao diện cần gỡ. Tài liệu và bản nháp của bạn được giữ lại.
</details>

---

## Credits

- **Clock11** is based on T-Clock Redux.
- **Shadow11** is licensed under GPL-3.0 and carries its own source code. It builds on a Windhawk community mod and MinHook.
- The appearance pack uses **SecureUxTheme** by namazso, **OldNewExplorer**, icons by **niivu** and the **Obsidian** cursors.

All rights belong to their respective authors. 11for10 is an independent project and is not affiliated with Microsoft. Screenshots show sample data.

11for10 là dự án độc lập, không liên kết với Microsoft. Bản quyền các thành phần thuộc về tác giả tương ứng. Hình ảnh dùng dữ liệu mẫu.
