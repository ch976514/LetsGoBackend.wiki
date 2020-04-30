  動作  | API路徑  | Method  | 傳入參數  | 傳回參數  
---|---|---|---|---
打卡紀錄上傳|http://120.114.134.100/Lets_Go/location/locationhistory.php|POST|account,address<br />lng,lat<br />title,textfile,FILE['image']|data(所有資料是否成功),account,address,lng,lat,title,textfile         historytime:date("Y-m-d H:i:s",(time()+7*3600)),image_error:[0]~[7]
   |   |   |   |   |#備註
   |   |   |   |   |[0]沒有錯誤發生，文件上傳成功<br />
   |   |   |   |   |[1]上傳的文件超過了 php.ini 中 upload_max_filesize 選項限制值<br />
   |   |   |   |   |[2]上傳文件的大小超過了 HTML 表單中 MAX_FILE_SIZE 選項指定的值<br />
   |   |   |   |   |[3]文件只有部分被上傳<br />
   |   |   |   |   |[4]没有文件被上傳<br />
   |   |   |   |   |[6]找不到臨時文件夾<br />
   |   |   |   |   |[7]文件寫入失敗
