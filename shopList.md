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

再好好看下*loading*的写法


## 触底滚动加载数据

## Number
```<span v-if="Number(item.distance)">``` 这里```Number()``` 可以参考[MDN](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number) Number是一个全局对象，类似java的基本类型的包装类。
Number也有一些全局方法，比如```Number.NaN()```
类推也有[Boolean](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Boolean有助于条件判断。

## 待办事项
- [ ] 入场动画