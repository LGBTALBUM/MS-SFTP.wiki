# 安全性與疑難排解

## SSH 連線提前關閉

若顯示「The connection to the remote server was closed before a valid SSH identification string was received」，先確認主機、埠、Proxy 及服務端是否確實提供 SSH。伺服器未送出 SSH 識別字串時無法取得 Host Key 指紋。請查服務端及防火牆日誌。

## 指紋不一致

已儲存的 SSH 指紋變更會阻止連線。請先向管理員確認是否更換主機金鑰，並透過可信管道核對新指紋。雙端點需分別驗證。

## WebDAV 傳輸中斷

查看狀態紀錄中的階段、位元組數與底層例外。檢查 WebDAV 服務及反向代理的 request body、upstream、閒置逾時與空間限制。結果不明的 PUT 不會自動重送，請檢查遠端暫存後再重試。

## 下載與檔名

Windows 下載目的地需支援 Zone.Identifier 命名資料流。無法寫入來源標記時程式會停止提交。含不可見格式或方向控制字元的名稱會被拒絕。請選擇本機支援的磁碟並檢查檔名。

## SMB 與暫存

SMB 需要可確認的簽署或加密狀態。請由管理員檢查 Windows 與伺服器的 SMB 設定。暫存上限與最低磁碟保留空間可在本機設定檔調整，位置為 %LOCALAPPDATA%\MS-SFTP\transfer-limits.json。

中斷的 SFTP 續傳會保留 .part 與 .journal。若確定不再續傳，先停止相關傳輸，再成對清除。不要將 .part 當成完成檔案。

## 回報問題

開啟「狀態紀錄」複製相關時段的訊息，附上版本、協定及重現步驟。回報前請遮蔽帳號、主機名稱、路徑和其他私人資訊，切勿附上密碼或私鑰。
