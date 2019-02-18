## Clustering of sub-functions in Glass Box Representation
![](https://user-images.githubusercontent.com/46965295/52763010-0582a900-3040-11e9-9cc4-007a5405edfc.jpg)

Sl.no|Sub-System Name| 
-|-|  
1|sense of paper|  
2|accept the design|
3|moment of paper|
4|cut the paper|
5|punch the paper|  
              

       
 -|Sub-system 1|-|-|-
-|-|-|-|-
-|Sub-System 2|Sub-System 3|sub-System 4|Sub-system 5
energy interaction|--|--|--
data interaction|sense the paper|--|--|--
material interaction|--|cut the paper|--
spatial interaction|--|--|--

 

 -|Sub-system 2|-|-|-
-|-|-|-|-
-|Sub-System 1|Sub-System 3|sub-System 4|Sub-system 5
energy interaction|--|--|--|--
data interaction|sense the paper|user design|--|--
material interaction|--|--|--|--
spatial interaction|--|--|--|--

-|Sub-system 3|-|-|-
-|-|-|-|-
-|Sub-System 1|Sub-System 2|sub-System 4|Sub-system 5
energy interaction|--|--|--|--
data interaction|--|user design|--|--
material interaction|cut the paper|--|punch the paper|--
spatial interaction|--|--|--|--





 '/0'|Sub-system 4|\0|\0|\0
-|-|-|-|-
 | |Sub-System 1|sub-System 2|Sub-system 3|Sub-system 5
energy interaction|--|--|--|--
data interaction|--|user design|--|--
material interaction|--|--|punch the paper|cut the punched paper
spatial interaction|--|--|--|--



 '/0'|Sub-system 5|-|-|-
-|-|-|-|-
 | |Sub-System 1|sub-System 2|Sub-system 3|Sub-system 4
energy interaction|--|--|--|--
data interaction|--|--|--|--
material interaction|--|--|--|cut the punched paper
spatial interaction|--|--|--|--




                   