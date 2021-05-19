# 介面

![UI](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/UI.png)

## 文字訊息
* 藉由CraneGameScene的事件觸發

```
class GameUI

    public void ShowMessage(string msg)
    {
        m_MessageText.text = msg;
    }
```

## [記分板](https://github.com/assistantor/icg2020_mid_B/wiki/Scoreboard-Mechanism)

### 變綠色

```
class GameUI

    public void ScoreCal(int s)
    {
        CancelInvoke();
        score += s;
        UpdateScore(Color.green);
        Invoke("ResetScoreColor", 0.5f);
    }
    void UpdateScore(Color c)
    {
        if (c == Color.red) m_ScoreCount.text = string.Format("<color=red>{0}</color>", score);
        if (c == Color.green) m_ScoreCount.text = string.Format("<color=green>{0}</color>", score);
        if (c == Color.white) m_ScoreCount.text = string.Format("<color=white>{0}</color>", score);
    }
    void ResetScoreColor()
    {
        m_ScoreCount.text = string.Format("<color=white>{0}</color>", score);
    }
```

### 變紅色

```
class GameUI

    public void ScoreOut()
    {
        CancelInvoke();
        m_ScoreCount.text = string.Format("<color=red>{0}</color>", score);
        Invoke("ResetScoreColor", 0.5f);
    }
    void ResetScoreColor()
    {
        m_ScoreCount.text = string.Format("<color=white>{0}</color>", score);
    }
```



***

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Message-and-UI#介面)
> > 撰寫人：陳皇佐