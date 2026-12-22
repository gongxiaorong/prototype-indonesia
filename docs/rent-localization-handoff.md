# 租车 App 中文及多语言文案调整表

本次仅调整文案展示：精简按钮、标签和页签，并统一相关确认弹窗及成功提示，不改变功能、操作流程和控制逻辑。按钮优先简短，确认说明保留完整含义。“锁车／解锁”指后轮电机锁止及解除锁止，不代表龙头锁或防盗设防。

请按端别、展示场景及调整前中文定位文案，使用对应表格中的最终文本。中文前后相同表示仅调整外语；表外文案保持不变，原有占位符保留。两端原中文可能不同，请以各自表格为准。

特别说明：表格中的 `X`、`{k}`、`{n}`、`{unit}` 等仅表示运行时变量结构，不是要直接显示的固定文本。实际展示时由系统替换为对应的数量和单位，翻译只需处理变量前后的固定文案，不得把 `X units` 当作最终文案写入项目。

## 用户端

| 展示场景 | 调整前中文 | 最终中文 | 繁体中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|---|
| 寻车按钮 | 鸣笛寻车 | 寻车 | 尋車 | Ring | Bunyikan | ส่งเสียง |
| 启动按钮 | 开锁 | 启动 | 啟動 | Start | Nyalakan | เปิดรถ |
| 关闭按钮 | 关锁 | 关闭 | 關閉 | Stop | Matikan | ปิดรถ |
| 锁车按钮 | 锁电机 | 锁车 | 鎖車 | Lock | Kunci | ล็อก |
| 解锁按钮 | 解锁电机 | 解锁 | 解鎖 | Unlock | Buka Kunci | ปลดล็อก |
| 设防按钮 | 设防 | 设防 | 設防 | Arm | Aktifkan alarm | เปิดกันขโมย |
| 解除设防按钮 | 解除设防 | 解除设防 | 解除設防 | Disarm | Matikan alarm | ปิดกันขโมย |
| 锁车确认弹窗标题 | 锁电机 | 确认锁车 | 確認鎖車 | Confirm Lock | Konfirmasi Kunci | ยืนยันล็อก |
| 解锁确认弹窗标题 | 解锁电机 | 确认解锁 | 確認解鎖 | Confirm Unlock | Konfirmasi Buka Kunci | ยืนยันปลดล็อก |
| 锁车确认弹窗正文 | 电机锁定后车辆将无法骑行 | 锁车后，后轮电机将锁止，车辆无法骑行。 | 鎖車後，後輪電機將鎖止，車輛無法騎行。 | The rear-wheel motor will be locked and the motor cannot be ridden. | Motor roda belakang akan dikunci sehingga motor tidak dapat dikendarai. | เมื่อล็อกรถ มอเตอร์ล้อหลังจะถูกล็อกและไม่สามารถขี่รถได้ |
| 解锁确认弹窗正文 | 电机解锁后车辆将恢复骑行 | 解锁后，后轮电机将解除锁止，车辆可恢复骑行。 | 解鎖後，後輪電機將解除鎖止，車輛可恢復騎行。 | The rear-wheel motor will be unlocked and the motor can be ridden again. | Kunci motor roda belakang akan dilepas sehingga motor dapat dikendarai kembali. | เมื่อปลดล็อกมอเตอร์ล้อหลัง จะกลับมาขี่รถได้ |
| 锁车成功提示 | 锁电机成功 | 锁车成功 | 鎖車成功 | Locked | Berhasil dikunci | ล็อกสำเร็จ |
| 解锁成功提示 | 解锁电机成功 | 解锁成功 | 解鎖成功 | Unlocked | Berhasil dibuka kuncinya | ปลดล็อกสำเร็จ |
| 设防成功提示 | 设防成功 | 设防成功 | 設防成功 | Armed | Alarm aktif | เปิดกันขโมยแล้ว |
| 解除设防成功提示 | 解除设防成功 | 解除设防成功 | 解除設防成功 | Disarmed | Alarm nonaktif | ปิดกันขโมยแล้ว |
| 退款结果提示 | 退款成功 | 退款成功 | 退款成功 | Refund successful | Pengembalian Dana Berhasil | คืนเงินสำเร็จ |
| 退款失败提示 | 退款失败 | 退款失败 | 退款失敗 | Refund failed | Pengembalian Dana Gagal | คืนเงินไม่สำเร็จ |
| 保存成功提示 | 保存成功 | 保存成功 | 儲存成功 | Saved | Berhasil disimpan | บันทึกสำเร็จ |
| 反馈提交成功提示 | 提交成功 | 提交成功 | 提交成功 | Submitted | Berhasil dikirim | ส่งสำเร็จ |
| 登录成功提示 | 登录成功 | 登录成功 | 登入成功 | Logged in | Berhasil masuk | เข้าสู่ระบบสำเร็จ |
| 绑定邮箱 | 绑定邮箱 | 绑定邮箱 | 綁定電郵 | Link Email | Hubungkan Email | ผูกอีเมล |
| 绑定手机号 | 绑定手机号 | 绑定手机号 | 綁定手機號 | Link Phone | Tautkan Ponsel | ผูกโทรศัพท์ |
| 修改密码 | 修改密码 | 修改密码 | 修改密碼 | Change Password | Ubah Sandi | เปลี่ยนรหัส |
| 费用明细 | 费用明细 | 费用明细 | 費用明細 | Fees | Biaya | ค่าธรรมเนียม |
| 密码管理 | 密码管理 | 密码管理 | 密碼管理 | Password | Kata Sandi | รหัสผ่าน |
| 个人信息 | 个人信息 | 个人信息 | 個人資訊 | Personal Info | Info Diri | ข้อมูลส่วนตัว |
| 通用设置 | 通用设置 | 通用设置 | 通用設定 | General | Umum | ทั่วไป |
| 当前版本 | 当前版本 | 当前版本 | 當前版本 | Version | Versi | เวอร์ชัน |
| 编辑 | 编辑 | 编辑 | 編輯 | Edit | Sunting | แก้ไข |
| 时间单位：天 | 天 | 天 | 天 | Days | Hari | วัน |
| 时间单位：小时 | 小时 | 小时 | 小時 | Hours | Jam | ชั่วโมง |
| 支付成功提示 | 支付成功 | 支付成功 | 付款成功 | Paid | Pembayaran berhasil | ชำระเงินสำเร็จ |
| 充值成功提示 | 充值成功 | 充值成功 | 增值成功 | Topped up | Isi ulang berhasil | เติมเงินสำเร็จ |
| 设备绑定成功提示 | 设备绑定成功 | 设备绑定成功 | 設備綁定成功 | Device bound | Perangkat berhasil diikat | ผูกอุปกรณ์สำเร็จ |
| 设备连接成功提示 | 设备连接成功 | 设备连接成功 | 設備連接成功 | Device connected | Perangkat terhubung | เชื่อมต่ออุปกรณ์แล้ว |
| 设备使用中提示 | 该设备使用中，请更换 | 该设备使用中，请更换 | 該設備使用中，請更換 | Device in use. Choose another. | Perangkat sedang digunakan. Pilih yang lain. | อุปกรณ์กำลังใช้งาน เลือกเครื่องอื่น |
| 证件信息保存成功提示 | 证件信息保存成功 | 证件信息保存成功 | 證件資訊儲存成功 | Document info saved | Info dokumen disimpan | บันทึกข้อมูลเอกสารแล้ว |
| 支付中状态 | 支付中 | 支付中 | 付款中 | Paying | Sedang Membayar | กำลังชำระเงิน |
| 待支付状态 | 待支付 | 待支付 | 待付款 | To Pay | Belum Dibayar | รอชำระ |
| 租期期数 | 第{k}/{n}期 | 第{k}/{n}期 | 第{k}/{n}期 | Period {k}/{n} | Periode {k}/{n} | งวดที่ {k}/{n} |
| 以租代购 | 以租代购 | 以租代购 | 以租代購 | Rent to own | Sewa beli | เช่าซื้อ |
| 每期租金 | 每期租金 | 每期租金 | 每期租金 | Rent per period | Sewa per periode | ค่าเช่าต่องวด |
| 期单位 | 期 | 期 | 期 | period(s) | periode | งวด |
| 问题描述输入提示 | 请输入问题描述 | 请输入问题描述 | 請輸入問題描述 | Please enter the issue description | Masukkan deskripsi masalah | กรุณากรอกรายละเอียดปัญหา |
| 租期总时长 | 租赁时长（共 X） | 租期（共 X） | 租期（共 X） | Lease term (X total) | Masa Sewa (total X) | ระยะเวลาเช่า ({n} {unit} รวม) |
| 租期标签 | 租期 | 租期 | 租期 | Lease term | Masa sewa | ระยะเวลาเช่า |
| 租期不足一个周期的计费说明 | 租赁时长不足1个周期的，按1个周期计费 | 租期不足1个周期的，按1个周期计费 | 租期不足1個週期的，按1個週期計費 | If the lease term is less than 1 billing period, it is charged as 1 full period. | Jika masa sewa kurang dari 1 periode, dihitung sebagai 1 periode penuh. | หากระยะเวลาเช่าน้อยกว่า 1 รอบการคิดค่าใช้จ่าย จะคิดเป็น 1 รอบเต็ม |
| 取消订单弹窗正文 | 确定取消该订单？取消后不可恢复 | 取消此订单？取消后不可恢复。 | 取消此訂單？取消後無法復原。 | Cancel this order? This cannot be undone. | Batalkan pesanan ini? Tindakan ini tidak dapat diurungkan. | ยกเลิกคำสั่งซื้อนี้หรือไม่? ไม่สามารถย้อนกลับได้ |
| 取消续租弹窗正文 | 确定取消该续租？取消后不可恢复 | 取消本次续租？取消后不可恢复。 | 取消本次續租？取消後無法復原。 | Cancel this renewal? This cannot be undone. | Batalkan perpanjangan ini? Tindakan ini tidak dapat diurungkan. | ยกเลิกการต่ออายุนี้หรือไม่? ไม่สามารถย้อนกลับได้ |
| 退出登录弹窗正文 | 确定要退出当前账号吗？退出后需重新登录。 | 退出后需重新登录。 | 登出後須重新登入。 | You’ll need to sign in again. | Anda perlu masuk kembali. | คุณจะต้องเข้าสู่ระบบอีกครั้ง |
| 绑定车辆弹窗正文 | 确认将该车辆绑定到你的账号？ | 将此车辆绑定到你的账号？ | 將此車輛綁定到你的帳號？ | Bind this motor to your account? | Hubungkan motor ini ke akun Anda? | ผูกมอเตอร์นี้กับบัญชีของคุณหรือไม่? |
| 绑定电池弹窗正文 | 确认将该电池绑定到你的账号？ | 将此电池绑定到你的账号？ | 將此電池綁定到你的帳號？ | Bind this battery to your account? | Hubungkan baterai ini ke akun Anda? | ผูกแบตเตอรี่นี้กับบัญชีของคุณหรือไม่? |
| 解绑车辆弹窗正文 | 解绑后该车辆将从你的账号下移除，相关智能服务将一并失效 | 此车辆将从你的账号移除，相关智能服务将停用。 | 此車輛將從你的帳號移除，相關智能服務將停用。 | This motor will be removed from your account and its smart services will be disabled. | Motor ini akan dihapus dari akun Anda dan layanan pintarnya akan dinonaktifkan. | รถคันนี้จะถูกนำออกจากบัญชีของคุณและบริการอัจฉริยะจะถูกปิด |
| 解绑电池弹窗正文 | 解绑后该电池将从你的账号下移除 | 此电池将从你的账号移除。 | 此電池將從你的帳號移除。 | This battery will be removed from your account. | Baterai ini akan dihapus dari akun Anda. | แบตเตอรี่นี้จะถูกนำออกจากบัญชีของคุณ |
| 删除资料弹窗正文 | 确定删除这份资料吗？ | 删除这份资料？ | 刪除這份資料？ | Delete this document? | Hapus dokumen ini? | ลบเอกสารนี้หรือไม่? |
| 删除用车人弹窗正文 | 确定要删除该用车人吗？删除后不可恢复 | 删除此用车人？删除后不可恢复。 | 刪除此用車人？刪除後無法復原。 | Delete this renter? This cannot be undone. | Hapus penyewa ini? Tindakan ini tidak dapat diurungkan. | ลบผู้เช่านี้หรือไม่? ไม่สามารถย้อนกลับได้ |
| 注销账号入口／确认标题 | 注销账号 | 注销账号 | 註銷帳號 | Delete Account | Hapus Akun | ลบบัญชี |
| 注销账号确认正文 | 确定要注销当前账号吗？注销后所有数据将被清除，且无法恢复。 | 注销后，所有账号数据将被永久删除，无法恢复。 | 註銷後，所有帳號資料將被永久刪除，無法復原。 | All your account data will be permanently deleted. This cannot be undone. | Semua data akun Anda akan dihapus permanen dan tidak dapat dipulihkan. | ข้อมูลบัญชีทั้งหมดจะถูกลบถาวรและไม่สามารถกู้คืนได้ |
| 注销账号结果提示 | 账号已注销 | 账号已注销 | 帳號已註銷 | Account deleted | Akun dihapus | ลบบัญชีแล้ว |
| 登录页验证码按钮 | 获取验证码 | 获取验证码 | 獲取驗證碼 | Get Code | Minta Kode | รับรหัส |
| 登录页注册按钮 | 注册账号 | 注册账号 | 註冊帳號 | Register | Daftar | ลงทะเบียน |
| 语言设置入口 | 切换语言 | 切换语言 | 語言 | Language | Bahasa | ภาษา |
| 订单取消时间标签 | 取消时间 | 取消时间 | 取消時間 | Cancelled Time | Waktu Pembatalan | เวลายกเลิก |
| 订单完成时间标签 | 完成时间 | 完成时间 | 完成時間 | Completed Time | Waktu Selesai | เวลาเสร็จสิ้น |
| 添加资料类型标签 | 文本资料 | 文本资料 | 文本資料 | Text Details | Data Teks | ข้อมูลข้อความ |
| 反馈类型标签 | 问题反馈 | 问题反馈 | 問題反饋 | Issue | Masalah | แจ้งปัญหา |
| 反馈类型标签 | 优化意见 | 优化意见 | 優化意見 | Improvement | Saran perbaikan | ข้อเสนอแนะปรับปรุง |
| 反馈页提交按钮 | 提交反馈 | 提交反馈 | 提交反饋 | Submit | Kirim | ส่ง |
| 反馈记录入口及标题 | 反馈记录 | 反馈记录 | 反饋記錄 | Feedback history | Riwayat Masukan | ประวัติข้อเสนอแนะ |
| 反馈记录卡片时间标签 | 反馈时间 | 反馈时间 | 反饋時間 | Submitted Time | Waktu dikirim | เวลาส่ง |
| 反馈记录卡片状态标签 | 处理状态 | 处理状态 | 處理狀態 | Status | Status | สถานะการดำเนินการ |
| 反馈记录卡片时间标签 | 处理时间 | 处理时间 | 處理時間 | Handled Time | Waktu diproses | เวลาดำเนินการ |
| 反馈记录卡片回复标签 | 回复内容 | 回复内容 | 回覆內容 | Reply | Balasan | คำตอบ |
| 订单规则页签 | 租赁须知 | 租赁须知 | 租賃須知 | Rental Info | Ketentuan Sewa | ข้อควรรู้การเช่า |
| 订单规则页签 | 计费规则 | 计费规则 | 計費規則 | Billing | Biaya | การคิดค่าเช่า |
| 订单规则页签 | 续租规则 | 续租规则 | 續租規則 | Renewal | Perpanjangan | การต่ออายุ |
| 订单规则页签 | 取消规则 | 取消规则 | 取消規則 | Cancellation | Pembatalan | การยกเลิก |
| 订单规则页签 | 逾期规则 | 逾期规则 | 逾期規則 | Overdue | Keterlambatan | การเกินกำหนด |
| 门店信息标签 | 门店信息 | 门店信息 | 門店資訊 | Store Info | Info Toko | ข้อมูลร้านค้า |

