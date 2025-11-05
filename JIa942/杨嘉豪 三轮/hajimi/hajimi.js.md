let allsongs = [
  { id: 1, name: "哈基米原版", singer: "未知", isFavorite: false },
  { id: 2, name: "哈基山的基米美如水", singer: "二创作者", isFavorite: false },
  { id: 3, name: "哈雪大冒险", singer: "二创作者", isFavorite: false },
  { id: 4, name: "跳楼基", singer: "二创作者", isFavorite: false },
  { id: 5, name: "哈基米：Billie Jean", singer: "二创作者", isFavorite: false },
  { id: 6, name: "哈牛魔哈", singer: "二创作者", isFavorite: false },
  { id: 7, name: "不再曼波", singer: "二创作者", isFavorite: false },
  { id: 8, name: "哈基米交响曲", singer: "音乐区UP主", isFavorite: false },
  { id: 9, name: "哈基米×恋爱告急", singer: "二创混剪", isFavorite: false },
  { id: 10, name: "魔性哈基米蹦迪版", singer: "DJ改编", isFavorite: false },
  { id: 11, name: "哈基米钢琴独奏", singer: "乐器区UP主", isFavorite: false },
  { id: 12, name: "哈基米×孤勇者", singer: "合唱改编", isFavorite: false },
  { id: 13, name: "日语原版哈基米", singer: "原曲歌手", isFavorite: false },
  { id: 14, name: "哈基米古风改编", singer: "古风UP主", isFavorite: false },
  {
    id: 15,
    name: "哈基米电子音乐Remix",
    singer: "电音制作人",
    isFavorite: false,
  },
  { id: 16, name: "哈基米×原神", singer: "游戏二创", isFavorite: false },
  { id: 17, name: "哈基米阿卡贝拉版", singer: "人声合唱团", isFavorite: false },
  { id: 18, name: "哈基米摇滚版", singer: "摇滚乐队", isFavorite: false },
  { id: 19, name: "可爱到犯规的哈基米", singer: "萌系UP主", isFavorite: false },
  { id: 20, name: "哈基米×咒术回战", singer: "动漫二创", isFavorite: false },
  { id: 21, name: "哈基米大提琴版", singer: "古典乐器UP主", isFavorite: false },
  { id: 22, name: "哈基米搞笑改编", singer: "搞笑区UP主", isFavorite: false },
  { id: 23, name: "哈基米×七里香", singer: "旋律混剪", isFavorite: false },
  { id: 24, name: "哈基米DJ慢摇版", singer: "慢摇制作人", isFavorite: false },
  { id: 25, name: "哈基米童声版", singer: "童声合唱团", isFavorite: false },
  { id: 26, name: "哈基米×鬼灭之刃", singer: "动漫二创", isFavorite: false },
  { id: 27, name: "哈基米吉他指弹", singer: "吉他UP主", isFavorite: false },
  { id: 28, name: "哈基米搞怪变声版", singer: "变声UP主", isFavorite: false },
  { id: 29, name: "哈基米×卡路里", singer: "女团风改编", isFavorite: false },
  { id: 30, name: "哈基米纯音乐版", singer: "纯音乐制作人", isFavorite: false },
  { id: 31, name: "哈基米×海贼王", singer: "动漫二创", isFavorite: false },
  { id: 32, name: "哈基米古筝版", singer: "民乐UP主", isFavorite: false },
  { id: 33, name: "哈基米硬核说唱改编", singer: "说唱UP主", isFavorite: false },
  { id: 34, name: "哈基米×小幸运", singer: "抒情混剪", isFavorite: false },
  { id: 35, name: "哈基米爵士版", singer: "爵士乐队", isFavorite: false },
  { id: 36, name: "哈基米×哆啦A梦", singer: "童年向二创", isFavorite: false },
  { id: 37, name: "哈基米小提琴版", singer: "小提琴UP主", isFavorite: false },
  { id: 38, name: "哈基米沙雕改编", singer: "沙雕UP主", isFavorite: false },
  { id: 39, name: "哈基米×光年之外", singer: "高音改编", isFavorite: false },
  {
    id: 40,
    name: "哈基米 ambient 氛围版",
    singer: "氛围音乐制作人",
    isFavorite: false,
  },
  { id: 41, name: "哈基米×火影忍者", singer: "动漫二创", isFavorite: false },
  { id: 42, name: "哈基米扬琴版", singer: "民乐UP主", isFavorite: false },
  { id: 43, name: "哈基米喊麦版", singer: "喊麦UP主", isFavorite: false },
  { id: 44, name: "哈基米×体面", singer: "伤感风改编", isFavorite: false },
  { id: 45, name: "哈基米蓝调版", singer: "蓝调歌手", isFavorite: false },
  { id: 46, name: "哈基米×宝可梦", singer: "动漫二创", isFavorite: false },
  { id: 47, name: "哈基米手风琴版", singer: "手风琴UP主", isFavorite: false },
  { id: 48, name: "哈基米土味改编", singer: "土味UP主", isFavorite: false },
  { id: 49, name: "哈基米×起风了", singer: "治愈系改编", isFavorite: false },
  { id: 50, name: "哈基米终极混音版", singer: "混音UP主", isFavorite: false },
];

