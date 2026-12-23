# 纸上淡彩漫画 · Paper Manga Studio

一套画日系手绘漫画的 Codex Skill。用轻重不同的铅笔线、透出纸白的淡彩和小幅度的表情，画出人物与身边事物的关系。适合单幅插画、头像和连续镜头。

![海风。花店店员抱着一束黄花，伸手去接被海风吹起的丝带。](skills/draw-paper-manga/assets/sea-breeze.png)

## 试画一张

> 用 $draw-paper-manga 画一张横幅。海边的小站起风了，花店店员一手抱着花，另一只手去追松开的丝带。远处的列车刚进站。

只写一句也可以。若有特定角色，附上角色图并说明要保留的细节。想连续画几张时，把最满意的第一张带入下一次请求，说明这次要换的动作和视角。

## 看看同一套画法怎么换场景

### 雨后花店

<img src="skills/draw-paper-manga/assets/after-rain.png" width="520" alt="花店店员捧起沾着雨水的黑猫，猫额头上贴着一片花瓣。">

这里的黑猫比领结深。人物和猫的目光在花瓣附近相遇，后面的花桶和包花纸只留几笔。

> 用 $draw-paper-manga 画一张方图。沿用海边的花店店员，换到雨停后的店门口。她低头捧着湿漉漉的黑猫，猫抬头望她，额头上粘着一片粉色花瓣。

### 观星人

<img src="skills/draw-paper-manga/assets/stargazer.png" width="450" alt="戴格纹围巾的观星人双手捧杯，仰头望向天文台上空的弯月。">

换了角色、衣服和时间。画面里最深的两处是头发和望远镜，浅纸色上只用弯月和几颗星点出夜色。

> 用 $draw-paper-manga 画一个新人物。天文台的夜班观测员戴着格纹围巾，双手捧搪瓷杯，抬头等一颗流星。竖幅，保留大片浅色天空。

## 使用方式

下载本仓库，将 [skills/draw-paper-manga](skills/draw-paper-manga/) 整个目录复制到目标项目的 `.agents/skills/` 下。确认 `.agents/skills/draw-paper-manga/SKILL.md` 与同目录中的 `assets/`、`agents/` 都在。打开该项目，在支持图像生成的会话里输入 `$draw-paper-manga` 和画面描述。

[画法与检查步骤](skills/draw-paper-manga/SKILL.md) 包含角色参考、灰度检查、动态与静态构图，以及跨镜头保持造型的方法。三个示例均为 AI 生成的原创插画，画幅和角色可以更换。生成结果每次会有差异。

本仓库提供插画工作流和示例，图像由宿主的生图工具生成。制作有声 MV 还需单独完成动画、剪辑与音频合成。
