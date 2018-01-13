## 摘要
组件封装好比函数封装，哪些属性可以暴露，那些需要在内部使用，都需要思考，组件便于重复利用。
1. 入场动画
2. 触底滚动加载数据
3. Number
4. 待办事项
## 入场动画
入场动画代码主要在这里
```
<transition name="loading">
      <loading v-show="showLoading"></loading>
    </transition>
```

*transition*参考[进入/离开 & 列表过渡](https://cn.vuejs.org/v2/guide/transitions.html)
demo 都在[codepen](https://codepen.io/collection/nqRWeG/)
动画封装在*loading*组件中：


动画运行
- *mounted*钩子函数运行，属性*positionY*一直变化，背景样式也一直变化，使用雪碧图*icon_loading.png*来显示动画场景中的图片
```
<div class="load_img" :style="{backgroundPositionY: -(positionY%7)*2.5 + 'rem'}">
	    </div>
....
 mounted () {
        this.timer = setInterval(() => {
          //一直循环运行
          this.positionY++
        }, 600)
      },
....
 	@keyframes load{
		0%   {transform: translateY(0px);}
		50%  {transform: translateY(-50px);}
		100% {transform: translateY(0px);}
	}
 .load_img{
    	@include wh(100%, 100%);
    	background: url('~/assets/images/icon_loading.png') no-repeat 0 0; 
    	background-size: 2.5rem auto;
    	transform: translateY(0px);
    	animation: load .6s infinite ease-in-out; //使用load动画
    	position: relative;
    	z-index: 11;
    }
```
- 动画下面的椭圆形背景随之变化
```
<svg class="load_ellipse" xmlns="http://www.w3.org/2000/svg" version="1.1">
			<ellipse cx="26" cy="10" rx="26" ry="10" style="fill:#ddd;stroke:none;"></ellipse>
</svg>
....
	@keyframes ellipse{
		0%   {transform: scale(1);}
		50%  {transform: scale(0.3);}
		100% {transform: scale(1);}
	}
	.load_ellipse{
		position: absolute;
		@include wh(2.6rem, 2rem);
		top: 2.2rem;
        left: 0.2rem;
		z-index: 10;
		animation: ellipse .6s infinite ease-in-out;
	}
```
- beforeDestroy
*beforeDestroy*在组件被卸载，如页面跳转之后，就会被调用,清理掉timer，防止内存占用。
```
 beforeDestroy () {
        console.log('beforeDestroy in ')
        clearInterval(this.timer)
      }
```




## 触底滚动加载数据
触底加载数据作为一个[指令](https://cn.vuejs.org/v2/guide/custom-directive.html)来处理在mixin.js里面
```
export const loadMore = {
  directives: {
    'load-more': {
      bind: (el, binding) => {
        let windowHeight = window.screen.height
        let height
        let setTop
        let paddingBottom
        let marginBottom
        let requestFram
        let oldScrollTop
        let scrollEl
        let heightEl
        let scrollType = el.attributes.type && el.attributes.type.value
        let scrollReduce = 2
        if (scrollType === 2) {
          scrollEl = el
          heightEl = el.children[0]
        } else {
          scrollEl = document.body
          heightEl = el
        }

        el.addEventListener('touchstart', () => {
          height = heightEl.clientHeight
          setTop = el.offsetTop
          paddingBottom = getStyle(el, 'paddingBottom')
          marginBottom = getStyle(el, 'marginBottom')
        }, false)

        el.addEventListener('touchmove', () => {
          loadMore()
        }, false)

        el.addEventListener('touchend', () => {
          oldScrollTop = scrollEl.scrollTop
          moveEnd()
        }, false)

        const moveEnd = () => {
          requestFram = requestAnimationFrame(() => {
            if (scrollEl.scrollTop !== oldScrollTop) {
              oldScrollTop = scrollEl.scrollTop
              moveEnd()
            } else {
              cancelAnimationFrame(requestFram)
              height = heightEl.clientHeight
              loadMore()
            }
          })
        }

        const loadMore = () => {
          if (scrollEl.scrollTop + windowHeight >= height + setTop + paddingBottom + marginBottom - scrollReduce) {
            binding.value()
          }
        }
      }
    }
  }
}

```

## Number
```<span v-if="Number(item.distance)">``` 这里```Number()``` 可以参考[MDN](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number) Number是一个全局对象，类似java的基本类型的包装类。
Number也有一些全局方法，比如```Number.NaN()```
类推也有[Boolean](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Boolean有助于条件判断。

## 待办事项
- [X] 入场动画
- [ ] 触底加载数据