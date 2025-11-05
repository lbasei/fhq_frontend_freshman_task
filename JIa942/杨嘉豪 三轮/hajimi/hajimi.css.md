html {
  .page {
    display: none;
  } /*所有页面默认不显示先*/
  .page.show {
    display: block;
  } /*页面显示条件*/

  button {
    padding: 6px;
    margin: 10px;
    cursor: pointer; /*光标样式改为手*/
  }
  .item {
    margin: auto;
  }
  .collectbtn {
    color: aqua;
    margin-left: 20px;
    cursor: pointer;
  }
  font-size: 10px;
  font-family: "Open Sans", sans-serif;
  background-color: #54a6d9;

  ol {
    width: 200px;
    padding: 20px;
    border: 2px solid black;
    border-radius: 6px;
    position: absolute;
    right: 1%;
    top: 40%;

    list-style-position: inside; /* 序号显示在方框内部 */
    margin: 0; /* 清除默认外边距 */
  }
  ol li {
    margin: auto;
    padding-left: 10px;
  }
  ol li a {
    text-decoration: none; /* 去除默认下划线 */
    transition: color 0.3s; /* 颜色过渡动画 */
    font-size: 12px;
  }
  .right {
    width: 200px;
    padding: 20px;
    border: 2px solid black;
    border-radius: 6px;
    position: absolute;
    right: 1%;
    top: 80%;

    list-style-position: inside; /* 序号显示在方框内部 */
    margin: 0; /* 清除默认外边距 */
  }
}

h1 {
  font-size: 60px;
  text-align: center;
}

p,
li {
  font-size: 16px;
  line-height: 2;
  letter-spacing: 2px;
  color: pink;
}

p.qwe {
  font-size: 30px;
  line-height: 2;
  letter-spacing: 2px;
  color: red;
  text-align: center;
}
p.qaz {
  font-size: 20px;
  line-height: 1;
  letter-spacing: 3px;
  color: #9654d9;
  text-align: center;
}

body {
  width: 1100px;
  margin: 0 auto;
  background-color: #ff9501;
  padding: 0 20px 20px 20px;
  border: 5px solid black;
  position: relative;
  /* 当一个元素（这里是 body）被设置为 position: relative 时，它会成为其内部绝对定位元素（这里是 ol）的参考容器。
若 body 没有设置 position: relative，那么 ol 的 position: absolute 会以 ** 浏览器视口（整个页面的窗口）** 为参考进行定位，这很容易导致定位逻辑混乱，比如超出布局预期。
当 body 设置了 position: relative 后，ol 的 right、top 等定位属性就会以 body 的 ** 边框盒（包括宽度、padding、border）** 为基准来计算，从而让 ol 的定位更可控，能精准地在 body 相关区域内布局。 */
  min-height: 130vh; /* 150vh = 视口高度的1.5倍，可调整数值 */
}
h1 {
  margin: 0;
  padding: 20px 0;
  color: #00539f;
  text-shadow: 3px 3px 1px black;
}
img {
  display: block;
  margin: 0 auto;
}
img {
  width: 600px;
}
a {
  font-size: 20px;
  display: block;
  text-align: center;
}
.binglie {
  display: flex; /* 核心：启用弹性布局，子元素水平排列 */
  gap: 15px;
  align-items: center; /* 垂直方向居中对齐（防止高低不一） */
  padding: 10px 0;
}
h3 {
  font-size: 24px;
  color: blanchedalmond;
  margin: auto;
}
