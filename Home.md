//本库主要设计为可以是元素进行上下左右的移动
//主要引入对象，对象的属性，
function doMove( obj, attr, dir, dst, endFn ){  
	dir = parseInt(getStyle(obj,attr)) < dst ? dir:-dir;
	clearInterval(obj.timer);
	obj.timer = setInterval(function(){
		var steps = parseInt(getStyle(obj,attr)) + dir;
		if(steps > dst && dir > 0||steps < dst && dir < 0){
			steps = dst;
		}
		obj.style[attr] = steps + 'px';
		if(steps == dst){
			clearInterval(obj.timer);
			endFn&&endFn();
		}
	},30)
	
}
function getStyle(obj,attr){
	return obj.currentStyle?obj.currentStyle[attr]:getComputedStyle(obj)[attr];
}