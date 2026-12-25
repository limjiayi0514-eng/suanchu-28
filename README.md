# 算出二十八 · 四张牌合出 28

一个一个人做的小游戏：**四张数字牌，用加减乘除合出 28**。每赢一局，王子就沿二十级台阶向公主靠近一级。

## 直接玩

- 网页版（手机/电脑都能开）：<https://4mrr34u6hh2zc.doubao.link/app/app_17m64mznej9>
- 安卓 APK：<https://4mrr34u6hh2zc.doubao.link/app/app_17m5ns05upm>
- Windows 安装版：<https://4mrr34u6hh2zc.doubao.link/app/app_17m9eua7z2r>

## 这个仓库是什么

`index.html` 就是这个游戏的公开官网，**单个文件，没有任何依赖**：下载下来双击就能打开，也可以放到任何静态托管上。

包含：40 秒玩法说明、出牌规则、二十级台阶的故事线、下载入口、常见问题。

## 本地打开

```bash
# 直接双击 index.html 即可，或者
python3 -m http.server 8000   # 然后打开 http://localhost:8000
```

## 玩法

1. 抽四张数字牌
2. 用 `+ - × ÷` 和括号，让结果等于 **28**
3. 牌必须全部用上，每张用一次
4. 赢一局，王子上一级台阶；上到顶层，见到公主

## License

MIT
