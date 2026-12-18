# 開始使用

## 安裝

1. 到 Releases 下載符合系統架構的 Setup.exe。一般 Intel／AMD 64 位元 Windows 選 win-x64，32 位元選 win-x86，ARM Windows 選 win-arm64。
2. 可使用同頁 SHA256SUMS.txt 核對下載檔。安裝程式尚未簽章，Windows 可能顯示警告，請先確認來源。
3. 若缺少 Microsoft Edge WebView2 Runtime，安裝程式會提示安裝。一般使用不需 .NET SDK。

## 連線

1. 開啟 MS SFTP，選擇協定。
2. 填入 Host、Port、Username、Password。SFTP 預設 22，SMB 445，FTP／FTPS 21，HTTP 80，HTTPS 443。
3. SMB 需填共享名稱，WebDAV 可填根路徑，例如 /dav/。其他協定依伺服器配置填寫。
4. 按「連線」。首次 SFTP 連線會顯示主機金鑰指紋，請向管理員透過可信管道核對後決定是否儲存。
5. 點工具列開啟本機、遠端與傳輸狀態視窗。

勾選儲存登入資料會使用目前 Windows 使用者的 DPAPI 保護已儲存資料。共用電腦請留意帳號隔離。

SFTP 私鑰登入可在連線設定中選擇本機私鑰並輸入通行片語。詳細設定見 [進階設定](Advanced-Settings)。
