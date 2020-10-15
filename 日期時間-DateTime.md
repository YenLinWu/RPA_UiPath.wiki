* 當下日期時間( MM/dd/yyyy HH:mm:ss ) Current date time   
>> datetime_Now = `Now`  
>> datetime_Now = `Date.Now`  
>> datetime_Now = `Datetime.Now`  
    
* 當下日期時間格式化 Current date time in specific format  
>> 西元年 str_Year = `Now.ToString("yyyy")`  
>> 月 str_Month = `Now.ToString("MM")` 顯示兩位數字月份，例:09、10、12   
>> 月 str_Month = `Now.ToString("MMMM")` 顯示為英文月份，例:October、November     
>> 日 str_Date = `Now.ToString("dd")`   
  
* 自定義日期時間  
> e.g. 自訂 11/12/2020 10:23:20  
>> datetime_Var = `New Datetime( 2020, 11, 12, 10, 23, 20 )`  
