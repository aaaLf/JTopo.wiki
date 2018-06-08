# 1.给scene添加网格坐标

示例图：
![](https://raw.githubusercontent.com/wiki/aaalf/JTopo/GIF.gif)

原理：
左右，上下拖拽时候，网格会跟随着移动，主要涉及到偏移量的取余数，再加上本身动画效果，就有了网格像是左右上下移动

代码:

           ` var drawGrid =function(context,stepX, stepY, lineWidth, color,scene){
                //绘制坐标数字
                function drawText(x,y,text,rotate){
                    context.font="16px Arial";
                    context.fillStyle=color
                    context.textAlign="center";
                    context.fillText(text,x,y);
                }
                context.save();

                var scaleX = scene.scaleX;
                var scaleY = scene.scaleY;
                var translateX = scene.translateX;
                var translateY = scene.translateY;
                var sw = scene.stage.canvas.width,
                    sh = scene.stage.canvas.height,
                    d = sw / scaleX / 2,
                    e = sh / scaleY / 2;
                translateX=translateX + d - d * scaleX;//主要考虑缩放后位置的偏移
                translateY=translateY + e - e * scaleY;

                //Y轴绘制线条
                for(var i = 0; i < stage.height; i += stepY){
                    //绘制线
                    context.beginPath();
                    context.lineWidth = lineWidth;
                    context.strokeStyle = color;
                    context.setLineDash([2, 2]);
                    context.moveTo(0, i+(translateY%stepY));
                    context.lineTo(stage.width,i+(translateY%stepY));
                    context.stroke();
                    context.closePath();
                    //绘制刻度
                    context.beginPath();
                    context.lineWidth = lineWidth+1;
                    context.setLineDash([0, 0]);
                    context.moveTo(0, i+(translateY%stepY));
                    context.lineTo(10,i+(translateY%stepY));
                    context.stroke();
                    context.closePath();
                    drawText(30,6+i+(translateY%stepY),Math.round(i-translateY+(translateY%stepY)));
                }

                //Y轴绘制线条
                for(var i = 0; i < stage.width; i += stepX){
                    context.beginPath();
                    context.lineWidth = lineWidth;
                    context.strokeStyle = color;
                    context.setLineDash([2, 2]);
                    context.moveTo(i+(translateX%stepX), 0);
                    context.lineTo(i+(translateX%stepX), stage.height);
                    context.stroke();
                    context.closePath();

                    context.beginPath();
                    context.lineWidth = lineWidth+1;
                    context.setLineDash([0, 0]);
                    context.moveTo(i+(translateX%stepX), 0);
                    context.lineTo(i+(translateX%stepX), 10);
                    context.stroke();
                    context.closePath();
                    drawText(i+(translateX%stepX),30,Math.round(i-translateX+(translateX%stepX)));

                }
                context.restore();
            }
            //绘制背景
            scene.paintBackgroud = function(g){
                drawGrid(g,60, 60, 1, '#625840',this.stage);
            }`

还未完成的:
 Y轴刻度值被掩盖后不是很清楚，应该将值旋转一定角度，但是我试了下，没做好，以后考虑补上