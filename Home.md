
# Angularjs 基于karma和jasmine的单元测试

## 1. 单元测试的配置


* 安装 angular           _npm install angular --save_
* 安装 karma             _npm install -g karma --save-dev_
* 安装 Jasmine           _npm install karma-jasmine jasmine-core --save-dev_
* 安装 ngMock            _npm install angular-mocks --save-dev_
* 安装 jasmine-jquery    _bower install jasmine-jquery --save_
* 安装 karma-read-json    _bower install karma-read-json_
* 下载实例                _https://github.com/wuhaibo/angularUnitTest_

## 2. 实例文件目录解释  

![](http://images2015.cnblogs.com/blog/592445/201603/592445-20160330213646660-318282557.jpg)

## 3. 测试controller
首先看看我们的controller的代码

```javascript
'use strict'; 
/* Controllers */
/* module */
var unitTestApp = angular.module('unitTestApp', []);
 
/* Controllers */
unitTestApp.controller('unitTestCtrl', function($scope,$http) {
  
    //set name 
    $scope.name = "william wood";
    
    //通过http请求得到user
    $scope.GetUser = function(){
        $http.get('/auth.py').then(function(response) {
        $scope.user = response.data;
    });
  };
});
```
这个controller很简单， 有两个元素
- 1. 在scope里声明了一个变量name, 并赋值 williamwood
- 2. 定义了一个函数GetUser， 这个函数发送一个http get请求，来给scope.user 赋值
我们先测试 1 再测试 2.

### 3.1 测试controller中变量值是否正确
测试的代码在  _/test/unit/controllersSpec.js_, 测试代码简单说明如下
```javascript
'use strict';
 
//测试类型描述，这里表示测试unitTestApp的controllers
describe('unitTestApp controllers', function() {
 
  //测试类型描述，这里表示测试unitTestCtrl这个controller
  describe('unitTestCtrl', function(){
      
    //beforeEach 表示在运行所有测试前的准备工作。
    //这里生成unitTestApp 的module
    beforeEach(module('unitTestApp'));
    
    //定义在测试中会用到的object,以便在整个测试环境中使用
    var scope,ctrl;

        //inject利用angular的依赖注入，将需要的模块,服务插入作用域
    beforeEach(inject(function ($controller, $rootScope) {
        //模拟生成scope, $rootScope是angular中的顶级scope，angular中每个controller中的     
        //scope都是rootScope new出来的
        scope = $rootScope.$new();
        //模拟生成controller 并把先前生成的scope传入以方便测试
        ctrl = $controller('unitTestCtrl', {$scope: scope});
    }));
        
    //测试从这里开始
    // it 里'should create name william wood in unitTestCtrl' 说明测试的项目
    it('should create name william wood in unitTestCtrl', 
       inject(function() {
        //测试期望 scope.name 的值为 william wood  
        expect(scope.name).toEqual('william wood');
    }));
 
    //测试GetUser函数，详细将在下面介绍 
    it('GetUser should fetch users', inject(function($injector){
           ....        
    }));
  });
});
```

在jasmine中用describe来描述testcase类别（如是测试哪个controller，哪个modular。。。）, beforeEach 用来做测试前的准备工作，inject利用angular的依赖注入，将需要的模块,服务插入作用域。真正的测试代码在it函数里，这个函数的第一个参数为testcase描述,第二个函数为测试逻辑.

**测试配置（可以跳过这一步）**
测试可以用karma init命令配置， 这个命令会生成_karma.conf.js_ 文件来作为测试配置文件。由于实例文件夹中已经有了这个文件就可以跳过这一步。以后可以使用实例文件结构作为其他项目的基础模板。

**运行测试**

- 1. _Windows commandline_ 进入到 _karma.conf.js_ 所在目录。
- 2. 运行指令 karma start, 这时会弹出浏览器窗口，不用管，它们被启动来执行测试，就让他们在后台呆着就可以。 karma会自动监视文件改动自动执行测试。测试成功如下图所示，这里因为在测试文件中有两个测试用例，所以可以看到 Executed 1 of 2 … 字样（为了测试方便，firefox测试平台被注释掉，所有测试将只在chrome上运行，如果要使用firefox来运行测试只需要将karma.conf.js 里的 browsers : ['Chrome'/*, 'Firefox'*/] 改为 browsers : ['Chrome', 'Firefox']即可）
![](http://images2015.cnblogs.com/blog/592445/201603/592445-20160330214230457-281057867.jpg)
- 3. 测试失败的情况 
修改expect(scope.name).toEqual('william wood')为
expect(scope.name).toEqual('william wood **is me** '); 
保存后切换到命令行窗口,发现测试自动运行了，并有错误报告。
![](http://images2015.cnblogs.com/blog/592445/201603/592445-20160330214853066-1934415266.jpg)
Ok 到此为止我们已经可以测试一个controller了。下面我们介绍如何模拟http请求的返回值测试$http服务相关的逻辑。

### 3.2 模拟http请求返回值，测试$http服务相关
记得我们在controller中有一个GetUser函数
```javascript
 //通过http请求得到user
    $scope.GetUser = function(){
        $http.get('/auth.py').then(function(response) {
        $scope.user = response.data;
    });

```
这个函数通过http get请求得到user的值。

在单元测试里我们并不真的希望发送一个http get请求来运行测试，因为那样会使测试复杂化，网络相关的各种问题都会导致测试失败，而且angular http服务是异步的，而我们希望测试是同步的。那么怎么做呢？

先来看测试的代码,仍然在 _/test/unit/controllersSpec.js_
```javascript
//模拟http get的返回值, 插入injector服务，让我们能够在测试代码中使用依赖注入来获得需要的服务
    it('GetUser should fetch users', inject(function($injector){
        // $httpBackend 是由angular mock提供的一个模拟http请求返回服务
        // 可以用它来模拟http请求的返回值
        // 这里通过$injector来获取它的实例        
        var $httpBackend = $injector.get('$httpBackend');
        
        // $httpBackend 在Get方法，对 '/auth.py' 的url将会返回 一个jason对象
        // {customerId: '1',name:'benwei'} 
        $httpBackend.when('GET', '/auth.py').respond({customerId: '1',name:'benwei'});
        
        //以上为测试前的准备工作, 也可以把这部分代码放在beforeEach里，
        //但要注意： beforeEach里的设置将影响所有在它作用域的测试用例。
        
        
        //运行GetUser函数        
        scope.GetUser();
        
        //把http的异步转为同步，要求$httpBackend立刻返回数据 
        $httpBackend.flush();
        
        // 查看scope.user的值是否正确
        expect(scope.user).toEqual({customerId: '1',name:'benwei'});
    }));
```

## 4. 从文件中读取json，来模拟 http请求返回数据
有些时候我们需要返回比较大的json数据, 这时json数据像上面这样写在测试代码里就不大现实。比较可行的方案是把json数据保存在json文件中，并从文件中读取数据。这时我们就需要Karma-Read-JSON的帮助。

**我们已经在单元测试的配置中安装了这个插件，并在 /test/karma.conf.js 中做了设置，这里对设置进行简单的说明。(可以跳过阅读这一步，只要记得将模拟使用的 json文件放在 test/mock/ 文件夹中，并且文件后缀为.json)**

- 1.在测试中引入karma-read-json框架
```javascript
files : [
        …
       //test framework
       'app/bower_components/karma-read-json/karma-read-json.js',
        …
     ],
```
- 2. 向karma指定在测试中会用到的模拟数据文件格式，
```javascript
files : [
           …   
           // fixtures
           {pattern: 'test/mock/*.json',  included: false},
           …
    ],
```
注意这里的根目录是在karma.conf.js文件中设置的，如下
```javascript
   basePath : '../', //设置 karma.conf.js所在目录/../  为根目录
```
在本实例中模拟数据需要的 json文件应该放在test/mock 文件夹中

**当设置进行完后，再来看我们的测试代码**
```javascript
   it('GetUser should fetch users mock response from file', 
        inject(function($injector){
            
        //从文件中读取模拟返回数据    
        var valid_respond = readJSON('test/mock/data.json');        
 
        // 这里通过$injector来获取它的实例获取 httpBackend服务的实例    
        var $httpBackend = $injector.get('$httpBackend');
        
        // $httpBackend 在Get方法，对 '/auth.py' 的url将会返回 
        // 一个从test/mock/data.json读取的json对象
        $httpBackend.when('GET', '/auth.py').respond(valid_respond);
               
         // $httpBackend 在Get方法，对 '/auth.py' 的url将会返回 一个jason对象
        // {customerId: '1',name:'benwei'} 
        $httpBackend.when('GET', '/auth.py').respond({customerId: '1',name:'benwei'});
        
        //运行GetUser函数        
        scope.GetUser();
        
        //把http的异步转为同步，要求$httpBackend立刻返回数据 
        $httpBackend.flush();
        
        // 查看scope.user的值是否正确
        expect(scope.user.length).toBe(2);       
       }));
```
## 5. 测试返回promise的service
先来看看service代码，代码可在_app\js\services.js_ 中找到
```javascript
'use strict';
 
/* Services */
unitTestApp.factory('GetUserNumberService',    
    function($http,$q) {
       var deferred = $q.defer();
       
       //http 服务请求
       $http({method: 'GET', url: '/auth.py'}).then(
           function(response){
              deferred.resolve(response.data.length); 
           },
           function (response) {
              deferred.reject(response); 
           }
       );
       
       //返回http 服务请求的promise
       return deferred.promise;  
    }
);
```
我们创建了一个叫 GetUserNumberService 的服务，这个服务通过发送http请求获得返回数据的长度。这个服务的测试代码如下，代码可在 _test\unit\servicesSpec.js_ 中找到
```javascript
'use strict';
 
/* jasmine specs for services go here */
  
describe('serviceTest', function() {
    
describe('Test GetUserNumberService', function() {
 
    //mock module 
    beforeEach(module('unitTestApp'));
    
    it('GetUserNumberService should return 2', 
        inject(function($injector) {
 
       //模拟返回数据   
        var valid_respond = '[{"customerId": "1","name": "benwei"},{"customerId": "2","name": "william"}]';
        var $httpBackend = $injector.get('$httpBackend');
        $httpBackend.whenGET('/auth.py').respond(valid_respond);
         
         // 通过injector得到service，就像在前面的例子中得到$httpBackend一样     
         var getUserNumberService = $injector.get('GetUserNumberService');          
         var promise = getUserNumberService;
         var userNum;
         promise.then(function(data){
             userNum = data;
         });
         
         //强迫httpBackend返回数据
         $httpBackend.flush();
        
        //通过injector得到$rootScope      
        var $rootScope = $injector.get('$rootScope');         
         //强迫传递到当前作用域
        $rootScope.$apply();     
         
        //测试判断userNum是否为2
        expect(userNum).toEqual(2);     
    }));
 
});
});
```
有一个值得注意的地方, 为了将变化传递到当前作用域，所以要使用 _$rootScope.$apply()_;


## 6. 测试中对http请求返回模拟html数据
有时候我们需要使用html页面数据，在测试中怎么才能模拟返回html数据呢？
- 1.在测试中引入jasmine-jquery框架，因为在parse http数据时会用到
```javascript
files : [
        …
       //test framework
       'app/bower_components/jasmine-jquery/lib/jasmine-jquery.js',
        …
     ],
```
2.向karma指定在测试中会用到的模拟数据文件格式，
```javascript
files : [
           …   
           // fixtures
          {pattern: 'test/mock/*.html',  included: false}
           …
    ],
```
注意这里的根目录是在karma.conf.js文件中设置的，如下
```javascript
   basePath : '../', //设置 karma.conf.js所在目录/../  为根目录
```
在本实例中模拟数据需要的 html文件应该放在test/mock 文件夹中

**当设置进行完后，再来看我们的测试代码**
```javascript
it('test mock read html from file', 
        inject(function($injector) {
            
        //模拟返回数据   
        var fixture = jasmine.getFixtures();
        fixture.fixturesPath = 'base';
        fixture.load('test/mock/data.html');
        //get full html
        var htmlPage = $('html')[0].outerHTML;
        var $httpBackend = $injector.get('$httpBackend');
        $httpBackend.whenGET('/auth.py').respond(htmlPage);
        
         // 通过injector得到service    
         var readDataFromHtmlService = $injector.get('readDataFromHtml');          
         var promise = readDataFromHtmlService;
         var userName;
         promise.then(function(data){
             userName = data;
         });
         
         //强迫httpBackend返回数据
         $httpBackend.flush();  
         
         //通过injector得到$rootScope      
        var $rootScope = $injector.get('$rootScope');    
        //强迫传递到当前作用域
        $rootScope.$apply();     
        
        expect(userName).toContain('test');   
        
    }));
```