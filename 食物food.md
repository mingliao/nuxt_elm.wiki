## 摘要
这个页面样式可以参考，好好写一下。
点击排序的时候，*transition*切换。
## 渲染图
![](https://note.youdao.com/yws/public/resource/25a314442a4ca732e2b3d617b1c6d2ca/xmlnote/738CE8D1A87F496C96A44CBB44628409/22700)
![](https://note.youdao.com/yws/public/resource/25a314442a4ca732e2b3d617b1c6d2ca/xmlnote/599B86529CFF465FBA25D5CED21BE48A/22702)
## 知识点
- 排序箭头反转
```
 <svg width="10" height="10" xmlns="http://www.w3.org/2000/svg" version="1.1" class="sort_icon">
                <polygon points="0,3 10,3 5,8"/>
              </svg>

 .sort_icon {
      transition: all .3s; //动画效果
    }
 .choose_type{
    .sort_item_container{
      .sort_icon{
        transform: rotate(180deg); //对svg使用这个样式，不需要用多个svg替换。
        fill:$blue;
      }
    }
  }
```