## 商户端

| 展示场景 | 调整前中文 | 最终中文 | 繁体中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|---|
| 寻车按钮 | 寻车 | 寻车 | 尋車 | Ring | Bunyikan | ส่งเสียง |
| 寻车中提示 | 寻车中… | 寻车中... | 尋車中... | Ringing... | Membunyikan... | กำลังส่งเสียง... |
| 寻车指令提示（用户端） | 鸣笛寻车指令已发送 | 寻车指令已发送 | 尋車指令已發送 | Ring command sent | Perintah bunyikan terkirim | ส่งคำสั่งส่งเสียงแล้ว |
| 寻车指令提示（商户端） | 寻车指令已发送 | 寻车指令已发送 | 尋車指令已發送 | Ring command sent | Perintah bunyikan telah dikirim | ส่งคำสั่งส่งเสียงแล้ว |
| 告警页一键寻车按钮 | 一键寻车 | 寻车 | 尋車 | Ring | Bunyikan | ส่งเสียง |
| 告警页寻车按钮副标题 | 发送闪烁鸣笛指令 | 发送寻车指令 | 發送尋車指令 | Send ring command | Kirim perintah bunyikan | ส่งคำสั่งส่งเสียง |
| 自动续租设置行数字前文案 | 到期前 | 到期前 | 到期前 | Auto-renew | Perpanjang otomatis | ต่ออายุอัตโนมัติ |
| 自动续租设置行数字后文案 | 分钟自动续租 | 分钟自动续租 | 分鐘自動續租 | minutes before expiry | menit sebelum jatuh tempo | นาทีก่อนครบกำหนด |
| 自动续租设置行数字后文案 | 天自动续租 | 天自动续租 | 天自動續租 | days before expiry | hari sebelum jatuh tempo | วันก่อนครบกำหนด |
| 长按启动按钮 | 长按开锁 | 长按启动 | 長按啟動 | Long Press to Start | Nyalakan (tahan) | เปิดรถ (กดค้าง) |
| 长按关闭按钮 | 长按关锁 | 长按关闭 | 長按關閉 | Long Press to Stop | Matikan (tahan) | ปิดรถ (กดค้าง) |
| 锁车按钮 | 锁电机 | 锁定 | 鎖定 | Lock | Kunci | ล็อก |
| 解锁按钮 | 解锁电机 | 解锁 | 解鎖 | Unlock | Buka Kunci | ปลดล็อก |
| 锁车确认弹窗标题 | 锁电机 | 确认锁车 | 確認鎖車 | Confirm Lock | Konfirmasi Kunci | ยืนยันล็อก |
| 解锁确认弹窗标题 | 解锁电机 | 确认解锁 | 確認解鎖 | Confirm Unlock | Konfirmasi Buka Kunci | ยืนยันปลดล็อก |
| 设防按钮 | 设防 | 设防 | 設防 | Arm | Aktifkan alarm | เปิดกันขโมย |
| 解除设防按钮 | 解除设防 | 解除设防 | 解除設防 | Disarm | Matikan alarm | ปิดกันขโมย |
| 锁车确认弹窗正文 | 电机锁定后车辆将无法骑行 | 锁车后，后轮电机将锁止，车辆无法骑行。 | 鎖車後，後輪電機將鎖止，車輛無法騎行。 | The rear-wheel motor will be locked and the motor cannot be ridden. | Motor roda belakang akan dikunci sehingga motor tidak dapat dikendarai. | เมื่อล็อกรถ มอเตอร์ล้อหลังจะถูกล็อกและไม่สามารถขี่รถได้ |
| 解锁确认弹窗正文 | 电机解锁后车辆将恢复骑行 | 解锁后，后轮电机将解除锁止，车辆可恢复骑行。 | 解鎖後，後輪電機將解除鎖止，車輛可恢復騎行。 | The rear-wheel motor will be unlocked and the motor can be ridden again. | Kunci motor roda belakang akan dilepas sehingga motor dapat dikendarai kembali. | เมื่อปลดล็อกมอเตอร์ล้อหลัง จะกลับมาขี่รถได้ |
| 锁车成功提示 | 锁电机成功 | 锁车成功 | 鎖車成功 | Locked | Berhasil dikunci | ล็อกสำเร็จ |
| 解锁成功提示 | 解锁电机成功 | 解锁成功 | 解鎖成功 | Unlocked | Berhasil dibuka kuncinya | ปลดล็อกสำเร็จ |
| 设防成功提示 | 设防成功 | 设防成功 | 設防成功 | Armed | Alarm aktif | เปิดกันขโมยแล้ว |
| 解除设防成功提示 | 解除设防成功 | 解除设防成功 | 解除設防成功 | Disarmed | Alarm nonaktif | ปิดกันขโมยแล้ว |
| 退款结果提示 | 退款成功 | 退款成功 | 退款成功 | Refund successful | Pengembalian Dana Berhasil | คืนเงินสำเร็จ |
| 退款失败提示 | 退款失败 | 退款失败 | 退款失敗 | Refund failed | Pengembalian Dana Gagal | คืนเงินไม่สำเร็จ |
| 登录成功提示 | 登录成功 | 登录成功 | 登入成功 | Logged in | Berhasil masuk | เข้าสู่ระบบสำเร็จ |
| 绑定邮箱 | 绑定邮箱 | 绑定邮箱 | 綁定電郵 | Link Email | Hubungkan Email | ผูกอีเมล |
| 绑定手机号 | 绑定手机号 | 绑定手机号 | 綁定手機號 | Link Phone | Tautkan Ponsel | ผูกโทรศัพท์ |
| 修改密码 | 修改密码 | 修改密码 | 修改密碼 | Change Password | Ubah Sandi | เปลี่ยนรหัส |
| 费用明细 | 费用明细 | 费用明细 | 費用明細 | Fees | Biaya | ค่าธรรมเนียม |
| 密码管理 | 密码管理 | 密码管理 | 密碼管理 | Password | Kata Sandi | รหัสผ่าน |
| 个人信息 | 个人信息 | 个人信息 | 個人資訊 | Personal Info | Info Diri | ข้อมูลส่วนตัว |
| 通用设置 | 通用设置 | 通用设置 | 通用設定 | General | Umum | ทั่วไป |
| 当前版本 | 当前版本 | 当前版本 | 當前版本 | Version | Versi | เวอร์ชัน |
| 编辑 | 编辑 | 编辑 | 編輯 | Edit | Sunting | แก้ไข |
| 时间单位：天 | 天 | 天 | 天 | Days | Hari | วัน |
| 时间单位：小时 | 小时 | 小时 | 小時 | Hours | Jam | ชั่วโมง |
| 支付中状态 | 支付中 | 支付中 | 付款中 | Paying | Sedang Membayar | กำลังชำระเงิน |
| 待支付状态 | 待支付 | 待支付 | 待付款 | To Pay | Belum Dibayar | รอชำระ |
| 租期期数 | 第 {k}/{n} 期 | 第{k}/{n}期 | 第{k}/{n}期 | Period {k}/{n} | Periode {k}/{n} | งวดที่ {k}/{n} |
| 以租代购 | 以租代购 | 以租代购 | 以租代購 | Rent to own | Sewa beli | เช่าซื้อ |
| 期单位 | 期 | 期 | 期 | period(s) | periode | งวด |
| 取消订单弹窗正文 | 确定取消该订单？取消后不可恢复 | 取消此订单？取消后不可恢复。 | 取消此訂單？取消後無法復原。 | Cancel this order? This cannot be undone. | Batalkan pesanan ini? Tindakan ini tidak dapat diurungkan. | ยกเลิกคำสั่งซื้อนี้หรือไม่? ไม่สามารถย้อนกลับได้ |
| 退出登录弹窗正文 | 确定要退出当前账号吗？退出后需重新登录。 | 退出后需重新登录。 | 登出後須重新登入。 | You’ll need to sign in again. | Anda perlu masuk kembali. | คุณจะต้องเข้าสู่ระบบอีกครั้ง |
| 登录页验证码按钮 | 获取验证码 | 获取验证码 | 獲取驗證碼 | Get Code | Minta Kode | รับรหัส |
| 登录页注册按钮 | 注册账号 | 注册账号 | 註冊帳號 | Register | Daftar | ลงทะเบียน |
| 语言设置入口 | 切换语言 | 切换语言 | 語言 | Language | Bahasa | ภาษา |
| 订单取消时间标签 | 取消时间 | 取消时间 | 取消時間 | Cancelled Time | Waktu Pembatalan | เวลายกเลิก |
| 订单完成时间标签 | 完成时间 | 完成时间 | 完成時間 | Completed Time | Waktu Selesai | เวลาเสร็จสิ้น |
| 添加资料类型标签 | 文本资料 | 文本资料 | 文本資料 | Text Details | Data Teks | ข้อมูลข้อความ |

