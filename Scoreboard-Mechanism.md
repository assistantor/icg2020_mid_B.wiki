# 指定區域

Score Space
>1. Base Cube (50)  
>> * Box Collider (is Trigger)
>>> bottom - Mesh Collider
>>> 
>>> wall - Mesh Collider
>>> 
>>> fence - Box Collider
>> 
>2. Second Cube (100)
>> * Box Collider (is Trigger)
>> 
>3. Third Cube (200)
>> * Box Collider (is Trigger)

![Assigned area](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/ScoreBase.png)

* 設置在全域座標(5, 0.01, 5)至(15, 12.01, 15)的立方空間中，由下而上分別為 
* 50分 (y = 0.01 ~ 3.01) 
* 100分(y = 3.51 ~ 9.51) 
* 200分(y = 10.01 ~ 12.01) 
  
  
## 得分判定

#### 觸發機制
* 不同區域不會重複計分
* 分數越高的區域有越高的優先度(同時處在多個區域時只計最高分)
* 在指定場域內之計分變化皆以綠色標示

![Score mechanism](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/ScoreMechanism.gif)

```
Class Entity

    private void OnTriggerEnter(Collider other)
    {
        //Debug.Log("in: " + other.name);

        if (other.name == "Base Cube (50)")
        {
            isIn50 = true;
            OnEntitySetScore(50);
        }
        if (other.name == "Second Cube (100)")
        {
            isIn100 = true;
            OnEntitySetScore(100);
        }
        if (other.name == "Third Cube (200)")
        {
            isIn200 = true;
            OnEntitySetScore(200);
        }
        OnEntityIn(this);
        CheckScore();
    }
    private void OnTriggerStay(Collider other)
    {
        if (other.name == "Base Cube (50)")
        {
            isIn50 = true;
        }
        if (other.name == "Second Cube (100)")
        {
            isIn100 = true;
        }
        if (other.name == "Third Cube (200)")
        {
            isIn200 = true;
        }
    }
    private void OnTriggerExit(Collider other)
    {
        //Debug.Log("out: " + other.name);
        if (!isRepeat)
        {
            //Debug.Log("Not repeating!");
            if (other.name == "Base Cube (50)")
            {
                isIn50 = false;
                OnEntitySetScore(-50);
            }
            if (other.name == "Second Cube (100)")
            {
                isIn100 = false;
                OnEntitySetScore(-100);
            }
            if (other.name == "Third Cube (200)")
            {
                isIn200 = false;
                OnEntitySetScore(-200);
            }

            if (!isIn50 && !isIn100 && !isIn200) OnEntityOut(this);
        }
        else
        {
            //Debug.Log("Reset repeat");
            if (other.name == "Base Cube (50)")
            {
                isIn50 = false;
            }
            if (other.name == "Second Cube (100)")
            {
                isIn100 = false;
                if (isIn50) OnEntitySetScore(-50);
            }
            if (other.name == "Third Cube (200)")
            {
                isIn200 = false;
                if (isIn100) OnEntitySetScore(-100);
            }
            isRepeat = false;
        }

    }
    private void CheckScore()
    {
        if (isIn50 && isIn100 && isIn200)
        {
            Debug.Log("error");
        }
        if (isIn100 && isIn200)
        {
            //Debug.Log("Repeating 100, 200  --> -100");
            isRepeat = true;
            OnEntitySetScore(-100);
        }
        else if (isIn50 && isIn100)
        {
            //Debug.Log("Repeating 50, 100  --> -50");
            isRepeat = true;
            OnEntitySetScore(-50);
        }
    }
```
   
   
## 特殊情況 - [物件脫離場域](https://github.com/assistantor/icg2020_mid_B/wiki/Event-and-Interaction#handleonentityaway-%E7%89%A9%E4%BB%B6%E9%9B%A2%E9%96%8B%E5%A0%B4%E5%9F%9F)
* 銷毀該物件
* 扣除100分，並在計分板上短暫以紅色標示
* 在UI顯示訊息

![Fall away](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/OutOfField.gif)

```
class Entity

    private void FixedUpdate()
    {
        if (this.transform.position.y < -10)
        {
            isOutside = true;
            Invoke("Destory", 2f);
        }
    }
    private void Destory()
    {
        OnEntityAway(this);
        GameObject.Destroy(this);
    }
```

*** 

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Scoreboard-Mechanism#指定區域)
> > 撰寫人：陳皇佐