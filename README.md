# WorkNote

好，那我們就把原本的 Updater.exe 從 Console 版改成 WinForms 版，
讓它在更新過程中彈出一個小視窗，顯示目前的更新進度與狀態訊息。

我會設計成：

標題：程式更新中...

內容：一個 Label 顯示目前流程訊息（例如「等待主程式關閉...」、「正在下載更新檔...」、「替換舊檔...」、「完成！」）

更新完成後自動啟動主程式並關閉視窗。

WinForms 版 Updater 範例
using System;
using System.IO;
using System.Net;
using System.Threading;
using System.Windows.Forms;

namespace Updater
{
    public partial class UpdateForm : Form
    {
        private string ftpUrl;
        private string username;
        private string password;
        private string localExePath;

        public UpdateForm(string[] args)
        {
            InitializeComponent();

            if (args.Length < 4)
            {
                MessageBox.Show("使用方法: Updater.exe <ftpUrl> <username> <password> <localExePath>");
                this.Close();
                return;
            }

            ftpUrl = args[0];
            username = args[1];
            password = args[2];
            localExePath = args[3];
        }

        private void UpdateForm_Load(object sender, EventArgs e)
        {
            // 啟動背景執行更新流程
            new Thread(() =>
            {
                try
                {
                    UpdateStatus("等待主程式關閉...");
                    Thread.Sleep(2000);

                    string tempFile = localExePath + ".tmp";

                    UpdateStatus("正在下載更新檔...");
                    DownloadFileFromFtp(ftpUrl, tempFile, username, password);

                    UpdateStatus("替換舊檔...");
                    if (File.Exists(localExePath))
                        File.Delete(localExePath);
                    File.Move(tempFile, localExePath);

                    UpdateStatus("更新完成，重新啟動主程式...");
                    Thread.Sleep(1000);

                    System.Diagnostics.Process.Start(localExePath);
                    this.Invoke(new Action(() => this.Close()));
                }
                catch (Exception ex)
                {
                    MessageBox.Show("更新失敗: " + ex.Message);
                }
            }).Start();
        }

        private void UpdateStatus(string message)
        {
            this.Invoke(new Action(() =>
            {
                lblStatus.Text = message;
            }));
        }

        private void DownloadFileFromFtp(string ftpUrl, string localPath, string username, string password)
        {
            FtpWebRequest request = (FtpWebRequest)WebRequest.Create(ftpUrl);
            request.Method = WebRequestMethods.Ftp.DownloadFile;
            request.Credentials = new NetworkCredential(username, password);

            using (FtpWebResponse response = (FtpWebResponse)request.GetResponse())
            using (Stream responseStream = response.GetResponseStream())
            using (FileStream fs = new FileStream(localPath, FileMode.Create))
            {
                byte[] buffer = new byte[4096];
                int bytesRead;
                while ((bytesRead = responseStream.Read(buffer, 0, buffer.Length)) > 0)
                {
                    fs.Write(buffer, 0, bytesRead);
                }
            }
        }
    }
}

對應的 Form 設計

這是一個簡單的表單：

名稱：UpdateForm

尺寸：300 x 120

控件：

Label → 名稱：lblStatus，初始文字："準備更新中..."，字體大小 10pt，置中對齊。

Program.cs 啟動：

using System;
using System.Windows.Forms;

namespace Updater
{
    static class Program
    {
        [STAThread]
        static void Main(string[] args)
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new UpdateForm(args));
        }
    }
}

執行方式
Updater.exe ftp://example.com/MyApp.exe myuser mypassword "C:\App\MyApp.exe"


執行後會彈出小視窗顯示：

等待主程式關閉...
正在下載更新檔...
替換舊檔...
更新完成，重新啟動主程式...


我可以幫你把這個 WinForms Updater.exe 做成
✔ 進度條版本
✔ 支援下載百分比顯示（FTP 下載進度）
這樣使用者就能看到完整進度，而不是只有文字訊息。

你要我直接幫你加上 FTP 下載百分比進度條 嗎？
這樣整個更新視窗會更完整。