## 2026-12-01 入口短名 / 页标题完整（用户端 + 商户端）

**规则**：入口（宫格、菜单，展示宽度有限）用短名；点进去的列表页 / 功能页标题保留完整名。两者拆成不同文案键，互不影响，后续改入口不会动到标题。

**订单类同样适用**：入口「租赁 / 以租代购 / 充值」，列表标题「租赁订单 / 以租代购订单 / 充值订单」。

**新增键（五语同步，已执行 node scripts/i18n_bundle.mjs）**：
user.orders.leaseOrdersEntry、user.orders.rtoOrdersEntry、common.label.rechargeEntry、merchant.profile.menuUserEntry、merchant.profile.menuModelEntry、merchant.profile.menuBattEntry、merchant.profile.menuAccountEntry、merchant.profile.menuPositionEntry。

| 展示场景 | 调整前中文 | 最终中文 | 繁体中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|---|
| 用户端 · 我的订单宫格「租赁」 | 租赁订单 | 租赁 | 租賃 | Rental | Sewa | เช่า |
| 用户端 · 我的订单宫格「以租代购」 | 以租代购订单 | 以租代购 | 以租代購 | Rent to Own | Sewa Beli | เช่าซื้อ |
| 用户端 · 我的订单宫格「充值」 | 充值订单 | 充值 | 增值 | Top-up | Isi Ulang | เติมเงิน |
| 用户端 · 租赁列表页标题 | 租赁订单 | 租赁订单（不变，解耦为标题键） | 租賃訂單 | Rental Orders | Pesanan Sewa | รายการเช่า |
| 用户端 · 以租代购列表页标题 | 以租代购订单 | 以租代购订单（不变） | 以租代購訂單 | Rent-to-Own Orders | Pesanan Sewa Beli | รายการเช่าซื้อ |
| 用户端 · 充值列表页标题 | 充值订单 | 充值订单（不变） | 增值訂單 | Top-up Orders | Pesanan Isi Ulang | รายการเติมเงิน |
| 商户端 · 订单管理入口「租赁」 | 租赁订单 | 租赁 | 租賃 | Rental | Sewa | เช่า |
| 商户端 · 订单管理入口「以租代购」 | 以租代购订单 | 以租代购 | 以租代購 | Rent to Own | Sewa Beli | เช่าซื้อ |
| 商户端 · 订单管理入口「充值」 | 充值订单 | 充值 | 增值 | Top-up | Isi Ulang | เติมเงิน |
| 商户端 · 租赁列表页标题 | 租赁订单 | 租赁订单（不变） | 租賃訂單 | Rental Orders | Pesanan Sewa | รายการเช่า |
| 商户端 · 菜单入口「用户」 | 用户管理 | 用户 | 用戶 | User | Pengguna | ผู้ใช้ |
| 商户端 · 菜单入口「账号」 | 账号管理 | 账号 | 賬號 | Account | Akun | บัญชี |
| 商户端 · 菜单入口「职位」 | 职位管理 | 职位 | 職位 | Position | Jabatan | ตำแหน่ง |
| 商户端 · 菜单入口「车型」 | 车型管理 | 车型 | 車型 | Motor Model | Model Motor | รุ่นมอเตอร์ |
| 商户端 · 菜单入口「电池型号」 | 电池型号管理 | 电池型号 | 電池型號 | Battery Model | Model Baterai | รุ่นแบตเตอรี่ |
| 商户端 · 页标题「用户管理」 | 用户管理 | 用户管理（不变，解耦为标题键） | 用戶管理 | User Management | Manajemen Pengguna | การจัดการผู้ใช้ |
| 商户端 · 页标题「账号管理」 | 账号管理 | 账号管理（不变） | 帳號管理 | Account Management | Manajemen Akun | การจัดการบัญชี |
| 商户端 · 页标题「职位管理」 | 职位管理 | 职位管理（不变） | 職位管理 | Position Management | Manajemen Posisi | การจัดการตำแหน่ง |
| 商户端 · 页标题「车型管理」 | 车型管理 | 车型管理（不变） | 車型管理 | Motor Model Management | Manajemen Model Motor | การจัดการรุ่นมอเตอร์ |
| 商户端 · 页标题「电池型号管理」 | 电池型号管理 | 电池型号管理（不变） | 電池型號管理 | Battery Model Management | Manajemen Model Baterai | การจัดการรุ่นแบตเตอรี่ |

