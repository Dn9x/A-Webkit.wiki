很快这个小教程就完成了，这个教程只能说是初级教程。入个门可以。升级就要自己学习了。  

  
而且大家应该都看出来了，整个项目使用的基本都是html+js+css知识。就唯一一次使用node-webkit提供的库。这里：
```js
//login.js文件

var gui = require('nw.gui');

//获取当前窗口
var win = gui.Window.get();

//关闭当前窗口
win.close();

//打开新窗口
gui.Window.open("view/main.html?name="+user[0].name, {
    position: 'center',
    width: 800,
    height: 600
});
```  

大家会觉得这太没有水准了吧，你怎么不多写些node-webkit提供的库的东西。这里不是我不写。是很多地方我也不是特别了解。我知道的也是我自己一点点看node-webkit积累的，就比如这个小小的教程里面很多东西不用那些库也都可以实现。实现一个东西不一定很复杂功能到了就OK了。  

这里有本地库的详细介绍：[https://github.com/rogerwang/node-webkit/wiki/Native-UI-API-Manual](https://github.com/rogerwang/node-webkit/wiki/Native-UI-API-Manual)大家可以自己看看。  

其实很多东西node-webkit都有说明，不过很多地方还是要自己一点点的学习积累。  

欢迎大家批评指正，我会虚心接受。