# Phoma

Desktop app for Android automation — control phones, inspect layouts, build
drag-and-drop automation flows, and run them as tasks.

This repository hosts the Windows installers, named
`phoma-setup-v<version>.exe`, and the release notes below.

## Download

Get the Windows installer from the
[latest release](https://github.com/phomaapp/phoma-release/releases/latest) or
from [phomaapp.com](https://phomaapp.com). An installed copy updates itself.
Pre-releases are beta builds.

Android builds of **Phoma Companion** use `companion-v<version>` release tags
and `phoma-companion-v<version>.apk` assets. Their release notes are maintained
in [`companion/README.md`](companion/README.md). Companion releases never take
over the desktop app's **Latest** label.

## Release notes

What each release changes, newest first. Phoma shows these notes on its
About screen, next to an available update and for the version you are running,
in English or Vietnamese.

### v2.0.1-beta.1 — 2026-12-21

**English**

- **Closing the window**: the X now asks whether to hide Phoma in the tray, where runs and schedules keep going, or to quit. Tick **Don't ask again** to always hide it in the tray; you can change this any time in **Settings**. If you had turned on keeping Phoma in the tray yourself, the X still hides it as before.

**Tiếng Việt**

- **Đóng cửa sổ**: bấm X giờ sẽ hỏi bạn muốn thu Phoma về khay hệ thống, nơi các lượt chạy và lịch vẫn tiếp tục, hay thoát hẳn. Tích **Lần sau không hỏi** để luôn thu về khay; bạn đổi lại được bất cứ lúc nào trong **Cài đặt**. Nếu trước đây bạn đã tự bật chạy tiếp ở khay, bấm X vẫn thu về khay như cũ.

### v2.0.0 — 2026-11-26

**English**

- **Phoma 2.0**: the first stable release since 1.1.6, with everything from the 2.0 betas. The app is now called **Phoma** in the Start menu, the window title, the tray and notifications; if you pinned it to the taskbar, pin it again once after updating.
- **Account**: sign in to start, or create an account in your browser with email or Google. Each account's data stays separate on a shared computer. Flows and phones saved by 1.x are not carried over to 2.0.
- **Agent**: an AI agent on every screen builds flows and works your phones, and Claude Code or Codex subscription accounts can work through Phoma too. It asks you before it installs or removes anything.
- **Editor**: open several flows at once in tabs, each with its own undo, and get a warning before leaving unsaved changes. A new **App action** block lets a flow manage saved flows, phone names and the app library.
- **Phones**: give phones nicknames and see what each one is doing from the light in its header. Clicking a phone opens the inspector: a searchable layout tree, element properties you can copy, and the phone's apps.
- **Apps**: a library of the apps you put on your phones, from an .apk, a split bundle (.xapk, .apks, .apkm) or Google Play, installed on the phones you pick.
- **Store and Sell**: browse and buy flows on the **Store**, and sell your own on **Sell**, with reviews, sales and payouts.
- **Plans and teams**: buy a plan for your team, invite people by email, share flows with them, and use a teammate's phone over the internet as if it were plugged into your computer.
- **Referral**: share your invite link to earn free days as people join, plus a commission on what they pay.
- **Notifications**: a bell with an inbox tells you what happens to your account, and announcements show at the top of the main screens.
- **Settings**: choose the language, whether closing the window keeps Phoma in the tray, how many runs go at once, the phone screen quality and how many steps the Agent may take. Phoma remembers your choices and reopens on the screen you left.
- **About and updates**: see what an update brings before you install it. Phoma checks for a new version when it opens, and **Email support** writes to support@phomaapp.com.

**Tiếng Việt**

- **Phoma 2.0**: bản ổn định đầu tiên kể từ 1.1.6, gồm mọi thứ của các bản beta 2.0. App giờ tên là **Phoma** trong Start menu, tiêu đề cửa sổ, khay hệ thống và thông báo; nếu bạn đã ghim app lên taskbar, hãy ghim lại một lần sau khi cập nhật.
- **Tài khoản**: đăng nhập để bắt đầu, hoặc tạo tài khoản trên trình duyệt bằng email hay Google. Dữ liệu của mỗi tài khoản tách riêng khi dùng chung một máy. Flow và điện thoại đã lưu ở bản 1.x không được chuyển sang 2.0.
- **Agent**: AI agent có mặt ở mọi màn, dựng flow và thao tác trên điện thoại của bạn; tài khoản thuê bao Claude Code hoặc Codex cũng làm việc được qua Phoma. Lần nào cài hay gỡ ứng dụng, Agent cũng hỏi bạn trước.
- **Trình chỉnh sửa**: mở nhiều flow cùng lúc trong các tab, mỗi tab có lịch sử hoàn tác riêng, và được cảnh báo trước khi rời flow còn thay đổi chưa lưu. Khối **Thao tác ứng dụng** mới cho flow quản lý flow đã lưu, tên điện thoại và kho ứng dụng.
- **Điện thoại**: đặt tên gợi nhớ cho điện thoại và xem mỗi máy đang làm gì qua đèn màu trên phần đầu. Bấm vào điện thoại là mở trình kiểm tra bố cục: cây bố cục tìm kiếm được, thuộc tính phần tử chép được, và các ứng dụng trên máy.
- **Kho ứng dụng**: thư viện các ứng dụng bạn cài lên điện thoại, từ tệp .apk, gói chia nhỏ (.xapk, .apks, .apkm) hoặc Google Play, cài lên các điện thoại bạn chọn.
- **Cửa hàng và Bán flow**: xem và mua flow ở **Cửa hàng**, bán flow của bạn ở **Bán flow**, kèm kết quả duyệt, doanh số và rút tiền.
- **Gói và team**: mua gói cho team, mời người khác qua email, chia sẻ flow cho họ, và dùng điện thoại của đồng đội qua internet như đang cắm vào máy của bạn.
- **Giới thiệu**: chia sẻ liên kết mời để nhận thêm ngày dùng miễn phí khi có người tham gia, cùng hoa hồng trên số tiền họ trả.
- **Thông báo**: chuông kèm hộp thư báo những việc xảy ra với tài khoản của bạn, và thông báo chung hiện ở đầu các màn chính.
- **Cài đặt**: chọn ngôn ngữ, đóng cửa sổ thì Phoma chạy tiếp ở khay hệ thống hay thoát, số lượt chạy cùng lúc, chất lượng màn hình điện thoại và số bước Agent được làm. Phoma nhớ lựa chọn của bạn và mở lại đúng màn bạn đang dùng.
- **Thông tin và cập nhật**: xem bản cập nhật có gì mới trước khi cài. Phoma kiểm tra phiên bản mới khi mở, và **Email hỗ trợ** gửi tới support@phomaapp.com.

### v2.0.0-beta.17 — 2026-11-26

**English**

- **Support**: **Email support** on **About** now writes to support@phomaapp.com, the same address the website gives.

**Tiếng Việt**

- **Hỗ trợ**: **Email hỗ trợ** ở **Thông tin** giờ gửi tới support@phomaapp.com, cùng địa chỉ ghi trên website.

### v2.0.0-beta.16 — 2026-11-26

**English**

- **Updates**: Phoma's releases and their notes have a new home on GitHub, [github.com/phomaapp/phoma-release](https://github.com/phomaapp/phoma-release). Updates and **Release history** on **About** now go there directly; links to the old address keep working.

**Tiếng Việt**

- **Cập nhật**: các bản phát hành của Phoma và ghi chú đi kèm đã chuyển sang địa chỉ mới trên GitHub, [github.com/phomaapp/phoma-release](https://github.com/phomaapp/phoma-release). Bản cập nhật và **Lịch sử phát hành** ở **Thông tin** giờ trỏ thẳng tới đó; liên kết theo địa chỉ cũ vẫn dùng được.

### v2.0.0-beta.15 — 2026-11-20

**English**

- **Sidebar**: **Settings** and **About** now sit beside the account at the foot, while **Team & plan** keeps team work and invitations together. **Flow** comes before **Editor**, following the way a flow is picked before it is edited.
- **Updates**: Phoma checks for a new version when it opens, marks **About** with a dot and shows a notification with the version ready to install.
- **Phones**: what each phone is doing is now the coloured light in its header. Hover over it to read the full state without spending another line below every phone.

**Tiếng Việt**

- **Thanh bên**: **Cài đặt** và **Thông tin** giờ nằm cạnh tài khoản ở chân thanh bên; nhóm **Team & gói** giữ phần team và mời bạn bè cùng nhau. **Flow** đứng trước **Trình chỉnh sửa**, theo đúng thứ tự chọn flow rồi chỉnh sửa.
- **Cập nhật**: Phoma kiểm tra phiên bản mới khi mở, đánh dấu chấm trên **Thông tin** và hiện thông báo kèm phiên bản đã sẵn sàng để cài.
- **Điện thoại**: trạng thái của mỗi điện thoại giờ là đèn màu ngay trên phần đầu. Rê chuột lên đèn để đọc đầy đủ mà không tốn thêm một dòng dưới mỗi điện thoại.

### v2.0.0-beta.14 — 2026-11-19

**English**

- **Agent**: Claude Code and Codex subscription accounts can now work through Phoma directly. They keep their own conversation while using the same confirmed, safe actions as the built-in Agent.
- **Flows**: a new **App action** block lets a flow manage saved flows, phone names and the app library, then save an action's result for the next block. It keeps these actions local to Phoma; flows locked by the Store cannot use them.

**Tiếng Việt**

- **Agent**: tài khoản thuê bao Claude Code và Codex giờ làm việc trực tiếp qua Phoma. Mỗi bên vẫn giữ cuộc trò chuyện riêng nhưng dùng cùng các thao tác an toàn, có xác nhận như Agent có sẵn.
- **Flow**: khối **Thao tác ứng dụng** mới cho flow quản lý flow đã lưu, tên điện thoại và kho ứng dụng, rồi lưu kết quả để khối tiếp theo dùng. Thao tác chỉ chạy trong Phoma; flow bị khóa từ Cửa hàng không dùng được.

### v2.0.0-beta.13 — 2026-11-19

**English**

- **Inspector**: **Inspect mode** is now on by default, so clicking a phone opens the inspector. Turn it off on the **Display** tab to control phones by clicking them.
- **Inspector**: a cleaner inspector. The header names the phone, its address and its resolution. The tool bar shows which panel is open, and every panel has its own header, actions and close button.
- **Inspector**: the layout tree shows short class names with each element's text and ID, opens fully, and can be searched by class, text or ID. Hover over an element to outline it on the phone. Properties are grouped, and the element's position, size and center point (where to tap) can be copied.
- **Inspector**: the **Apps** and **Install APK** panels are clearer. Installing shows the file and its size, and lists the phones it will install on before you start.
- **Settings kept**: Phoma now remembers your choices for each account, including **Inspect mode**, how phone screens are rotated, the open tab on **Phones**, the Agent panel and its width, the options when installing an APK or adding a run, and the height of the run queue. Signing in with another account brings that account's own choices.
- **Pick up where you left off**: reopening Phoma brings back the screen you were on, each screen's tab, search and filters, and the Agent chat you had open with any message you had not sent yet.
- **Pick up where you left off**: if Phoma closes while a dialog is open, such as renaming a phone or flow, inviting to a team, writing a review, setting a run's schedule, or editing your seller profile, a listing, bank details or a payout, it opens again with what you had typed. **Discard my edits** puts it back as it was. Payments are never kept.

**Tiếng Việt**

- **Trình kiểm tra bố cục**: **Chế độ kiểm tra bố cục** giờ bật sẵn, bấm vào điện thoại là mở trình kiểm tra. Tắt ở tab **Hiển thị** nếu muốn bấm để điều khiển điện thoại.
- **Trình kiểm tra bố cục**: giao diện gọn hơn. Phần đầu ghi tên điện thoại, địa chỉ và độ phân giải. Thanh công cụ cho biết bảng nào đang mở, và mỗi bảng có tiêu đề, nút thao tác và nút đóng riêng.
- **Trình kiểm tra bố cục**: cây bố cục hiện tên class ngắn gọn kèm chữ và ID của từng phần tử, mở sẵn toàn bộ, và tìm được theo class, chữ hoặc ID. Rê chuột lên một phần tử để thấy nó được viền trên màn hình điện thoại. Thuộc tính được chia nhóm, và chép được vị trí, kích thước, tâm (điểm chạm) của phần tử.
- **Trình kiểm tra bố cục**: bảng **Ứng dụng** và **Cài APK** rõ ràng hơn. Khi cài, app hiện tên tệp, dung lượng và danh sách điện thoại sẽ được cài trước khi bắt đầu.
- **Lưu cấu hình**: Phoma giờ nhớ lựa chọn của bạn theo từng tài khoản, gồm **Chế độ kiểm tra bố cục**, góc xoay màn hình điện thoại, tab đang mở ở **Điện thoại**, panel Agent và độ rộng của nó, các tùy chọn khi cài APK hoặc thêm lượt chạy, và chiều cao hàng đợi chạy. Đăng nhập tài khoản khác sẽ dùng lựa chọn của riêng tài khoản đó.
- **Tiếp tục từ chỗ dừng**: mở lại Phoma sẽ về đúng màn hình đang dùng, giữ tab, ô tìm kiếm và bộ lọc của từng màn, cùng cuộc trò chuyện Agent đang mở và tin nhắn chưa gửi.
- **Tiếp tục từ chỗ dừng**: nếu Phoma đóng khi một hộp thoại đang mở, như đổi tên điện thoại hay flow, mời vào team, viết đánh giá, đặt lịch chạy, sửa hồ sơ người bán, mục đăng bán, tài khoản ngân hàng hoặc yêu cầu rút tiền, hộp thoại sẽ mở lại với phần bạn đã gõ. **Bỏ phần đã sửa** đưa về như cũ. Thông tin thanh toán không bao giờ được lưu.

### v2.0.0-beta.12 — 2026-11-11

**English**

- **About**: see what an update brings before you install it, release by release, and what the version you are on changed.
- **About**: a cleaner screen, with your version and release channel, the update and its download progress, the links, and the terms and privacy pages.
- **About**: when Phoma can't check for updates, the screen says so and offers **Try again**.
- **Name**: the app is now called **Phoma**, in the Start menu, the window title, the tray and Windows notifications. Updating keeps the app where it is installed and replaces the old "Phoma App" shortcut. If you pinned the app to the taskbar, pin it again once after updating.

**Tiếng Việt**

- **Thông tin**: xem bản cập nhật có gì mới trước khi cài, theo từng phiên bản, và phiên bản đang dùng đã thay đổi những gì.
- **Thông tin**: màn hình gọn hơn, có phiên bản và kênh phát hành, bản cập nhật kèm tiến độ tải, các liên kết, điều khoản và chính sách quyền riêng tư.
- **Thông tin**: khi Phoma không kiểm tra được bản cập nhật, màn hình báo rõ và có nút **Thử lại**.
- **Tên app**: app giờ tên là **Phoma**, trong Start menu, tiêu đề cửa sổ, khay hệ thống và thông báo của Windows. Cập nhật giữ nguyên thư mục đã cài và thay shortcut "Phoma App" cũ. Nếu bạn đã ghim app lên taskbar, hãy ghim lại một lần sau khi cập nhật.

### v2.0.0-beta.11 — 2026-11-09

**English**

- **Notifications**: Phoma now tells you when something happens to your account: a plan bought or ended, a flow version on the Store approved or rejected, a payout approved, paid or rejected, a team invite or removal.
- **Notifications**: opening one of these takes you to the screen it is about (**Sell**, **Referral** or **Team**) instead of the browser.

**Tiếng Việt**

- **Thông báo**: Phoma báo cho bạn khi có việc xảy ra với tài khoản: mua hoặc hết gói, phiên bản flow trên Cửa hàng được duyệt hay bị từ chối, yêu cầu rút tiền được duyệt, đã chuyển hay bị từ chối, lời mời vào team hay bị gỡ khỏi team.
- **Thông báo**: mở một thông báo như vậy sẽ đưa bạn tới đúng màn liên quan (**Bán flow**, **Giới thiệu** hay **Team**) thay vì mở trình duyệt.

### v2.0.0-beta.10 — 2026-11-07

**English**

- **Apps**: a new **Apps** screen, a library of the apps you put on your phones. Add an .apk or a split bundle (.xapk, .apks, .apkm) from a file, or an app from Google Play, then install it on the phones you pick.
- **Apps**: an app from Google Play installs through the Play Store on each phone. Before sending a file, Phoma checks that the phone's Android version and processor can run it, and explains a failed install in plain words.
- **Agent**: the Agent can list your app library, add apps from Google Play, and install or remove apps on your phones. It asks you every time before it installs or removes anything.
- **Look**: a new, calmer look across the app. Each screen is one panel, colours say what things mean, and versions, IDs and dates line up in a monospaced font. The fonts ship with the app.
- **Phones**: each phone tile shows what the phone is doing: running a flow, connected, waiting for you to allow USB debugging, or failed.

**Tiếng Việt**

- **Kho ứng dụng**: màn **Kho ứng dụng** mới, thư viện các ứng dụng bạn cài lên điện thoại. Thêm tệp .apk hoặc gói chia nhỏ (.xapk, .apks, .apkm) từ máy, hoặc ứng dụng trên Google Play, rồi cài lên các điện thoại bạn chọn.
- **Kho ứng dụng**: ứng dụng từ Google Play được cài qua Play Store trên từng điện thoại. Trước khi gửi tệp, Phoma kiểm tra phiên bản Android và bộ xử lý của điện thoại có chạy được không, và báo lỗi cài đặt bằng lời dễ hiểu.
- **Agent**: Agent xem được thư viện ứng dụng, thêm ứng dụng từ Google Play, cài hoặc gỡ ứng dụng trên điện thoại của bạn. Lần nào cài hay gỡ, Agent cũng hỏi bạn trước.
- **Giao diện**: giao diện mới, dịu mắt hơn trên toàn app. Mỗi màn là một khung, màu sắc cho biết ý nghĩa, còn phiên bản, mã và ngày tháng thẳng hàng nhờ phông chữ đơn cách. Phông chữ đi kèm app.
- **Điện thoại**: mỗi ô điện thoại ghi rõ điện thoại đang làm gì: đang chạy flow, đã kết nối, đang chờ bạn cho phép gỡ lỗi USB, hay bị lỗi.

### v2.0.0-beta.9 — 2026-11-06

**English**

- **Store**: a new **Store** screen to browse flows for sale, see what each one does (its steps, the apps it opens, whether it uses the internet), buy it, and install or update the flows you own.
- **Sell**: a new **Sell** screen to sell your own flows: open a seller account, list a flow, upload new versions, follow reviews and sales, and request payouts. **Sell on the Store** in a flow's menu leads here.
- **Store**: a flow bought from the Store runs and can be renamed or deleted, but it cannot be opened in the editor or shared with a team.
- **Store**: a Store link on phomaapp.com opens the flow's page in the app.

**Tiếng Việt**

- **Cửa hàng**: màn **Cửa hàng** mới để xem các flow đang bán, biết mỗi flow làm gì (các bước, ứng dụng nó mở, có dùng internet không), mua, cài và cập nhật các flow bạn sở hữu.
- **Bán flow**: màn **Bán flow** mới để bán flow của bạn: mở tài khoản người bán, đăng bán flow, tải lên phiên bản mới, theo dõi kết quả duyệt và doanh số, rút tiền. Mục **Bán trên Cửa hàng** trong menu của flow dẫn tới đây.
- **Cửa hàng**: flow mua từ Cửa hàng chạy được, đổi tên hay xóa được, nhưng không mở được trong trình chỉnh sửa và không chia sẻ cho team được.
- **Cửa hàng**: liên kết Cửa hàng trên phomaapp.com mở thẳng trang của flow trong app.

### v2.0.0-beta.8 — 2026-11-06

**English**

- **Account**: create an account in your browser from the sign-in screen, with email or Google; the app signs you in when you are done.
- **Referral**: a new **Referral** screen. Share your invite link, see who joined, and earn free days as people join plus a commission on what they pay, paid to your bank account.
- **Account**: the sign-up, sign-in and password reset pages open in the app's language.

**Tiếng Việt**

- **Tài khoản**: tạo tài khoản trên trình duyệt ngay từ màn đăng nhập, bằng email hoặc Google; xong là app tự đăng nhập.
- **Giới thiệu**: màn **Giới thiệu** mới. Chia sẻ liên kết mời, xem ai đã tham gia, nhận thêm ngày dùng miễn phí khi có người tham gia cùng hoa hồng trên số tiền họ trả, chuyển về tài khoản ngân hàng của bạn.
- **Tài khoản**: các trang đăng ký, đăng nhập và đặt lại mật khẩu mở đúng ngôn ngữ của app.

### v2.0.0-beta.7 — 2026-11-05

**English**

- **Look**: one look across the app. Buttons, fields and dialogs have the same size and style on every screen, and the wording says the same thing the same way in English and Vietnamese.
- **Icons**: icons show without an internet connection.
- **Agent**: signing an agent out, or removing its API key, now says that it deletes the agent.
- **Team**: **Remove from team** is named the same way everywhere, and never deletes the member or the flow.

**Tiếng Việt**

- **Giao diện**: giao diện đồng nhất trên toàn app. Nút, ô nhập và hộp thoại cùng kích thước, cùng kiểu ở mọi màn, cách dùng từ thống nhất cả tiếng Anh lẫn tiếng Việt.
- **Biểu tượng**: biểu tượng hiện đầy đủ cả khi không có mạng.
- **Agent**: lệnh đăng xuất agent hay gỡ API key giờ ghi rõ là sẽ xóa luôn agent.
- **Team**: **Gỡ khỏi team** được gọi cùng một tên ở mọi nơi, và không bao giờ xóa thành viên hay flow.

### v2.0.0-beta.6 — 2026-11-04

**English**

- **Settings**: a new **Settings** screen: the language, whether closing the window keeps Phoma running in the tray, how many runs go at once, the phone screen's quality, and how many steps the Agent may take per message. Every change saves itself.
- **Settings**: the run queue's width and the phone screen settings are remembered after a restart.

**Tiếng Việt**

- **Cài đặt**: màn **Cài đặt** mới: ngôn ngữ, đóng cửa sổ thì Phoma chạy tiếp ở khay hệ thống hay thoát, số lượt chạy cùng lúc, chất lượng màn hình điện thoại, và số bước tối đa Agent được làm cho mỗi tin nhắn. Mọi thay đổi tự lưu.
- **Cài đặt**: độ rộng hàng đợi chạy và thiết lập màn hình điện thoại được nhớ lại sau khi khởi động lại.

### v2.0.0-beta.5 — 2026-11-03

**English**

- **Notifications**: a bell in the top bar shows new notices, with an inbox to read them all and mark them read.
- **Banners**: announcements show at the top of the **Phones**, **Flow** and **Team** screens; a banner you close stays closed.
- **Look**: every screen has a top bar with its name, the bell and the Agent button.

**Tiếng Việt**

- **Thông báo**: chuông trên thanh tiêu đề báo thông báo mới, kèm hộp thư để đọc tất cả và đánh dấu đã đọc.
- **Banner**: thông báo chung hiện ở đầu màn **Điện thoại**, **Flow** và **Team**; banner đã đóng sẽ không hiện lại.
- **Giao diện**: mọi màn có thanh tiêu đề với tên màn, chuông thông báo và nút Agent.

### v2.0.0-beta.4 — 2026-11-02

**English**

- **About**: the Guides and Support links open pages that exist: guides on the phomaapp.com blog, support by email.
- **Updates**: a beta install only updates to beta versions, and a stable install only to stable ones.

**Tiếng Việt**

- **Thông tin**: liên kết Hướng dẫn và Hỗ trợ mở đúng trang: hướng dẫn trên blog phomaapp.com, hỗ trợ qua email.
- **Cập nhật**: bản beta chỉ cập nhật lên bản beta, bản ổn định chỉ cập nhật lên bản ổn định.

### v2.0.0-beta.3 — 2026-10-30

**English**

- **Plans and teams**: buy a plan for your team in the app, invite people by email, and manage members and roles on the new **Team** screen.
- **Team**: share flows with your team. Teammates get their own copy and can update it when you push a new version.
- **Phones**: use a teammate's phone over the internet, or share yours with the teammates you pick. A shared phone works like one plugged into your own computer.
- **Editor**: open several flows at once in tabs, each with its own undo history. Steps on the canvas show what they do.
- **Agent**: an AI agent on every screen that can build flows and work your phones.
- **Account**: sign in to start; each account's data stays separate on a shared computer.

**Tiếng Việt**

- **Gói và team**: mua gói cho team ngay trong app, mời người khác qua email, quản lý thành viên và vai trò ở màn **Team** mới.
- **Team**: chia sẻ flow cho team. Đồng đội nhận bản sao của riêng họ và cập nhật được khi bạn đẩy phiên bản mới.
- **Điện thoại**: dùng điện thoại của đồng đội qua internet, hoặc chia sẻ điện thoại của bạn cho những đồng đội bạn chọn. Điện thoại được chia sẻ dùng như đang cắm vào máy của bạn.
- **Trình chỉnh sửa**: mở nhiều flow cùng lúc trong các tab, mỗi tab có lịch sử hoàn tác riêng. Các bước trên canvas hiện rõ chúng làm gì.
- **Agent**: AI agent có mặt ở mọi màn, dựng được flow và thao tác trên điện thoại của bạn.
- **Tài khoản**: đăng nhập để bắt đầu; dữ liệu của mỗi tài khoản tách riêng khi dùng chung một máy.

### v2.0.0-beta.2 — 2026-10-29

**English**

- **Account**: reset a forgotten password from the sign-in dialog.
- **Editor**: undo, and a warning before you leave a flow with unsaved changes.
- **Phones**: give your phones nicknames, so you can tell them apart everywhere.
- **Run**: scheduled runs start on time again.

**Tiếng Việt**

- **Tài khoản**: đặt lại mật khẩu đã quên ngay từ hộp đăng nhập.
- **Trình chỉnh sửa**: hoàn tác, và cảnh báo trước khi rời một flow còn thay đổi chưa lưu.
- **Điện thoại**: đặt tên gợi nhớ cho điện thoại để phân biệt chúng ở mọi nơi.
- **Chạy**: các lượt chạy theo lịch lại chạy đúng giờ.

### v2.0.0-beta.1 — 2026-10-07

**English**

- The first beta of Phoma 2.0. Sign in with your Phoma account, and buy and install flows from the store.
- **Updates**: the app offers new versions itself.

**Tiếng Việt**

- Bản beta đầu tiên của Phoma 2.0. Đăng nhập bằng tài khoản Phoma, mua và cài flow từ cửa hàng.
- **Cập nhật**: app tự báo khi có phiên bản mới.