**命名规范**：见 locales/label-naming-spec.md（v0.4），核心为「入口可省略、标题必须完整」；L1 模块名（订单管理 / 型号管理 / 设备管理）与详情页「详情」保留。

## 2026-12-01 术语统一：车 → Motor（en / id / th）

**背景**：两端统一把「车」的口语词换成 Motor 语义（当地把电动车 / 踏板车称作 motor）。

| 概念 | zh-CN | zh-HK | en | id | th |
|---|---|---|---|---|---|
| 车 / 车辆 | 车辆 | 車輛 | **Motor** | **Motor** | **มอเตอร์** |
| 车型 | 车型 | 車型 | **Motor Model** | **Model Motor** | **รุ่นมอเตอร์** |
| 车辆租赁（商品类型） | 车辆租赁 | 車輛租賃 | **Motor Rental** | **Sewa Motor** | **เช่ามอเตอร์** |
| 车型管理（页标题） | 车型管理 | 車型管理 | **Motor Model Management** | **Manajemen Model Motor** | **การจัดการรุ่นมอเตอร์** |

**替换范围**：只改文案值，不改键名；两端同步。
- en：Vehicle / vehicle / Vehicles / vehicles → Motor / motor / Motors / motors（111 条）
- id：Kendaraan / kendaraan → Motor / motor（109 条）
- th：ยานพาหนะ → มอเตอร์、รุ่นรถ → รุ่นมอเตอร์（96 条）