let csongs = [];
var i = 50;
function showpage(pageId) {
  document.querySelectorAll(".page").forEach((page) => {
    page.classList.remove("show");
  });
  document.getElementById(pageId).classList.add("show");
}
function renderMainList() {
  let list1 = "";
  allsongs.forEach((song) => {
    list1 += `<div class="item">
    ${song.name} - ${song.singer}
    <span class="btn" onclick="addcollectsongs(${
      song.id
    })" style="cursor: pointer">
     ${song.isFavorite ? "★ 已收藏" : "☆ 收藏"}
    </span>

    </div>`;
  });

  document.getElementById("mlist").innerHTML = list1;
}

function renderCollectionList() {
  let list2 = "";
  if (csongs.length === 0) {
    list2 = "你还没有收藏歌曲哦，快去主页面找找看吧！";
  } else {
    csongs.forEach((song) => {
      list2 += `<div class="item">
        ${song.name} - ${song.singer}
        <span class="btn" onclick="removecollectsongs(${song.id})" style="cursor: pointer">
        ★ 取消收藏
        </span>
        </div>`;
    });
  }
  document.getElementById("clist").innerHTML = list2;
}

function addcollectsongs(id) {
  let song = allsongs.find((s) => s.id === id);
  if (!song) return;

  song.isFavorite = !song.isFavorite; // 切换状态

  // 更新收藏列表：如果已收藏则添加，否则移除
  if (song.isFavorite) {
    csongs.push(song);
  } else {
    csongs = csongs.filter((s) => s.id !== song.id);
  }

  // 重新渲染两个页面（保持数据同步）
  renderMainList();
  renderCollectionList();
}
function removecollectsongs(id) {
  csongs = csongs.filter((s) => s.id !== id);
  let song = allsongs.find((s) => s.id === id);
  song.isFavorite = !song.isFavorite;
  renderMainList();
  renderCollectionList();
}
renderMainList();
renderCollectionList();

function addNewSong() {
  const nameInput = document.getElementById("songName");
  const singerInput = document.getElementById("songSinger");

  if (!nameInput || !singerInput) {
    alert("请输入歌曲名和歌手名！");
    return; // 不执行后续操作
  } else {
    i += 1;
    allsongs.push({
      id: i,
      name: nameInput.value,
      singer: singerInput.value,
      isFavorite: false,
    });
    renderMainList();

    // 清空输入框
    nameInput.value = "";
    singerInput.value = "";
  }
}

//   添加歌曲功能
function searchSongs() {
  let list3 = "";
  const keyword = document.getElementById("searchInput").value;

  const filteredSongs = allsongs.filter((song) => {
    // 检查歌曲名或歌手名是否包含关键词
    return song.name.includes(keyword) || song.singer.includes(keyword);
  });
  if (filteredSongs.length === 0) {
    alert("未找到匹配的歌曲，请尝试其他关键词！");
  }
  filteredSongs.forEach((song) => {
    list3 += `<div class="item">
        ${song.name} - ${song.singer}
        </div>`;
  });
  document.getElementById("searchList").innerHTML = list3;

  //   搜索功能
}

function randomSong() {
  const randomIndex = Math.floor(Math.random() * allsongs.length);
  const song = allsongs[randomIndex];
  alert(`今日真命天基是：${song.name} - ${song.singer}`);
}
