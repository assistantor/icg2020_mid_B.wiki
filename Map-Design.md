# 地圖設計

* 環境  
> 大小25x25空間，區分成地上地下。  
> 地下土地層和四周邊界設置Rigidbody，地上草地層半透明且可穿透。
  
![map 1](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/map1.png)  
  
* 計分區  
> 計分區地面設置Rigidbody，紅蘿蔔可放置地面上，柵欄設置BoxCollider。  
> 計分區上層空間設置Cube，作為計分方式。詳見 [Scoreboard Mechanism](https://github.com/assistantor/icg2020_mid_B.wiki.git)。   
  
![map 2](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/map2.png)

* 紅蘿蔔可穿透地上草地層  

![map 3](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/map3.png)

  
## 蘿蔔模型

![Carrot](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/carrot.png)

> Carrot
> * Entity (Detected object)
> * Box Coillder
> * Rigidbody (use gravity)
> * Mesh Renderer (the part of leaf)
>> meat
>> * Mesh Renderer (the part of meat)
  
### 模型顏色  
葉子部分設定Mesh Renderer做出顏色互動變化。  
>　　原始顏色　　　黃/被偵測到可選擇　　　青/被吊起　　　 　 綠/計分區中　 　　　紅/範圍外
<img src="https://github.com/assistantor/icg2020_mid_B/blob/147c9bb9bda39a3f47d8894d7a694bb5e0ee058e/picture/carrotorigin.png" width="150" height="200"/>  
<img src="https://github.com/assistantor/icg2020_mid_B/blob/147c9bb9bda39a3f47d8894d7a694bb5e0ee058e/picture/carrotyellow.png" width="150" height="200"/>
<img src="https://github.com/assistantor/icg2020_mid_B/blob/147c9bb9bda39a3f47d8894d7a694bb5e0ee058e/picture/carrotcyan.png" width="150" height="200"/>
<img src="https://github.com/assistantor/icg2020_mid_B/blob/147c9bb9bda39a3f47d8894d7a694bb5e0ee058e/picture/carrotgreen.png" width="150" height="200"/>
<img src="https://github.com/assistantor/icg2020_mid_B/blob/147c9bb9bda39a3f47d8894d7a694bb5e0ee058e/picture/carrotred.png" width="150" height="200"/>

***

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Map-Design#地圖設計)
>> 地圖設計：許苡蕾
>> 
>> 撰寫人：陳皇佐