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

        `list_domain=list(set(list_domain))`这段代码是将列表 list_domain 中的元素去重后，再赋值给 list_domain。具体实现是通过将列表转换为集合，再将集合转回为列表的方式来去重，其中集合的特性是不允许出现重复元素，所以可以通过这种方式去重。

使用 set() 函数可以将列表转换为集合，这个函数会返回一个新的集合，不包含重复的元素。然后再将新的集合用 list() 函数转换为列表，就可以得到一个去重后的列表。

综上所述，这段代码的作用是去除列表中的重复元素，并将去重后的结果重新赋值给 list_domain。

