## 摘要
组件封装好比函数封装，哪些属性可以暴露，那些需要在内部使用，都需要思考，组件便于重复利用。
1. 入场动画
2. 触底滚动加载数据
## 入场动画
入场动画代码主要在这里
```
<transition name="loading">
      <loading v-show="showLoading"></loading>
    </transition>
```

*transition*参考[进入/离开 & 列表过渡](https://cn.vuejs.org/v2/guide/transitions.html)

## 触底滚动加载数据