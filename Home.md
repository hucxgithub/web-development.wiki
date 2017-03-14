<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>翻转</title>
<style type="text/css">
*{
	margin: 0;
	padding: 0;
}
.rt-box{
    -webkit-perspective: 1000;
	position: relative;
	float: left;
	margin: 10px;
}
.rt-box div{
	position: absolute;
	top: 0;
	left: 0;
	width: 250px;
	height: 180px;
	border-radius: 5px;
	box-shadow: 0 0 10px #000;
}
.rt-box-one{
	z-index: 1;
	transition: transform .3s linear,opacity .1s .3s linear;
}
.rt-box-two{
	opacity: 0;
	transform: scale(0.5) rotateX(-90deg);
	transition: transform .3s .3s linear,opacity .1s .3s linear;
}
.rt-box:hover .rt-box-one{
	opacity: 0;
	transform: scale(0.5) rotateX(90deg)
}
.rt-box:hover .rt-box-two{
	opacity: 1;
	transform: scale(1) rotateX(0)
}
.rt-box .a{
	opacity: 1;
	transition: transform .3s linear,opacity .1s .3s linear;
}
.rt-box .b{
	opacity: 1;
	transition: transform .3s .3s linear,opacity .1s .3s linear;
}
</style>
</head>
<body>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>
<div class="rt-box">
	<div class="rt-box-one">第一个</div>
	<div class="rt-box-two">第二个</div>
</div>




<script type="text/javascript" src="../js/jquery.min.js"></script>
<script type="text/javascript">

/*$(".rt-box").mouseenter(function(){
	$(this).children(".rt-box-two").addClass("a");
	$(this).children(".rt-box-one").addClass("b");
})
$(".rt-box").mouseleave(function(){
	$(this).children(".rt-box-two").removeClass("a");
	$(this).children(".rt-box-one").removeClass("b");
})*/

(function(){
	$.fn.extend({
		//插件名字
		hcx_toggleScale:function(options){
			//设置基本默认参数
			var defaults={
				w:200,
				h:160,
				bg:["#57229F","#629CA3"]
			};

			var options=$.extend(defaults,options);
			return this.each(function(){
				var o=options;
				var box=$(this);
				var div1=box.find("div").first();
				var div2=box.find("div").last();
				box.css({width:o.w,height:o.h})
				div1.css({width:o.w,height:o.h,background:o.bg[0]});
				div2.css({width:o.w,height:o.h,background:o.bg[1]});

				//添加鼠标移入事件
				box.mouseenter(function(){
					div2.addClass("a")
					div1.addClass("b")
				})

				//添加鼠标移出事件
				box.mouseleave(function(){
					div2.removeClass("a")
					div1.removeClass("b")
				})
			}) 
		}
	})

})($)
$(".rt-box").hcx_toggleScale({width:220,height:200})

</script>


</body>
</html>
