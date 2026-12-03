# shizuku — Live2D 角色網頁

單頁 Live2D 角色網頁：shizuku 識郁、跟住滑鼠、撳佢有反應。

線上直接用：https://oreowork35.github.io/live2d-shizuku/

原始碼：https://github.com/oreowork35/live2d-shizuku

## 玩法

- 移動滑鼠 / 手指：shizuku 個頭同眼會跟住你郁
- 撳頭 / 身：隨機動作 + 隨機表情 + 音效
- 下面掣：表情 1–4、待機 / 搖頭 / 撥頭 / 隨機動作
- 拖住角色可以周圍移動

## 技術

- pixi.js 6.5.2 + pixi-live2d-display 0.4.0（Cubism 2）
- Live2D Cubism 2 core（`vendor/live2d.min.js`，本地副本）
- 模型：shizuku，來源 [live2d-widget-model-shizuku](https://www.npmjs.com/package/live2d-widget-model-shizuku)（jsdelivr CDN 載入）
- 單檔 `index.html`，深色玻璃風，繁體中文，手機版自適應

## 備註

- 音效只會喺你撳佢嗰陣播，唔會自動播放
- 模型檔案經 CDN 載入，要上網先睇到
