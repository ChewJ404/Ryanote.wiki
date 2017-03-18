**基本数据类型 与 对象转换**   
`Interger i1 = new Interger(123);`     
`int i2 = i1.intValue();`               

**对象 与 String 转换**      
`Interger i1 = new Interger(123);`      
`String s1 =String.valueOf(i1);`     

**String 与 基本数据类型 转换**      
`String  s1 = "123";`        
`int i1 = Interger.valueOf(s1);`    
`String s2 =Integer.toString(i1);`        

---------------包装类 比较比较用 equals方法-----------           
`Integer i1 = new Integer(1234);`             
`Integer i2 = new Integer(1234);`          
`System.out.println(i1.equals(i2));`      
--------------- 抽象类-----------           