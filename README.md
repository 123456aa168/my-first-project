#我的第一个项目
这是我自己写的一个简单石头剪刀布网页游戏，使用 HTML 和 JavaScript。链接：这里粘贴仓库地址
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>石头剪刀布</title>
  <style>
    body {
      text-align: center;
      font-family: sans-serif;
      background: #f2f2f2;
      padding-top: 60px;
    }
    button {
      padding: 10px 20px;
      margin: 5px;
      font-size: 18px;
      cursor: pointer;
    }
    #result {
      margin-top: 25px;
      font-size: 22px;
    }
  </style>
</head>
<body>
  <h1>石头剪刀布</h1>
<按钮onclick="播放('石头')">石头</按钮><按钮onclick="play('石头')">石头</按钮>
<按钮onclick="播放('剪刀')">剪刀</按钮><按钮onClick="播放('剪刀')">剪刀</按钮>
<按钮onClick="播放('布')">布</按钮><按钮onClick="播放('布')">布</按钮>
<div身份标识="结果"></其他><div身份标识="结果"></其他>

<剧本><剧本>
功能播放(userChoice){功能 播放(userChoice) {
常量选择=['石头'，'剪刀'，'布']；Const选择=['石头', '剪刀', '布'];
Const computerChoice=选择[数学。底板(数学。随机()*3)]；常数计算机Choice=选项[数学。底板(数学。随机()*3)];
      让 文本 = '你：'+userChoice+'，电脑：'+computerChoice+'<br>';让 文本 = '你：'+userChoice+'，电脑：'+computerChoice+'<br>';

如果 (userChoice)
文本+='平局！';
}否则，如果(} 其他 如果 (
(userChoice==='石头'&&computerChoice==='剪刀')||(userChoice==='石头'&&computerChoice==='剪刀')||
(userChoice==='剪刀'&&computerChoice==='布')||(userChoice==='剪刀'&&computerChoice==='布')||
(userChoice==='布'&&computerChoice==='石头')(userChoice==='布'&&computerChoice==='石头')
      ) {) {
文本+='你赢了！';
}其他{} 其他 {
文本+='你输了！';
      }

文件。getElementById('结果').在HTML中=文本；
    }
</剧本></剧本>
</身体>
</超文本标记语言>
