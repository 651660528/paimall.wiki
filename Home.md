<style>
/* 图片切换banner css */
*{
}
.device {
	width: 100%;
	margin:auto;
	position: relative;
}
.display{
	display:inline-block;
}
.swiper-container {
    width: 100%;
    border-bottom: 2px solid #efefef;
}
.content-slide {
	padding: 20px;
	color: #fff;
}
.title {
	font-size: 25px;
	margin-bottom: 10px;
}
.pagination {
	position: absolute;
	left: 0;
	text-align: center;
	bottom:5px;
	width: 100%;
	z-index:5;
}
.swiper-pagination-switch {
    display: inline-block;
    width: 6px;
    height: 6px;
    border-radius: 10px;
    background: #999;
    box-shadow: 0px 1px 2px #555 inset;
    margin: 5px 3px;
    cursor: pointer;
}
.swiper-active-switch {
    background: #fff;
}
.swiper-container {
	position:relative;
	overflow:hidden;
	-webkit-backface-visibility:hidden;
	-moz-backface-visibility:hidden;
	-ms-backface-visibility:hidden;
	-o-backface-visibility:hidden;
	backface-visibility:hidden;
	/* Fix of Webkit flickering */
	z-index:1;
}
.swiper-wrapper {
	position:relative;
	width:100%;
	-webkit-transition-property:-webkit-transform, left, top;
	-webkit-transition-duration:0s;
	-webkit-transform:translate3d(0px,0,0);
	-webkit-transition-timing-function:ease;
	
	-moz-transition-property:-moz-transform, left, top;
	-moz-transition-duration:0s;
	-moz-transform:translate3d(0px,0,0);
	-moz-transition-timing-function:ease;
	
	-o-transition-property:-o-transform, left, top;
	-o-transition-duration:0s;
	-o-transform:translate3d(0px,0,0);
	-o-transition-timing-function:ease;
	-o-transform:translate(0px,0px);
	
	-ms-transition-property:-ms-transform, left, top;
	-ms-transition-duration:0s;
	-ms-transform:translate3d(0px,0,0);
	-ms-transition-timing-function:ease;
	
	transition-property:transform, left, top;
	transition-duration:0s;
	transform:translate3d(0px,0,0);
	transition-timing-function:ease;

	-webkit-box-sizing: content-box;
	-moz-box-sizing: content-box;
	box-sizing: content-box;
}
.swiper-free-mode > .swiper-wrapper {
	-webkit-transition-timing-function: ease-out;
	-moz-transition-timing-function: ease-out;
	-ms-transition-timing-function: ease-out;
	-o-transition-timing-function: ease-out;
	transition-timing-function: ease-out;
	margin: 0 auto;
}
.swiper-slide {
	text-align:center;
	float: left;
	-webkit-box-sizing: content-box;
	-moz-box-sizing: content-box;
	box-sizing: content-box;
        position:relative;
        max-width:100%;
}
/* IE10 Windows Phone 8 Fixes */
.swiper-wp8-horizontal {
	-ms-touch-action: pan-y;
}
.swiper-wp8-vertical {
	-ms-touch-action: pan-x;
}
/* 图片切换banner css */
.temp{
	width: 100%;
}
.temp .head{
	background:url(paimall/images/huisehengtiao.png);
	background-size:100% 100%;
}
.temp .head img{
	height:100%;
	width:100%;
}
.temp .head .one{
	height:25px;
	width:8%;
}
.temp .head .two{
	width:24%;
	height:25px;
	font-size:14px;
	margin-left:10px;
}
.bao-xian{
	min-height:25px
}
.temp .head .two>p{
	line-height:25px;
	margin:0;
	text-align:center;
	font-size:16px;
	letter-spacing:2px;
	color:#fff;
}
.temp .head .three{
	width:66%;
	height:25px;
	float:right;
}
.temp .head .display{
	vertical-align:top;
}
.items{
	width:100%;
	margin:0 auto;
    background-color: #fff;
}
.items .point{
	float:left;
	text-align:center;
	position:relative;
}
.goods{
    width: 95%;
    margin: 0 auto;
    background-color: #efefef;
    padding: 0 2.5%;
}
.goods .head{
	width:100%;
	margin-bottom:50px;
}
.goods .first{
	width:49%;
	float:left;
}
.goods .first:nth-child(2n){
	float:right;
}
.goods .first>div{
	color:#db4a00;
	margin:0 auto;
}
.goods .first .content{
    background-color: #FFF;
    position: relative;
    width: 88%;
    margin: 2% auto;
    padding: 1%;
    -webkit-user-select:none;
 	-webkit-touch-callout:none;
}
.goods .first .content>img{
	max-width:96%;
	margin:2%;
	position:absolute;
}
.goods .first>div>div{
    background-color: #FFF;
    margin: 5px 1px 0px 1px;
    padding: 5px 3px;
    overflow: hidden;
    border-bottom: 4px solid #efefef;
}
.goods .first>div>div>p{
	padding-left:5px;
	font-size:14px;
}
.goods .first-sp{
    font-size: 14px;
	line-height:19px;
    margin: 3px 0 0 0;
    overflow: hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    color: #000;
    height: 38px;
    /* padding-left: 3px; */
    width: 85%;
}
.goods .first>div .p-two{
    color: #db4a00;
    font-size: 16px;
    height: 19px;
    background-color: #fff;
}
.goods .point {
    height: 19px;
    font-size: 12px;
    line-height: 19px;
    color: #666;
    vertical-align:baseline;
}
.goods .right .discountprice{
    text-decoration: line-through;
    display: inline-block;
    height: 19px;
    font-size: 12px;
    line-height: 23px;
    color: #999;
	margin-left:10px;
}
.goods .first>div .p-two span{
	font-size:16px;
	line-height:22px;
}
.goods .second .lie{
    border-bottom: 8px solid #efefef;
    font-size: 0px;
    padding: 10px;
    background-color: #fff;
}
.goods .second .lie>div{
	display:inline-block;
	font-size:12px;
	text-align:;
}
.goods .second .lie .left{
    vertical-align: top;
    border: 1px solid #e1e1e1;
    padding: 2px;
}
.goods .second .lie .left>div{
	position:relative;
	width:96px;
	height:96px;
}
.goods .second .lie .left>div img{
	position:absolute;
}
.goods .second .lie .right{
	width:58%;
	margin-left:10px;
	line-height:20px;
}
.goods .second .lie>div .bao-xian>div{
	display:inline-block;
}
.goods .second .lie>div .bao-xian .bao{
	line-height:19px;
	text-align:center;
	border-radius:5px;
	background-color:#fcb632;
	padding:2px 5px;
	margin:3px 0;
	color:#fff;
}
.goods .second .lie>div .bao-xian p{
	color:#FFF;
}
.goods .second .lie>div .bao-xian .xian{
	width:48px;
	line-height:19px;
	text-align:center;
	border-radius:5px;
	background-color:#b6bf64;
	margin-left:5px;
}
.goods .second .lie .right .one{
	font-size:16px;
	overflow : hidden;
	text-overflow:ellipsis;
	display:-webkit-box;
	-webkit-line-clamp: 2;
	-webkit-box-orient:vertical;
	color:#000;
}
.goods .second .lie .right .two{
	color:#605f5f;
    overflow : hidden;
	text-overflow:ellipsis;
	display:-webkit-box;
	-webkit-line-clamp: 1;
	-webkit-box-orient:vertical;

}
.goods .second .lie .right .three{
    color: #db4a00;
    float: left;
	font-size:16px;
}
.goods .second .lie .right .three em{
	text-decoration:line-through;
}
.ti-kuan{
	width:100%;
	position:relative;
}
.swiper-slide img{
	position:absolute;
}
/*搜索栏开始*/
.search{
	height:30px;
	background-color:#fff;
    border: 7px solid #eee;
    margin-bottom: 5px;
	position:relative;
}
.search>div{
	display:inline-block;
	height:30px;
	line-height:30px;
	font-size:0;
}
.search .one{
	width:35px;
	background-color:#ed500a;
	border-right:5px solid #eee;
	height:30px;
}
.search .one>img{
    max-height: 100%;
    text-align: center;
	margin-left:2.5px;
}
.search  .sou-div{
    position:absolute;
	left:45px;
	right:113px;
}
.search .sou{
width:100%;
    background-color: #fff;
    height: 30px;
    border: 0px solid #eee;
    line-height: 30px;
    vertical-align: top;
}
.search .anniu{
	background-color:#f5b600;
	font-size:14px;
	width:89px;
	float:right;
	color:#fff;
	padding:0 3px;
    border-left:6px solid #eee;
	height:30px;
}
.search .anniu>img{
    width: 15px;
	float:left;
	margin:7px -3px 0 4px;
}
.search .anniu>p{
	width:70px;
	font-size:16px;
	margin-left:3px;
}
.search input{
	outline:none;
	font-size:14px;
}
.search .sou-img{
	margin-right: 110px;
    float: right;
    margin-top: -32px;
    width: 30px;
}
/*搜索结束*/
/*小图标去边距*/
#main div:nth-child(2){
}
#main div:nth-child(3){
	padding:0;
}
/*下方独立导航*/
.footer_nav{
	width:100%;
	position:fixed;
	background:#ffffff;
	border-top:1px solid #c1c1c1;
	z-index:999;
}
.cur{
	color:red;
}
.footer_nav li{
	width:24.5%;
	float:left;
	height:50px;
	text-align:center;
	border-right:1px solid #c1c1c1;
}
.footer_nav li img{
	width:18px;
	margin-top:6px;
}
.footer_nav li:last-child{
	border-right:none;
}
.xia-bottom{
	height:22px;
}
/*弹框*/
.zhezhao{
	width:100%;
	position:fixed;
	top: 0;
	left: 0;
	right:0;
	bottom:0;
	background-color: rgba(0,0,0,0);
	z-index:999;
}
.zhezhao .an{
    width: 120px;
    height: 120px;
    position: absolute;
    z-index: 999;
}
.zhezhao .content{
	width:120px;
	height:120px;
	margin:38% auto 0 auto;
	background-size:100% 100%;
	border-radius:8px;
	min-height:20%;
	position:relative;
	padding:10px;
	background-color: rgba(0,0,0,0.7);
}
.zhezhao p{
	text-align:center;
	color:#fff;
	font-size:16px;
}
.zhezhao .content .bottom{
	width:50%;
	margin:0 auto;
	position:absolute;
	bottom:30px;
	left:25%;
	text-align:center;
}
.huatong{
    margin: 8px auto 10px auto;
    width: 45px;
}
.huatong>img{
    width:100%;
}
</style>
<div id="main">
    <div class="temp" style="display:none">
        <div class="head" style="display:none">
            <div class="two display">
                <p></p>
            </div>
        </div>
        <div class="search" style="display:none"><!--搜索-->
            <div class="one">
                <input x-webkit-speech style="display:none" />
                <img src="paimall/images/ht.png">
            </div>
			<div class="sou-div">
                <input class="sou" placeholder="  输入商品名称" >
            </div>
            <div class="anniu">
                <p class="display">开始搜索</p>
                <img class="display" src="paimall/images/sousuo.png">
            </div>
        </div>
    
        <div class="items" style="display:none"> 
        <!--banner切换图开始-->
            <div class="goodsDetails_banner" style="display:none;">
                <div class="device">
                    <div class="swiper-container">
                      <div class="swiper-wrapper">
                           
                      </div>
                    </div>
                    <div class="pagination"></div>
                </div>
            </div>
        </div>
        
        <div class="goods" style="display:none">
            <div class="first" style="display:none">
                <div class="left">
                    <div>
                        <div class="content position">
                            <img alt="" val="" aspect="1"/>
                        </div>
                        <p class="first-sp"></p> 
                        <p class="xia-bottom">价格：￥<span class="minprice">0</span>~<span class="maxprice">0</span></p>
                        
                    </div>
                </div>
                <div style="clear:both;"></div>
            </div>
            <div class="second" style="display:none;"><!--second模版-->
                <div class="lie">
                    <div class="left">
                        <div class="shi-img position">
                            <img alt="" val="" aspect="1"/>
                        </div>
                    </div>
                    <div class="right">
                        <p class="one"></p> 
                        <p class="two"></p>
                        <div class="bao-xian">
                            <div class="bao" style="display:none;"><!--xian-->
                            </div>
                        </div>
                        <p class="three">
                            ￥<span class="minprice">0</span>~
                            <span class="maxprice">0</span>
                           <!-- <span class="discountprice"></span>-->
                        </p>
                    </div>
                </div>
                <div style="clear:both;"></div>
            </div>
        </div>
    </div>
