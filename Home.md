## 會員
 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
註冊|120.114.134.100/register|GET|nkname,realname,account<br />,password,email<br />phone,birthday|true(註冊成功)<br />false(已被使用)

 動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
登入|120.114.134.100/loginmember|GET|account,password|success:true(登入成功)<br />success:false(輸入錯誤)
