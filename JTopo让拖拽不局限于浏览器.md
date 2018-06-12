问题：
我们平常做拖拽节点的时候，当拖拽的鼠标超出canvas后，节点的拖拽将不再受控像这样，而且还有个小瑕疵，拖出canvas后松开鼠标后，再次回到canvas，就算鼠标没被点击，节点也会更着跑，像这样
![](https://raw.githubusercontent.com/aaaLf/JTopo/master/GIF1.gif)

实现效果：
![](https://raw.githubusercontent.com/aaaLf/JTopo/master/GIF2.gif)

代码：
把源码里的scene 的mousedownHandler方法修改为如下：

`this.mousedownHandler=function(b){var c=this.toSceneEvent(b);if(this.mouseDown=!0,this.mouseDownX=c.x,this.mouseDownY=c.y,this.mouseDownEvent=c,this.mode==a.SceneMode.normal){this.selectElement(c),(null==this.currentElement||this.currentElement instanceof a.Link||(c.target&&c.target.myType=="map"))&&1==this.translate&&(this.lastTranslateX=this.translateX,this.lastTranslateY=this.translateY)}else{if(this.mode==a.SceneMode.drag&&1==this.translate){return this.lastTranslateX=this.translateX,void (this.lastTranslateY=this.translateY)}this.mode==a.SceneMode.select?this.selectElement(c):this.mode==a.SceneMode.edit&&(this.selectElement(c),(null==this.currentElement||this.currentElement instanceof a.Link||(c.target&&c.target.myType=="map"))&&1==this.translate&&(this.lastTranslateX=this.translateX,this.lastTranslateY=this.translateY))}var _this=this;window.onmousemove=function(e){e.dx=e.screenX-b.screenX;e.dy=e.screenY-b.screenY;var c=_this.toSceneEvent(e);_this.mode==a.SceneMode.normal?null==_this.currentElement||_this.currentElement instanceof a.Link||(c.target&&c.target.myType=="map")?1==_this.translate&&(_this.stage.cursor=a.MouseCursor.closed_hand,_this.translateX=_this.lastTranslateX+c.dx,_this.translateY=_this.lastTranslateY+c.dy):_this.dragElements(c):_this.mode==a.SceneMode.drag?1==_this.translate&&(_this.stage.cursor=a.MouseCursor.closed_hand,_this.translateX=_this.lastTranslateX+c.dx,_this.translateY=_this.lastTranslateY+c.dy):_this.mode==a.SceneMode.select?null!=_this.currentElement?1==_this.currentElement.dragable&&_this.dragElements(c):1==_this.areaSelect&&_this.areaSelectHandle(c):_this.mode==a.SceneMode.edit&&(null==_this.currentElement||_this.currentElement instanceof a.Link||(c.target&&c.target.myType=="map")?1==_this.translate&&(_this.stage.cursor=a.MouseCursor.closed_hand,_this.translateX=_this.lastTranslateX+c.dx,_this.translateY=_this.lastTranslateY+c.dy):_this.dragElements(c))};window.onmouseup=function(){_this.mouseDown=!1;window.onmouseup=null;window.onmousemove=null};e.dispatchEvent("mousedown",c)};`

原理：
我也不是很清楚，一般js事件都是有宿主的，但是当在事件里触发事件，宿主像是从原来的docment,转换为了父事件。从而逃脱浏览器。
