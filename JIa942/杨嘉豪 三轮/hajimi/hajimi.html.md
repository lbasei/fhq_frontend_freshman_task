<!DOCTYPE html>
<html lang="en-US">
  <head>
    <link href="hajimi.css" rel="stylesheet" />
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>死了都要哈</title>
  </head>
  -
  <body>
    <h1>哈基米金曲</h1>
    <img src="images/OIP-C.jpg" alt="哈基米" />
    <ol>
      <p style="text-align: center">站主推荐👇</p>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1vgYVzfEuF/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----哈基山的基米美如水----</a
        >
      </li>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1gQetekE5P/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----哈雪大冒险----</a
        >
      </li>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1N3PpezEpv/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----跳楼基----</a
        >
      </li>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1fJSEY1E7h/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----不再曼波----</a
        >
      </li>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1JPxxe4Ejn/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----哈基米：Billie Jean----</a
        >
      </li>
      <li>
        <a
          href="https://www.bilibili.com/video/BV1E2jGztEYh/?spm_id_from=333.337.search-card.all.click&vd_source=93526d4b49d9e81a7ae844c1258f4d39"
        >
          ----哈牛魔哈----</a
        >
      </li>
    </ol>
    <p id="demo"></p>
    <div class="right">
      <p class="qwe">本月新星:</p>
      <p class="qaz"><a href="https://space.bilibili.com/1593075075?spm_id_from=333.337.0.0">初小晓Dawn</a></p> <p class="qaz"><a href="https://space.bilibili.com/646248147?spm_id_from=333.337.0.0">慎啸</a></p>
      
    </div>
    <script src="scripts/main.js"></script>
  </body>
  <body>

    <div style="text-align: center">
        <h3>哈基人不知道今天听哪首哈基乐？点击随机抽取一首吧！</h3>
        <button onclick="randomSong()" style="border-radius: 12px;">🎲今日真命天基
      </div>
     
      <div style="text-align: center">
        <h3>搜索歌曲&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; </h3>
        <input type="text" id="searchInput" value="请输入歌曲名或歌手名" style="border-radius: 12px;" onclick="this.value = ''"/>
        <button onclick="searchSongs()" style="border-radius: 90px;">🔍搜索</button>
        <div id="searchList" style="font-size: 18px; margin: 20px 0"></div>
      </div>
      
      <div class="add-song">
        <h3>添加新歌曲</h3>
        <input type="text" id="songName" value="请输入歌曲名" onclick="this.value = ''"/>
        <input type="text" id="songSinger" value="请输入歌手名"onclick="this.value = ''" />
        <button onclick="addNewSong()">添加到列表</button>
      </div>
    
    <button class="1" onclick="showpage('mp')">所有歌曲</button>
    <button class="1" onclick="showpage('cp')">我的收藏</button>
    
      <div id="mp" class="page">
        <h2>所有歌曲</h2>
        <div id="mlist" style="font-size: 18px; margin: 20px 0"></div>
      </div>

      <div id="cp" class="page">
        <h2>我的收藏</h2>
        <div id="clist" style="font-size: 18px; margin: 20px 0">
          你还没有收藏歌曲哦，快去主页面找找看吧！
        </div>
      </div>


    

    <script src="hajimi.js"></script>
  </body>
</html>
