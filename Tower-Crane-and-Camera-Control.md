# 模型控制

### 旋轉
直接控制Jib旋轉。
* ← (LeftArrow)　： 向左旋轉Jib(逆時針旋轉Jib)
* → (RightArrow) ： 向右旋轉Jib(順時針旋轉Jib)

![Jib rotation](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/JibRotation.gif)

```
Class CraneGame

    public void RotateJib(string dir)
    {
        switch (dir)
        {
            case "counterclockwise":
                // Rotate counterclockwise.
                m_Jib.transform.Rotate(Vector3.down * JIB_ROTATE_SPEED * Time.deltaTime);
                break;
            case "clockwise":
                // Rotate clockwise.
                m_Jib.transform.Rotate(Vector3.up * JIB_ROTATE_SPEED * Time.deltaTime);
                break;
            default:
                Debug.Log("Jib: wrong rotation!");
                break;
        }
    }
```

### 前後移動
透過Rigidbody之AddRelativeForce對trolley施力。
* ↑ (UpArrow) 　： 向前推動trolley(對trolley施力)
* ↓ (DownArrow)  ： 向後推動trolley(對trolley施力)

![Trolley movement](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/TrolleyMove.gif)

```
Class CraneGame

    public void MoveTrolley(string dir)
    {
        switch (dir)
        {
            case "forward":
                // Move forward.
                m_Trolley.GetComponent<Rigidbody>().AddRelativeForce(Vector3.down * 4f);
                if(m_Trolley.GetComponent<Rigidbody>().velocity.magnitude > TROLLEY_MOVE_SPEED_LIMIT)
                {
                    m_Trolley.GetComponent<Rigidbody>().velocity = m_Trolley.GetComponent<Rigidbody>().velocity.normalized * TROLLEY_MOVE_SPEED_LIMIT;
                }
                break;
            case "backward":
                // Move backward.
                m_Trolley.GetComponent<Rigidbody>().AddRelativeForce(Vector3.up * 4f);
                if (m_Trolley.GetComponent<Rigidbody>().velocity.magnitude > TROLLEY_MOVE_SPEED_LIMIT)
                {
                    m_Trolley.GetComponent<Rigidbody>().velocity = m_Trolley.GetComponent<Rigidbody>().velocity.normalized * TROLLEY_MOVE_SPEED_LIMIT;
                }
                break;
            default:
                Debug.Log("Trolley: wrong direction!");
                break;
        }
    }
```

