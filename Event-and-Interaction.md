# 生成物件
* 開始時生成

![Game set](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/GameSet.gif)

```
class PrimitivesGenerator

    void GeneratePrimitives (GameObject primitives, int count)
    {
        Vector3 pos;
        for (int i = 0; i < count; i++)
        {
            pos = new Vector3(
                Random.Range(-m_Dimention.x, m_Dimention.x),
                5f,
                Random.Range(-m_Dimention.y, m_Dimention.y));
            
            if(pos.x > 4 && pos.z > 4)
            {
                i--;
                continue;
            }

            var primitiveIns = GameObject.Instantiate(primitives);
            primitiveIns.transform.localPosition = pos;

            float scale = 0.05f*Random.Range(2, SCALE_LIMIT);
            primitiveIns.transform.localScale = new Vector3(scale, scale, scale);
            primitiveIns.name = primitives.name + " " + (i + 1);

            m_Entities.Add(primitiveIns.GetComponent<Entity>());
        }
    }
```

# 事件
* 透過CraneGameScene反映CraneGame及Entity之事件。  
* 存取葉子物件原始顏色。  
  
```
class CraneGameScene

    void Awake()
    {
        m_Game.GenerateObject();
        foreach(Entity e in m_Game.Generator.Entities)
        {
            leafColor = e.GetComponent<MeshRenderer>().material.color;
            e.OnEntitySetScore += HandleOnEntitySetScore;
            e.OnEntityIn += HandleOnEntityIn;
            e.OnEntityOut += HandleOnEntityOut;
            e.OnEntityAway += HandleOnEntityAway;
        }
        m_Game.OnMessageAdded += HandleOnMessageAdded;

        m_Game.OnEntitySelected += HandleOnEntitySelected;
        m_Game.OnEntityDeselected += HandleOnEntityDeselected;
        m_Game.OnEntityAttached += HandleOnEntityAttached;
        m_Game.OnEntityDetached += HandleOnEntityDetached;
    }
```  
  
  
## CraneGame定義之事件

#### HandleOnEntitySelected 物件可選取
* 在設定範圍內偵測到可選取之物體，使其葉子物件呈現黃色

```
class CraneGameScene

    private void HandleOnEntitySelected(GameObject e)
    {
        Renderer r = e.GetComponent<MeshRenderer>();
        if (r.material.color != Color.green) r.material.color = Color.yellow;
    }
```
  
  
#### HandleOnEntityDeselected 物件不可選取
* 使物件變回原始顏色  
  
```
class CraneGameScene

    private void HandleOnEntityDeselected(GameObject e)
    {
        Renderer r = e.GetComponent<MeshRenderer>();
        if (r.material.color != Color.green) r.material.color = leafcolor;
    }
```

![Detect](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/detect.gif)
  
  
#### HandleOnEntityAttached 吊起物件
* 吊起物件時使物件呈現淡藍色，當物件在得分區域內時呈現綠色表示得分，若移開得分區域則變回原始顏色  
* 在UI上顯示成功吊起物件之文字訊息

```
class CraneGameScene

    private void HandleOnEntityAttached(GameObject e)
    {
        e.GetComponent<MeshRenderer>().material.color = Color.cyan;

        m_GameUI.ShowMessage(string.Format("Attatched <color=green>{0}</color>!", e.name));
    }
```  
   
  
#### HandleOnEntityDetached 放開物件
* 當物件不在得分區域內時，使物件變回原始顏色  
* 在UI上顯示放開物件之文字訊息  

```
class CraneGameScene

    private void HandleOnEntityDetached(GameObject e)
    {
        Renderer r = e.GetComponent<ConfigurableJoint>().connectedBody.GetComponent<MeshRenderer>();
        if (r.material.color != Color.green) r.material.color = leafcolor;

        m_GameUI.ShowMessage(string.Format("Detatched <color=green>{0}</color>!", e.GetComponent<ConfigurableJoint>().connectedBody.gameObject.name));
    }
```  

![Attach and Detach](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/attach.gif)  
  
  
#### HandleOnMessageAdded 顯示訊息
* 在UI上顯示訊息  
  
```
class CraneGameScene
    
    private void HandleOnMessageAdded(string message)
    {
        m_GameUI.ShowMessage(message);
    }
```  
  
  
## Entity定義之物件

#### HandleOnEntityIn 物件進入得分區域
* 使葉子物件呈現綠色  
* 在UI上顯示成功放入指定區域之文字訊息  
  
```
class CraneGameScene
    
    private void HandleOnEntityIn(Entity e)
    {
        e.GetComponent<MeshRenderer>().material.color = Color.green;

        m_GameUI.ShowMessage(string.Format("Great job! <color=green>{0}</color>! is in.", e.name));
    }
```  
  
  
#### HandleOnEntityOut 物件離開得分區域
* 使物件變回原始顏色  
* 在UI上顯示離開指定區域之文字訊息  
* 使記分板短暫以紅色警示  

```
class CraneGameScene
    
    private void HandleOnEntityOut(Entity e)
    {
        e.GetComponent<MeshRenderer>().material.color = leafcolor;
        m_GameUI.ScoreOut();
        m_GameUI.ShowMessage(string.Format("Oops! <color=green>{0}</color>! is out.", e.name));
    }
```   

#### HandleOnEntityAway 物件離開場域
* 扣除100分
* 在UI上顯示離開場域之文字訊息
* 使記分板短暫以紅色警示
  
```
class CraneGameScene
    
    private void HandleOnEntityAway(Entity e)
    {
        e.GetComponent<MeshRenderer>().material.color = Color.red;
        m_GameUI.ScoreCal(-100);
        m_GameUI.ScoreOut();
        m_GameUI.ShowMessage(string.Format("Oops! <color=green>{0}</color>! is falling out.", e.name));
    }
```

![Fall away](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/OutOfField.gif)  
  
  
#### HandleOnEntitySetScore 計分
* 根據物件處在不同的[得分區域](https://github.com/assistantor/icg2020_mid_B/wiki/Scoreboard-Mechanism)內計分
* 在未觸發HandleOnEntityOut的情況下，得分有所變化時使記分板短暫以綠色標示

![Get score](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/GetScore.gif)

```
class CraneGameScene
    
    private void HandleOnEntitySetScore(int e)
    {
        m_GameUI.ScoreCal(e);
    }
```

***

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Event-and-Interaction#生成物件)
> > 撰寫人：陳皇佐