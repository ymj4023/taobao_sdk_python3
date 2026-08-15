

# taobao_sdk_python3
淘宝客接口python3版本

:ear_of_rice:pypi安装:pip install taobao_sdk_python3

## 快速开始
```python
import top.api
# 设置你的AppKey和AppSecret
top.setDefaultAppInfo("your_appkey", "your_secret")

# 创建请求对象并设置参数
req = top.api.TbkTpwdCreateRequest()
req.user_id = "test_user_id"
req.text = "粉丝优惠券"
req.url = "https://uland.taobao.com/"
req.logo = "https://uland.taobao.com/"
req.ext = "{}"

try:
    resp = req.getResponse()
    print(resp)
except Exception as e:
    print(e)
```
