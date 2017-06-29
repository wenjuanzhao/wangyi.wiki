# 首页

## IndexBanner  

indexBanner显示的banner利用swipe插件  直接为其中的img标签的src属性赋值  src数据来源  /banner

## Links

自定义的菜单  私人FM、每日歌曲推荐、云音乐热歌榜  点击会（云音乐热歌榜）跳转到 http://localhost:8080/#/rankingList

##SongList

点击推荐歌单（SongList） 跳转到id对应的歌单   点击的时候传递的是id

##MusicList

根据id来显示歌单的列表

   this.songListInfo=res.data.playlist   //歌单的名字
   this.creator=res.data.playlist.creator  //歌单的制作者
   this.tracks=res.data.playlist.tracks   //歌单里边的每一首歌