**保留未改**：泰语中作为固定搭配的「รถ」（คืนรถ 还车、ล็อกรถ 锁车、มีรถให้เช่า 有车可租、ที่จอดรถ 停车位）属口语惯用表达，逐词替换会变成病句，故保持原样；不影响术语层的一致性。


## 2026-12-21 车辆/电池管理与「我的爱车」改版新增词条

**规则**：五语同步（zh-CN 为权威源），已执行 `node scripts/i18n_bundle.mjs`；变量占位符保留 `{n}`、`{unit}` 等结构。

### 用户端（rent-user）

| 展示场景 | key | 最终中文 | 繁体中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|---|
| 用户端 · 我的爱车 tab「实时状态」 | `user.vehicles.tabLive` | 实时状态 | 實時狀態 | Real-time Status | Status Real-time | สถานะเรียลไทม์ |
| 用户端 · 我的爱车 tab「车辆信息」 | `user.vehicles.tabInfo` | 车辆信息 | 車輛資訊 | Motor Info | Informasi Motor | ข้อมูลมอเตอร์ |
| 用户端 · 实时状态指标「主电量」 | `user.vehicles.batteryMainLevel` | 主电量 | 主電量 | Main Battery | Baterai Utama | แบตเตอรี่หลัก |
| 用户端 · 实时状态指标「副电量」 | `user.vehicles.batterySubLevel` | 副电量 | 副電量 | Sub Battery | Baterai Cadangan | แบตเตอรี่สำรอง |
| 用户端 · 租用中订单卡「租期剩余」 | `user.vehicles.rentRemaining` | 租期剩余 | 租期剩餘 | Rent Remaining | Sisa Sewa | เวลาเช่าคงเหลือ |
| 用户端 · 租用中订单卡「到期」 | `user.vehicles.orderDue` | 到期 | 到期 | Due | Jatuh Tempo | ครบกำหนด |
| 用户端 · 租用中订单卡详情按钮 | `user.vehicles.orderDetailBtn` | 详情 | 詳情 | Details | Detail | รายละเอียด |
| 用户端 · 车辆在线状态 | `user.vehicles.online` | 在线 | 在線 | Online | Online | ออนไลน์ |
| 用户端 · 车辆离线状态 | `user.vehicles.offline` | 离线 | 離線 | Offline | Offline | ออฟไลน์ |
| 用户端 · 地图 FAB「用户定位」提示 | `user.vehicles.locateUser` | 用户定位 | 用戶定位 | User Location | Lokasi Pengguna | ตำแหน่งผู้ใช้ |
| 用户端 · 地图 FAB「车辆定位」提示 | `user.vehicles.locateVehicle` | 车辆定位 | 車輛定位 | Motor Location | Lokasi Motor | ตำแหน่งมอเตอร์ |
| 用户端 · 车辆信息「中控编号」 | `merchant.vehicles.controller` | 中控编号 | 中控編號 | IMEI | IMEI | IMEI |
| 用户端 · 车辆信息「颜色」 | `merchant.vehicles.color` | 颜色 | 顏色 | Color | Warna | สี |
| 用户端 · 车辆信息「电机编号」 | `merchant.vehicles.motorNo` | 电机编号 | 電機編號 | Motor No. | Nomor Motor | หมายเลขมอเตอร์ |

