* 陣列反序 Reverse an Array
>> arr_Variable = `arr_Variable.Reverse( ).ToArray`  
  
* 排除陣列中的第一個元素 Remove first item of Array  
>> arr_Variable = `arr_Variable.Skip(1).ToArray( )`   
  
* 排除陣列中的前 **_k_** 個元素 Remove first **_k_** items of Array  
>> arr_Variable = `arr_Variable.Skip(k).ToArray( )`  
  
* 排除陣列中的特定元素 Delete an element from an Array 
>> (1) arr_Variable = `arr_Variable.Remove( "element" )`  
>> (2) arr_Variable = `arr_Variable.Where( Function(s) s <> "element" ).ToArray`
