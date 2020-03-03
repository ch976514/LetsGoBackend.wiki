## 會員
 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
註冊|120.114.134.100/register|GET|nkname,realname,account<br />,password,email<br />phone,birthday|true(註冊成功)<br />false(已被使用)

 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
登入|120.114.134.100/loginmember|GET|account,password|success:true(登入成功)<br />success:false(輸入錯誤)

 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
登出|120.114.134.100/loginmember|GET|logout|logout:true(登出成功)<br />logout:false(登出有誤)

 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
簽到積分+1|120.114.134.100<br />/login_sys/memberstate.php|_GET|mid|parameter:true(參數有傳成功),false(參數沒傳)<br /><br />check:true(簽到成功),false(10分鐘內已簽到)<br /><br />account:會員的帳號<br /><br />score:現在積分<br /><br />now:現在時間date('Y-m-d H:i:s',(time()+7*3600))<br /><br />lastCheckin:上次簽到時間<br /><br />Checkin_time:簽到時間

 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
照片上傳|120.114.134.100<br />/photo/photoupload.php|POST| image=?(文件名字)<br />account=?(會員帳號)|parameter:true(參數都有收到),false(參數有少)<br /><br />fileLtrue(檔案上傳成功),false(檔案上傳錯誤)<br /><br />sussess:true(上傳成功)，false(上傳失敗)<br /><br />newdir:true(已新建帳戶相簿資料夾並上傳成功)false(失敗)<br /><br />account:目前的帳號<br /><br />time:(現在時間)<br />date("Y-m-d H:i:s",(time()+7*3600))<br /><br />
