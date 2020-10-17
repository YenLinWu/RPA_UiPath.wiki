* 字串轉換成數值 String to Numeric  
>> dbl_Variable = `Convert.ToDouble( str_Variable )`  
>> int_Variable = `Convert.ToInt16( str_Variable )`  
>> int_Variable = `Convert.ToInt32( str_Variable )`  
>> int_Variable = `Convert.ToInt64( str_Variable )`   

* 千分符號數字 Number format with decimal separator      
1. 轉成帶千分符號的數字 e.g. 123456789 -> 123,456,789  
>> str_Number = `Convert.ToDecimal( int_Number ).ToString( "#,###" )`  
2. 移除千分符號 e.g. 123,456,789 -> 123456789  
>> int_Number = `Convert.ToInt32( str_Number.Replace(",","") )`  

* 布林值轉換成整數 Boolean to Integer
1. True 轉成 1   
>> int_True = `Convert.ToInt32( True )`    
2. False 轉成 0  
>> int_False = `Convert.ToInt32( False )`  
  
* 餘數 Remainder  
>> `Mod` 函數   
>> e.g. 10 Mod 3 = 1  
  
* 無條件捨去 Round down  
e.g. 11/3 的計算結果為 3  
>> dbl_Number = `Math.Floor( )`   

* 無條件進位 Round up  
e.g. 10/3 的計算結果為 4  
>> dbl_Number =  `Math.Ceiling( )`   
 