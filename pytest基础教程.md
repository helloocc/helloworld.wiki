### 特点

* 非常容易上手，入门简单，文档丰富
* 能够支持简单的单元测试和复杂的功能测试
* 支持参数化
* 具有很多第三方插件，并且可以自定义扩展
* 方便的和持续集成工具集成

### 安装

* `pip install pytest`

### 测试用例编写规则

* 测试文件名为 **test_*.py** 或 ***_test.py**
* 测试类以 **Test_** 开头，并且不能带有 **__init__** 方法
* 测试函数以 **test_** 开头
```
    tests/
    |-- example
    |   |-- test_example_01.py
    |   '-- test_example_02.py
    '-- hello
        '-- world
            |-- test_world_01.py
            '-- test_world_02.py

    >> pytest
    ====================================================== test session starts ====================================================
    platform linux -- Python 3.6.8, pytest-5.0.1, py-1.8.0, pluggy-0.12.0
    hypothesis profile 'default' -> database=DirectoryBasedExampleDatabase('/home/helloc/pytest_learning/tests/.hypothesis/examples')
    rootdir: /home/helloc/pytest_learning/tests
    plugins: hypothesis-4.32.2, devpi-server-5.0.0, celery-4.3.0
    collected 4 items
    example/test_example_01.py . [ 25%]
    example/test_example_02.py . [ 50%]
    hello/test_hello_01.py . [ 75%]
    hello/test_hello_02.py . [100%]
    =================================================== 4 passed in 0.03 seconds ============================================================
```
### 模块化fixtures

* pytest的fixtures是典型的**依赖注入**，其中fixtures函数充当注入的角色，而测试函数是fixture对象的消费者
* fixtures使得测试函数可以轻松地接受和处理特定的预初始化应用程序对象，而不必关心setup/teardown的细节(_**setup**_：在测试函数或类之前执行，完成准备工作，例如数据库链接、测试数据、打开文件等，_**teardown**_：在测试函数或类之后执行，完成收尾工作，例如断开数据库链接、回收内存资源等操作)。
```
    import pytest
    
    @pytest.fixture
    def smtp_connection():
        import smtplib
        return smtplib.SMTP("smtp.huawei.com", 587, timeout=5)
    
    def test_ehlo(smtp_connection):
        response, msg = smtp_connection.ehlo()
        assert response == 250
```
### Scope: 在测试类、模块或会话间共享fixture实例

* 如果在实现测试期间，您希望在多个测试文件中使用同一个fixture函数，您可以将它移动到 _**conftest.py**_ 文件中。 您不需要在测试文件中导入fixture，它会自动被pytest发现。
* scope 可能的值有：_**function**_, _**class**_, _**module**_, _**package**_, _**session**_
```
    # content of conftest.py
    import pytest
    import smtplib
    
    @pytest.fixture(scope="module")
    def smtp_connection():
        return smtplib.SMTP("smtp.huawei.com", 587, timeout=5)

    # content of test_example_01.py
    def test_ehlo(smtp_connection):
        response, msg = smtp_connection.ehlo()
        assert response == 250
    
    # content of test_example_02.py
    def test_noop(smtp_connection):
        response, msg = smtp_connection.noop()
        assert response == 250
```

### 参数化fixtures
```
    # content of test_example_03.py

    @pytest.fixture(scope="module", params=["smtp.huawei.com", "smtp.gmail.com"])
    def smtp_connection2(request):
        smtp_connection = smtplib.SMTP(request.param, 587, timeout=5)
        yield smtp_connection
        print("finalizing %s" % smtp_connection)
        smtp_connection.close()

    def test_ehlo2(smtp_connection2):
    response, msg = smtp_connection2.ehlo()
    assert response == 250

    test_example_03.py::test_ehlo2[smtp.huawei.com] PASSED [ 50%]
    test_example_03.py::test_ehlo2[smtp.gmail.com] ERROR [100%]
```

### 参数化测试函数

* 内置的 **@pytest.mark.parametrize** 装饰器为测试函数启用参数化。
```
    # content of test_example_04.py
    import pytest
    
    @pytest.mark.parametrize("test_input,expected", [("3+5", 8), ("2+4", 6), ("6*9", 54)])
    def test_eval(test_input, expected):
        assert eval(test_input) == expected
```
### monkeypatch

* 有时测试需要调用依赖于全局设置的功能，或者调用无法轻易测试的代码（例如网络访问/DB等）功能。monkeypatch可以mock属性，字典项或环境变量，或修改sys.path以进行导入。
```
    monkeypatch.setattr(obj, name, value, raising=True)
    monkeypatch.delattr(obj, name, raising=True)
    monkeypatch.setitem(mapping, name, value)
    monkeypatch.delitem(obj, name, raising=True)
    monkeypatch.setenv(name, value, prepend=False)
    monkeypatch.delenv(name, raising=True)
    monkeypatch.syspath_prepend(path)
    monkeypatch.chdir(path)
```
* mock DB操作
```
    import pytest
    class DB:
        def db_operate(self):
            print('real db operate.....')
    
    @pytest.fixture
    def mock_db(monkeypatch):
        def mock_conn(*args, **kwargs):
            return args[0]
        monkeypatch.setattr(DB, 'db_operate', mock_conn)
    
    def test_mock_dboperate(mock_db):
        assert DB.db_operate('this is a mock') == 'this is a mock'
```

### example
```
@pytest.fixture(scope='session')
def tests_dir():
    return join(WORKSPACE, 'tests')


# fixture使用fixture
@pytest.fixture(scope='session')
def testdata_dir(tests_dir):
    return join(tests_dir, 'testdata')


# use request to log in fixture
@pytest.fixture(scope='class'，autouse=True)
def clean(request, clean_script):
    print('Begin %s' % request.cls.__name__)
    pre_run()

    yield

    post_run()
    print('End %s' % request.cls.__name__)


@pytest.fixture(autouse=True)
def mock_return(monkeypatch):
    def mock_return_and_exit(**kwargs):
        return kwargs
    monkeypatch.setattr(main, 'return_and_exit', mock_return_and_exit)
```