### 商户端（rent-merchant）

| 展示场景 | key | 最终中文 | 繁体中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|---|
| 商户端 · 用户信息卡「解绑」 | `common.action.unbind` | 解绑 | 解綁 | Unbind | Lepas | ยกเลิกการผูก |
| 商户端 · 车辆/电池运营状态「已买断」 | `merchant.vehicles.statusBuyout` | 已买断 | 已買斷 | Bought out | Sudah dibeli | ซื้อขาดแล้ว |
| 商户端 · 车辆表单「颜色」 | `merchant.vehicles.color` | 颜色 | 顏色 | Color | Warna | สี |
| 商户端 · 颜色输入占位 | `merchant.vehicles.colorPlaceholder` | 请输入颜色 | 請輸入顏色 | Enter color | Masukkan warna | กรุณากรอกสี |
| 商户端 · 车辆表单「电机编号」 | `merchant.vehicles.motorNo` | 电机编号 | 電機編號 | Motor No. | Nomor Motor | หมายเลขมอเตอร์ |
| 商户端 · 电机编号输入占位 | `merchant.vehicles.motorNoPlaceholder` | 请输入电机编号 | 請輸入電機編號 | Enter motor No. | Masukkan nomor motor | กรุณากรอกหมายเลขมอเตอร์ |
| 商户端 · 删除车辆确认标题 | `merchant.vehicles.deleteVehicleTitle` | 删除车辆 | 刪除車輛 | Delete Motor | Hapus Motor | ลบมอเตอร์ |
| 商户端 · 删除车辆确认正文 | `merchant.vehicles.deleteVehicleDesc` | 确定要删除该车辆吗？ | 確定要刪除該車輛嗎？ | Are you sure you want to delete this motor? | Yakin ingin menghapus motor ini? | ยืนยันต้องการลบมอเตอร์นี้หรือไม่? |
| 商户端 · 车辆详情 tab「实时状态」 | `merchant.vehicles.tabLive` | 实时状态 | 實時狀態 | Real-time Status | Status Real-time | สถานะเรียลไทม์ |
| 商户端 · 车辆详情 tab「车辆信息」 | `merchant.vehicles.tabInfo` | 车辆信息 | 車輛資訊 | Motor Info | Informasi Motor | ข้อมูลมอเตอร์ |
| 商户端 · 实时状态指标「主电量」 | `merchant.vehicles.batteryMainLevel` | 主电量 | 主電量 | Main Battery | Baterai Utama | แบตเตอรี่หลัก |
| 商户端 · 实时状态指标「副电量」 | `merchant.vehicles.batterySubLevel` | 副电量 | 副電量 | Sub Battery | Baterai Cadangan | แบตเตอรี่สำรอง |
| 商户端 · 地图 FAB「用户定位」提示 | `merchant.vehicles.locateUser` | 用户定位 | 用戶定位 | User Location | Lokasi Pengguna | ตำแหน่งผู้ใช้ |
| 商户端 · 地图 FAB「车辆定位」提示 | `merchant.vehicles.locateVehicle` | 车辆定位 | 車輛定位 | Motor Location | Lokasi Motor | ตำแหน่งมอเตอร์ |
| 商户端 · 地址行「导航」按钮 | `merchant.vehicles.nav` | 导航 | 導航 | Navigate | Navigasi | นำทาง |
| 商户端 · 导航弹层「高德地图」 | `merchant.vehicles.mapAmap` | 高德地图 | 高德地圖 | Amap | Amap | Amap |
| 商户端 · 导航弹层「百度地图」 | `merchant.vehicles.mapBaidu` | 百度地图 | 百度地圖 | Baidu Maps | Baidu Maps | Baidu Maps |
| 商户端 · 导航弹层「谷歌地图」 | `merchant.vehicles.mapGoogle` | 谷歌地图 | 谷歌地圖 | Google Maps | Google Maps | Google Maps |
| 商户端 · 租用中订单卡「租期剩余」 | `merchant.vehicles.rentRemaining` | 租期剩余 | 租期剩餘 | Rent Remaining | Sisa Sewa | เวลาเช่าคงเหลือ |
| 商户端 · 租用中订单卡「到期」 | `merchant.vehicles.orderDue` | 到期 | 到期 | Due | Jatuh Tempo | ครบกำหนด |
| 商户端 · 租用中订单卡详情按钮 | `merchant.vehicles.viewOrder` | 详情 | 詳情 | Details | Detail | รายละเอียด |
| 商户端 · 电机锁操作「锁定」按钮 | `merchant.vehicles.motorLockBtn` | 锁定 | 鎖定 | Lock | Kunci | ล็อก |
| 商户端 · 临时解锁弹窗标题 | `merchant.vehicles.tempUnlockTitle` | 临时解锁 | 臨時解鎖 | Temporary Unlock | Buka Kunci Sementara | ปลดล็อกชั่วคราว |
| 商户端 · 临时解锁「解锁时长」 | `merchant.vehicles.unlockDuration` | 解锁时长 | 解鎖時長 | Unlock Duration | Durasi Buka Kunci | ระยะเวลาปลดล็อก |
| 商户端 · 临时解锁时长输入占位 | `merchant.vehicles.unlockDurationPlaceholder` | 请输入时长 | 請輸入時長 | Enter duration | Masukkan durasi | กรุณากรอกระยะเวลา |
| 商户端 · 临时解锁时长校验提示 | `merchant.vehicles.unlockDurationInvalid` | 请输入大于等于 1 的整数 | 請輸入大於等於 1 的整數 | Enter an integer greater than or equal to 1 | Masukkan bilangan bulat lebih dari atau sama dengan 1 | กรุณากรอกจำนวนเต็มตั้งแต่ 1 ขึ้นไป |
| 商户端 · 临时解锁成功提示 | `merchant.vehicles.tempUnlocked` | 已临时解锁 {n} {unit} | 已臨時解鎖 {n} {unit} | Temporarily unlocked for {n} {unit} | Dibuka sementara selama {n} {unit} | ปลดล็อกชั่วคราวแล้ว {n} {unit} |
| 商户端 · 删除电池确认标题 | `merchant.battery.deleteBatteryTitle` | 删除电池 | 刪除電池 | Delete Battery | Hapus Baterai | ลบแบตเตอรี่ |
| 商户端 · 删除电池确认正文 | `merchant.battery.deleteBatteryDesc` | 确定要删除该电池吗？ | 確定要刪除該電池嗎？ | Are you sure you want to delete this battery? | Yakin ingin menghapus baterai ini? | ยืนยันต้องการลบแบตเตอรี่นี้หรือไม่? |

