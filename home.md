## 代码解释

主要是start.py函数

```python

   def import_domain(self,list_domain):
        #导入域名list 格式['dsad.qq.com']
        list_domain=list(set(list_domain))
        mongodb=mongo_con.mongo_con()
        list_domain_start=[]
        for url in list_domain:
            if self.config_main.callback_detection_domain('http://'+url) and mongodb.find(self.config_main.callback_domain(), url)==0:
                list_domain_start.append(url)
        mongodb.exit_mongo()
        self.run(list(set(list_domain_start)))
```