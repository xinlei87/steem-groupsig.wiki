
[修改后的steem-python下载地址](https://github.com/xinlei87/steem-python-groupsignature)
1. 原先的python库有错误，生成的json_rpc的格式不对，先修改http_client.py中的json_rpc_body函数
   ```
      if api:
            body = {'jsonrpc': '2.0',
                    'id': _id,
                    'method': api+'.'+name,
                    'params': params}
        else:
            body = {'jsonrpc': '2.0',
                    'id': _id,
                    'method': name,
                    'params': params}  
    ```
2. 增加get_pk,get_vk，user_extract接口：
   ```
        def get_vk(self):
            """get vk """
            return self.call('get_vk',api='group_signature_api')
        def get_pk(self):
            """get pk """
            return self.call('get_pk',api='group_signature_api')
        def user_extract(self, userID):
            """user extract"""
            return self.call('extract', **{'userID':userID}, api = 'group_signature_api')
        def get_ok(self, e1, e2):
            """get open key"""
            return self.call('get_ok',**{'e1':e1,'e2':e2}, api = 'group_signature_api')  
    ```
    由于我的接口传入参数的类型为object,所以，在http_client.py中修改代码：
    ```
        if 'api' in body_kwargs.keys() and body_kwargs['api'] == 'group_signature_api':
            body_kwargs['api'] = 'group_signature_api'
        elif not self._curr_node_downgraded():
            body_kwargs['api'] = 'condenser_api'
    ```
3. 增加commit_paper和apply_open 的operation
   在operations.py中增加：
   ```
        class CommitPaper(GrapheneObject):
            def __init__(self, *args, **kwargs):
                if isArgsThisClass(self, args):
                    self.data = args[0].data
                else:
                    if len(args) == 1 and len(kwargs) == 0:
                        kwargs = args[0]
                    meta = ""
                    if "json_metadata" in kwargs and kwargs["json_metadata"]:
                        if (isinstance(kwargs["json_metadata"], dict)
                                or isinstance(kwargs["json_metadata"], list)):
                            meta = json.dumps(kwargs["json_metadata"])
                        else:
                            meta = kwargs["json_metadata"]
                    super(CommitPaper, self).__init__(
                        OrderedDict([
                            ('account',String(kwargs['account'])),
                            ('author', String(kwargs["author"])),
                            ('permlink', String(kwargs["permlink"])),
                            ('title', String(kwargs["title"])),
                            ('body', String(kwargs["body"])),
                            ('json_metadata', String(meta)),
                            ('c0', String(kwargs["c0"])),
                            ('c5', String(kwargs["c5"])),
                            ('c6', String(kwargs["c6"])),
                            ('e1', String(kwargs["e1"])),
                            ('e2', String(kwargs["e2"])),
                            ('e3', String(kwargs["e3"])),
                            ('c', String(kwargs["c"])),
                            ('s1', String(kwargs["s1"])),
                            ('s2', String(kwargs["s2"])),
                            ('s3', String(kwargs["s3"])),
                        ]))
        class ApplyOpen(GrapheneObject):
            def __init__(self, *args, **kwargs):
                if isArgsThisClass(self, args):
                    self.data = args[0].data
                else:
                    if len(args) == 1 and len(kwargs) == 0:
                        kwargs = args[0]
                    meta = ""
                    if "json_metadata" in kwargs and kwargs["json_metadata"]:
                        if (isinstance(kwargs["json_metadata"], dict)
                                or isinstance(kwargs["json_metadata"], list)):
                            meta = json.dumps(kwargs["json_metadata"])
                        else:
                            meta = kwargs["json_metadata"]

                    super(ApplyOpen, self).__init__(
                        OrderedDict([
                            ('account',String(kwargs['account'])),
                            ('author', String(kwargs["author"])),
                            ('lambda', String(kwargs["lambda"])),
                            ('permlink', String(kwargs["permlink"])),
                            ('json_metadata', String(meta)),
                        ]))
    ```
    在operationids.py中增加
    `commit_paper`和`apply_open`
    注意，该文件中operation的顺序必须与steem代码中的operation.hpp中的operation的顺序保持一致，否则会出现"未授权"错误

