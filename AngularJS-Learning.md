# AngularJS base knowledge
Introduce structure of a Angular project(http://xiajian.github.io/2015/04/19/angularjs)<br/>
[AngularJS概括讲解](https://segmentfault.com/a/1190000005013657)<br/>
1. $用于预定义对象； $scope 数据模型对象<br/>
2. ng-model  实现数据绑定<br/>
3. DOM元素上的ng-controller声明所有被它包含的元素都属于某个控制器<br/>
4. AngularJS启动并生成视图时，会将根ng-app元素同$rootScope进行绑定。$rootScope是所有$scope对象的最上层。<br/>
5. 作用域包含了渲染视图时所需的功能和数据，可以将作用域理解成视图模型（View Model）<br/>
6. ng-controller控制器可以创建隔离的$scope对象<br/>
7. $scope生命周期：创建控制器或指令时，AngularJS会创建一个新的作用域，并在这个新建的控制器函数运行时将作用域传递进去。连接，当Angular开始运行时，所有的$scope对象都会附件活着连接到视图<br/>
8. AngularJS与JavaScript框架最主要的一个区别就是：控制器并不适合用来执行DOM操作、格式化或数据操作，以及除存储数据模型之外的状态维护操作。它只是视图和$scope之间的桥梁。<br/>

# AngularJS Error in Coding
1. Error: [ng:areq] http://errors.AngularJS.org/1.4.8/ng/areq?p0=HelloCtrl&p1=not%20a%20function%2C%20got%20undefined
    [解决连接](http://blog.csdn.net/seven_zhao/article/details/50538358)
Angular出现这种错误的原因，是由于没有在页面中使用模块引入controller导致的，修改内容如下：
添加：ng-app='app',然后在js中添加如下代码：<br/>
Add the below code to your app.js or add it to your html file as script:<br/>
`    var app = angular.module("app", []);
    app.controller("MyController", MyController);`
2. How to form input file clear<br/>
`<input type="file" class="form-control" name="odpImageUpload" id="odpImageUpload">`<br/>
After you choose one file and do the next operation, this file name will be remained in the input box, so how to reset this input to the former status?<br/>
`document.getElementById("odpImageUpload").value = "";`

#AngularJS Learning Link
[入门书籍](https://www.zouyesheng.com/angular.html)


#Web APIs
[FileReader](https://developer.mozilla.org/zh-CN/docs/Web/API/FileReader)