</div>

<div style="text-align:center;color:#fff;margin:25px 0 70px 0;font-size:9px;color:#999">
    <p>@云仓技术支持</p>
</div>
<div class="footer_nav">
    <ul>
        <li data="main" class="cur">
            <span><img src="paimall/images/order_icon_6.2.png"  alt=""/></span>
            <p>首页</p>
        </li>
        <li data="all">
            <span><img src="paimall/images/order_icon_7.png"  alt=""/></span>
            <p>全部商品</p>
        </li>
        <li data="cart">
            <span><img src="paimall/images/order_icon_8.png"  alt=""/></span>
            <p>购物车</p>
        </li>
        <li data="orderCenter">
            <span><img src="paimall/images/order_icon_9.png"  alt=""/></span>
            <p>个人中心</p>
        </li>
    </ul>
</div>
<div class="zhezhao yuyin" style="display:none">
	<div class="content">
	    <div class="an"></div>
		<div class="huatong">
			<img class="ht" src="paimall/images/yuyinbaise.png">
			<img class="gif-ht" style="display:none;" src="paimall/images/yuyin1.gif">
		</div>
		<p>长按说话</p>
	</div>
</div>
<script src="js/idangerous.swiper.min.js"></script>
<script type="text/javascript">
    var tempList = {};
    function initList(){
		$.ask('shop/ajaxtmallsetuplist.ashx',{},function(data){

			tempList = data.refinfo;
			for (var i in tempList)
			{
				var ii = tempList[i];
				var html = $('.temp:last').clone();
				var $this = $('.temp:last');
				if(ii.title1show == 1) $this.find('.head').show().find('p').text(ii.title1);
				if(ii.url) $this.find('.head').attr('data-url',unescape(ii.url)).off().on('click',function(){
					window.location.href=$(this).attr('data-url');
				});

				
				if(ii.temp == 'search') 
				{
					$this.find('.search').show().attr('data',i).siblings('.goods,.items').remove();
					$this.find('.anniu').click(function(){
						var keyStr = $(this).siblings('input.sou').val();
						if(!keyStr) return;
						changePage('search',encodeURIComponent(encodeURIComponent(keyStr)));
					});
					$this.find('.one').click(function(){
						$('.yuyin').show();
					});
				}
				if(ii.temp == 'items') $this.find('.items').show().attr('data',i).siblings('.goods,.search').remove();
				if(ii.temp == 'goods') $this.find('.goods').show().attr('data',i).siblings('.items,.search').remove();
				$this.show();
				$('#main').append(html);
			}
			$('.items:visible').each(function(){
			    getInfo.call($(this));
			});
			$('.goods:visible').each(function(){
				getGoods.call($(this));
			});
		});
	}
    function getInfo(){
		var id = this.attr('data');
		var cols = tempList[id]['cols'];
		var data = tempList[id]['data'];
		if(cols == 0){//图片滚动切换
			this.find('.goodsDetails_banner').show();	
			this.find('.swiper-container').addClass('swiper-container'+id);
			this.find('.pagination').addClass('pagination'+id);
			for (var i in data)
			{
				var ii = data[i];
			    var html = '<div class="swiper-slide ti-kuan position">';
				if(ii.url) html += '<a href="'+unescape(ii.url)+'">';
				html += '<img alt="'+ii.alt+'" val="'+ii.img+'" aspect="2">';
				if(ii.url) html += '</a>';
				html += '</div>';
			    this.find('.swiper-wrapper').append(html);
				
			}
			var mySwiper = new Swiper('.swiper-container'+id,{
				pagination: '.pagination'+id,
				loop:true,
				grabCursor: true,
				paginationClickable: true
			})
			setInterval(function(){mySwiper.swipeNext();},3000);
		}
		else
		{
			this.find('.goodsDetails_banner').remove();
			for (var i in data)
			{   
				var ii = data[i];
				var html = '<div class="point position" data="'+ii.id+'">';
				if(ii.url) html += '<a href="'+unescape(ii.url)+'">';
				html += '<img alt="'+ii.alt+'" val="'+ii.img+'">';
				if(ii.url) html += '</a>';
				html += '</div>';
				this.append(html);
				
				i = Number(i);
				if((i+1)%cols==0){
					this.append('<div style="clear:both;"></div>');
				};
			};
			this.append('<div style="clear:both;"></div>');

			this.find('.point').css({'width':(100/cols)+'%'});
		}
		imgLoad();
		
	}
	function getGoods(){
		var id = this.attr('data');
		var cols = tempList[id]['cols'];
		var data = tempList[id]['data'];
		(cols==2) ? this.find('.second').remove() :this.find('.first').remove();
		for(var i in data)
		{
			var ii = data[i];
			if(cols==2){
				var $this = this.find('.first:last');
				var html = $this.clone();
				$this.find('.content img').attr('alt',ii.alt);
				$this.find('.content img').attr('val',ii.img1);
				$this.find('.first-sp').text(ii.spmc);
				$this.find('.minprice').text(ii.minprice);
				$this.find('.maxprice').text(ii.maxprice);
				$this.find('.discountprice').text(ii.discountprice);
				$this.find('.point').html('+'+ii.point+'积分').show();
				if(ii.point == 0){
					$this.find('.point').hide();
				}
				
			}
			else{
				var $this = this.find('.second:last');
			    var html = $this.clone();
				if (ii.hdzc > 0) $this.find('.bao').text(hdzc[ii.hdzc]).show();			
				$this.find('.shi-img img').attr('alt',ii.alt);//图片alt
				$this.find('.shi-img img').attr('val',ii.img1);//图片
				$this.find('.one').text(ii.spmc);//主标题
				$this.find('.two').text(ii.bt);//副标题
				$this.find('.minprice').text(ii.minprice);
				$this.find('.maxprice').text(ii.maxprice);
				$this.find('.discountprice').text(ii.discountprice);
				if(ii.point == 0){
					$this.find('.point').hide();
				}
				$this.find('.point').html('+'+ii.point+'积分').show;	
				$this.find('.three em').text(ii.jg);//价格
					
			}
			$this.show().attr('data-id',ii.spid).off().on('click',function(){
				changePage('goodsDetails',$(this).attr('data-id'));
			});		
			if((i-1)%cols==0){
				this.append('<div style="clear:both;"></div>');
			};	
			this.append(html);		
		}
		this.append('<div style="clear:both;"></div>');
		imgLoad();
	}
    $(document).ready(function(){
		initList();
		$('.footer_nav').fixedbottom();
		$('.footer_nav li').on('click',function(){
			if($(this).attr('data')) 
			{
				var data = $(this).attr('data');
				changePage($(this).attr('data'));
			}
		});	
		
		$(".zhezhao .an").on('touchstart',function(e){
			$('.ht').hide();
			$('.gif-ht').show();
			wx.startRecord();
		});
		$(".zhezhao .an").on('touchend',function(e){
			$('.ht').show();
			$('.gif-ht').hide();
			$('.yuyin').hide();
			wx.stopRecord({
				success: function (res) {					
					var localId = res.localId;
					wx.translateVoice({
						localId: localId, // 需要识别的音频的本地Id，由录音相关接口获得
						isShowProgressTips: 1, // 默认为1，显示进度提示
						success: function (res) {
							var str = res.translateResult;
							var regex = /[^\u4e00-\u9fa5\w]/g;
							str =str.replace(regex,"")
							changePage('search',encodeURIComponent(encodeURIComponent(str))); // 语音识别的结果
						}
					});
				}
			});
		});
	});
</script>