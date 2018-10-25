<！DOCTYPE html>
< html >
< 头 >
  < title >基本sigma.js示例</ title >
  < style  type = “ text / css ” >
    身体 { 
margin：0 ;     } #container { position：absolute ; 宽度：100 ％ ; 身高：100 ％ ;     } < / style >      

    
      
      
      

  
</ head >
< body >
  < div  id = “ container ” > </ div >
  < script  src = “ ./ slama.min.js ” > < / script >
  < script >
    //让我们首先初始化sigma：
var s = new sigma（ ' container '）;      

    //然后，让我们添加一些数据来显示：
s。图。addNode（{ // Main attributes：       id：' n0 '，      label：' Hello '， // Display attributes：       x：0，      y：0，      size：1，      color：'＃f00 '     }）。addNode（{ //主要属性：       id：    
      
 
 
      
 
 
 
 

      
 ' n1 '，
      标签： '世界！'，
 //显示属性：       x：1，      y：1，      大小：1，      颜色：'＃00f '     }）。addEdge（{      id：' e0 '， //参考极端：       来源：' n0 '，      目标：' n1 '      
 
 
 
 

 
      
 
 
    }）;

    //最后，让我们让我们的sigma实例刷新：
s。refresh（）; </script>    
  
</ body >
</ html >