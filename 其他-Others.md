* 取得資料夾中所有的檔案路徑 Get a list of files from a Working Directory     
>> arr_AllFiles = `Directory.GetFiles( str_FolderPath )`  

* 產生一連續整數序列的列表 Generate a list of integer numbers within a specified range  
>> list_Sequence = `Enumerable.Range( int_StarNum, int_Count ).[Select]( Function(x) Convert.ToInt32(x) ).ToList`  
>>> e.g. 產生一個整數列表 list_Sequence 為 { 2, 3, 4, 5, 6 }  
>>> list_Sequence = `Enumerable.Range( 2, 5 ).[Select]( Function(x) Convert.ToInt32(x) ).ToList`
  