* [移動校正](https://github.com/assistantor/icg2020_mid_B/wiki/Tower-Crane-and-Camera-Control#移動校正)
* 摩擦力：利用Rigidbody之Drag參數模擬

### 上下移動
透過調整Configuable joint之linear limit內的limit模擬伸縮cable。
* Z　： 伸長cable放下hook
* X　： 收短cable升起hook

![Hook movement](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/HookMove.gif)

```
Class CraneGame

    public void MoveHook(string dir)
    {
        switch (dir)
        {
            case "upward":
                // Move upward.
                trolleyJointLength = Mathf.Max(trolleyJointLength - HOOK_MOVE_SPEED * Time.deltaTime, TROLLEY_JOINT_LENGTH_MINIMUM);
                break;
            case "downward":
                // Move downward.
                trolleyJointLength = Mathf.Min(trolleyJointLength + HOOK_MOVE_SPEED * Time.deltaTime, TROLLEY_JOINT_LENGTH_MAXIMUM); ;
                break;
            default:
                Debug.Log("Hook: wrong direction!");
                break;
        }
        //Debug.Log(trolleyJointLength);
        UpdateTrolleyJoint(trolleyJointLength);
    }

    void UpdateTrolleyJoint(float jointLength)
    {
        for(int i = 0; i < m_TrolleyJoints.Length ; i++)
        {
            var limit = m_TrolleyJoints[i].linearLimit;
            limit.limit = jointLength;
            m_TrolleyJoints[i].linearLimit = limit;
        }
    }
```

### 輔助線段顯示
* C　： 按下時顯示。

![Detect assistance](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/DetectAssistance.gif)

```
Class CraneGame

    public void DetectAssistance()
    {
        CancelInvoke();
        m_DetectAssistance.enabled = true;
        m_DetectAssistance.SetPosition(0, m_Hook.transform.position);
        m_DetectAssistance.SetPosition(1, new Vector3(m_Hook.transform.position.x, 0, m_Hook.transform.position.z));
        Invoke("DetectAssistanceOff", 0.1f);
    }
    void DetectAssistanceOff()
    {
        m_DetectAssistance.enabled = false;
    }
```

### [偵測物件](https://github.com/assistantor/icg2020_mid_B/wiki/Event-and-Interaction)
自動偵測hook下方是否有可以吊起之物件

![Detect](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/detect.gif)

```
class CraneGame

    public void DetectObjects()
    {
        Ray ray = new Ray(m_Hook.transform.position, Vector3.down);
        RaycastHit hit; //Store the raycast result.

        if (Physics.Raycast(ray, out hit, ATTACH_DISTANCE))
        {
            if (m_DetectedObject == hit.collider.gameObject)
            {
                return;
            }
            RecoverDetectedObject();
            Entity entity = hit.collider.GetComponent<Entity>();

            if (entity != null)
            {
                m_DetectedObject = hit.collider.gameObject;
                OnEntitySelected(m_DetectedObject);
            }
        }
        else
        {
            RecoverDetectedObject();
        }
    }
    public void RecoverDetectedObject()
    {
        if (m_DetectedObject != null)
        {
            OnEntityDeselected(m_DetectedObject);
            m_DetectedObject = null;
        }
    }
```

### [吊起/放開物件](https://github.com/assistantor/icg2020_mid_B/wiki/Event-and-Interaction)
吊起時生成Configurable joint，並透過Line Renderer顯示。放開時反之。
* Space　： 偵測到有可吊起之物件後才能觸發吊起，吊起後再次按下則為放開。

![Attach and detach](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/AttachDetach.gif)

```
Class CraneGame

    public void AttachOrDetachObject()
    {
        if (m_JointForObject == null)
        {
            if (m_DetectedObject != null)
            {
                var joint = m_JointBody.AddComponent<ConfigurableJoint>();
                joint.xMotion = ConfigurableJointMotion.Limited;
                joint.yMotion = ConfigurableJointMotion.Limited;
                joint.zMotion = ConfigurableJointMotion.Limited;
                joint.angularXMotion = ConfigurableJointMotion.Free;
                joint.angularYMotion = ConfigurableJointMotion.Free;
                joint.angularZMotion = ConfigurableJointMotion.Free;

                var limit = joint.linearLimit;
                limit.limit = 4;

                joint.linearLimit = limit;

                joint.autoConfigureConnectedAnchor = false;
                joint.connectedAnchor = new Vector3(0f, 16f, 0f);
                joint.anchor = new Vector3(0f, -1.5f, 0f);

                joint.connectedBody = m_DetectedObject.GetComponent<Rigidbody>();

                m_JointForObject = joint;

                OnEntityAttatched(m_DetectedObject);
                m_DetectedObject = null;
            }
        }
        else
        {
            OnEntityDetatched(m_JointForObject.gameObject);
            GameObject.Destroy(m_JointForObject);
            m_JointForObject = null;
        }
    }
    public void UpdateCable()
    {
        m_CableToHook.SetPosition(0, m_Trolley.transform.position);
        m_CableToHook.SetPosition(1, m_Hook.transform.position);

        m_CableToObject.enabled = (m_JointForObject != null);

        if (m_CableToObject.enabled)
        {
            m_CableToObject.SetPosition(0, m_Hook.transform.position);
            var connectedBodyTransform = m_JointForObject.connectedBody.transform;
            m_CableToObject.SetPosition(1, connectedBodyTransform.TransformPoint (m_JointForObject.connectedAnchor));
        }
    }
```
# 鏡頭控制

### 鏡頭切換

* 上方數字1：切換自由鏡頭
* 上方數字2：切換塔吊鏡頭

![Camera select](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/CameraSelect.gif)

## 自由鏡頭
預設為初始鏡頭，可自由移動，且能自由旋轉視角。

### 移動
* W　： 向前方移動
* S　： 向後方移動
* A　： 向左方移動
* D　： 向右方移動
* Q　： 向上方移動
* E　： 向下方移動

![Free camera movement](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/CameraFreeMove.gif)

```
Class CameraEntity

    public void CameraMove(string dir)
    {
        switch (dir)
        {
            case "forward":
                // Move forward.
                this.transform.Translate(Vector3.forward * MOVE_SPEED * Time.deltaTime);
                break;
            case "backward":
                // Move backward.
                this.transform.Translate(Vector3.back * MOVE_SPEED * Time.deltaTime);
                break;
            case "upward":
                // Move upward.
                this.transform.Translate(Vector3.up * MOVE_SPEED * Time.deltaTime);
                break;
            case "downward":
                // Move downward.
                this.transform.Translate(Vector3.down * MOVE_SPEED * Time.deltaTime);
                break;
            case "leftward":
                // Move leftward.
                this.transform.Translate(Vector3.left * MOVE_SPEED * Time.deltaTime);
                break;
            case "rightward":
                // Move rightward.
                this.transform.Translate(Vector3.right * MOVE_SPEED * Time.deltaTime);
                break;
            default:
                break;
        }
    }
```
### 旋轉視角
* 滑鼠左鍵　： 按下時拖曳旋轉

![Free camera rotation](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/CameraFreeRotation.gif)

```
Class CameraEntity

    public void CameraRotate(string dir)
    {
        switch (dir)
        {
            case "freeReset":
                // Rotate free reset.
                m_MousePosition = Input.mousePosition;
                break;
            case "freeControl":
                // Rotate free.
                Vector3 mouseDeltaPosition = m_MousePosition - Input.mousePosition;
                horizontalAngle -= mouseDeltaPosition.x * 0.5f;
                verticalAngle = Mathf.Clamp(verticalAngle - mouseDeltaPosition.y, -89f, 89f);
                m_MousePosition = Input.mousePosition;
                break;
            default:
                break;
        }
        this.transform.localEulerAngles = new Vector3(verticalAngle, horizontalAngle, 0f);
    }
```

## 塔吊鏡頭
塔吊鏡頭不可移動，僅能旋轉視角

### 旋轉視角
* W　： 向上旋轉
* S　： 向下旋轉
* A　： 向左旋轉
* D　： 向右旋轉

![Fixed camera rotation](https://github.com/assistantor/icg2020_mid_B/blob/master/gif/CameraFixedRotation.gif)

```
Class CameraEntity

    public void CameraRotate(string dir)
    {
        switch (dir)
        {
            case "counterclockwise":
                // Rotate counter clockwise.
                horizontalAngle = Mathf.Max(horizontalAngle - ROTATE_SPEED * Time.deltaTime, -ANGLE_LIMIT);
                break;
            case "clockwise":
                // Rotate clockwise.
                horizontalAngle = Mathf.Min(horizontalAngle + ROTATE_SPEED * Time.deltaTime, ANGLE_LIMIT);
                break;
            case "upward":
                // Rotate upward.
                verticalAngle = Mathf.Max(verticalAngle - ROTATE_SPEED * Time.deltaTime, -ANGLE_LIMIT + 25f);
                break;
            case "downward":
                // Rotate downward.
                verticalAngle = Mathf.Min(verticalAngle + ROTATE_SPEED * Time.deltaTime, ANGLE_LIMIT + 25f);
                break;
            default:
                break;
        }
        this.transform.localEulerAngles = new Vector3(verticalAngle, horizontalAngle, 0f);
    }
```

***

# 補充

### 移動校正
透過RigidBody內的velocity設定限制trolley的移動範圍，並修正當Jib旋轉時偏離軸向之問題。

```
Class CraneGame

    public void TrolleyPositionCorrector()
    {
        //Debug.Log(m_Trolley.GetComponent<Rigidbody>().velocity.magnitude);
        if (m_Trolley.transform.localPosition.x != 0f)
        {
            m_Trolley.transform.Translate(new Vector3(- m_Trolley.transform.localPosition.x, 0, 0));
        }
        if (m_Trolley.transform.localPosition.y < TROLLEY_FORWARD_LIMIT)
        {
            m_Trolley.GetComponent<Rigidbody>().velocity = Vector3.zero;
            m_Trolley.transform.Translate(new Vector3(0, TROLLEY_FORWARD_LIMIT - m_Trolley.transform.localPosition.y, 0));
        }else if(m_Trolley.transform.localPosition.y > TROLLEY_BACKWARD_LIMIT)
        {
            m_Trolley.GetComponent<Rigidbody>().velocity = Vector3.zero;
            m_Trolley.transform.Translate(new Vector3(0, TROLLEY_BACKWARD_LIMIT - m_Trolley.transform.localPosition.y, 0));
        }
    }
```
*** 

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Tower-Crane-and-Camera-Control#模型控制)
> > 撰寫人：陳皇佐