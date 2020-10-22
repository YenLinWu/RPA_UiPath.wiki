* 字串長度 Length of the String   
>> int_Length = `str_Variable.Length`  
  
* 擷取部份字串 Get substring from a String   
> (1) 透過 index 取得單一字串  
>> str_SubString = `str_String.Substring( start index, # letters )`  
>> e.g. "ABCDE"( 1 ) -> "B"    
>  
> (2) Substring() 函數  
>> str_SubString = `str_String.Substring( start index, # letters )`  
>> e.g. "ABCDE".`Substring`( 1, 2 ) -> "BC"   
>> e.g. "ABCDE".`Substring`( 1 ) -> "BCDE"  
>   
> (3) Right()、Left() 函數  
>> str_Substring = `Right( str_String, # letters )`  
>> str_Substring = `Left( str_String, # letters )`  
>> e.g. `Right`( "ABCDE", 2 ) -> "DE"   
>> e.g. `Left`( "ABCDE", 2 ) -> "AB"   
  
* 取代字串中的部份內容 Replace in String  
>> str_NewContent = `str_String.Replace( "被取代的字串", "取代後的字串" )`  
>> e.g. "ABCDE".`Replace`( "BCD", "XYZ" ) -> "AXYZE"    
  
* 刪除字串中的部份內容 Remove characters from a String  
>> str_NewContent = `str_String.Remove( start index, # letters )     
>> e.g. "ABCDE".`Remove`( 1, 2 ) -> "ADE"     
>> e.g. "ABCDE".`Remove`( 1 ) -> "A"          