### 既有词条调整（中文或译文变更）

| 端 / key | 调整说明 | 最终中文 | 英语 | 印尼语 | 泰语 |
|---|---|---|---|---|---|
| 用户端 `user.vehicles.motorStatus` | 电机状态 → 电机锁状态 | 电机锁状态 | Motor lock status | Status kunci motor | สถานะล็อกมอเตอร์ |
| 商户端 `merchant.vehicles.motorStatus` | 电机状态 → 电机锁状态 | 电机锁状态 | Motor lock status | Status kunci motor | สถานะล็อกมอเตอร์ |
| 商户端 `merchant.vehicles.batteryMotorStatus` | 电机状态 → 电机锁状态 | 电机锁状态 | Motor lock status | Status kunci motor | สถานะล็อกมอเตอร์ |
| 商户端 `merchant.vehicles.batteryLockMotor` | 操作按钮文案不变（锁车），另见 `motorLockBtn` 锁定 | 锁车 | Lock | Kunci | ล็อก |
| 用户端 `user.orders.rtoOverdueRules.2` | 仅译文：vehicle/kendaraan/ยานพาหนะ → Motor/motor/มอเตอร์ | 逾期后车辆可能被远程锁定，请尽快支付 | After overdue, the motor may be remotely locked. Please pay as soon as possible. | Setelah terlambat, motor dapat dikunci dari jarak jauh. Segera lakukan pembayaran. | เมื่อเกินกำหนด มอเตอร์อาจถูกล็อคจากระยะไกล กรุณาชำระโดยเร็ว |
| 用户端 `user.orders.rtoOverdueRules.3` | 仅译文：vehicle/kendaraan/ยานพาหนะ → Motor/motor/มอเตอร์ | 逾期账期全部支付后，车辆自动解锁 | After all overdue installments are paid, the motor is automatically unlocked. | Setelah semua angsuran terlambat dibayar, motor otomatis dibuka. | เมื่อชำระงวดที่เกินกำหนดครบแล้ว มอเตอร์จะปลดล็อคอัตโนมัติ |
| 用户端 `user.orders.rtoOverdueReminder` | 仅译文：vehicle/kendaraan/ยานพาหนะ → Motor/motor/มอเตอร์ | 当前存在逾期账期，请尽快还款，逾期可能影响车辆使用 | Some installments are overdue. Please repay as soon as possible; overdue payments may affect motor use. | Ada angsuran yang terlambat. Segera lakukan pembayaran; keterlambatan dapat memengaruhi penggunaan motor. | มีงวดที่เกินกำหนด กรุณาชำระโดยเร็ว การเกินกำหนดอาจส่งผลต่อการใช้งานมอเตอร์ |
| 用户端 `user.charge.basicInfo` | 仅英文：Basic Information → Basic Info | 基础信息 | Basic Info | Info Dasar | ข้อมูลพื้นฐาน |
| 商户端 `merchant.chargingOrder.basicInfo` | 仅英文：Basic Information → Basic Info | 基础信息 | Basic Info | Info Dasar | ข้อมูลพื้นฐาน |
| 商户端 `merchant.profile.basicInfo` | 仅英文：Basic Information → Basic Info | 基础信息 | Basic Info | Info Dasar | ข้อมูลพื้นฐาน |

**说明**：本次同时对租车双端遗漏的 9 条 `Vehicle / Kendaraan / ยานพาหนะ` 文案完成 Motor 化替换，并将英文 `Information` 统一缩短为 `Info`；替换仅改值不改键，空行/缩进格式保持不变。
