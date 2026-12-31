# 绕过家具找目标

[全部实验](../README.md#experiments)　·　[打开本组回放](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-5)

[![绕过家具找目标](preview.jpg)](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-9)

**混合对照　·　代表策略 1,929 B　·　11 段录像**

## 这个任务难在哪儿

听到“去右前方的凳子旁”这样的指令，无人机要自己选路、绕开家具，还要主动停在正确的位置。最难的是目标就在前方，直线路径却被挡住。

## 方向词与测距纠偏

先从指令里找左右方向，估出一个临时目的地。没有方向提示时，就看前方和两侧哪里更空。遇到障碍先侧绕几步，再用已经飞过的距离和转角重新瞄准目的地。找家具时，画面只供观众回看。

## 这些字节管哪一部分

找家具的新版测距规则。红蓝门使用另一套彩色视觉规则，单独计数。红蓝门录像对应独立任务。修正版继承 7,341 B 原版，另加 641 B。两套规则不在同一次决策中运行。

代表策略　**1,929 B**

- 首轮找家具　1,675 B
- 红蓝门首版　7,341 B
- 红蓝门修正版　7,341 + 641 B = 7,982 B

按决策源码整文件计数，包含注释、空白及必需的本地辅助文件。外置系数、模板、仿真器和既有控制系统另计。各版本单独统计。

## 实验效果

原起点下，新规则在 157 个标准任务中成功 123 次，在 66 个直线受阻任务中成功 13 次。初版分别是 102 次和 7 次。

## 差距在哪

指定红蓝门时，颜色能直接指明目标，常规组 768 次同场飞行，规则成功 739 次，JEPA 成功 700 次。换成受阻的寻物任务，测距分不清家具，规则在 66 局中只成功 13 次，低于航点模型的历史记录 22 至 24 次。两项任务的输入也不同。

## 局限性

测距能判断前面有没有东西，却认不出是哪件家具。受阻组中，三个独立训练的 JEPA 航点模型分别成功 24、23、22 次。

## 逐段看回放

回放是单次仿真个例，部分录像来自较早版本。以下链接可播放对应片段，或在本目录查看视频。

### 标准房间·新旧路线

左边用测距修正方向，右边用初版绕行。两边都停对了，左边的路线更接近最短路径。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-5)　·　[查看 MP4](005-%E6%A0%87%E5%87%86%E6%88%BF%E9%97%B4%C2%B7%E6%96%B0%E6%97%A7%E8%B7%AF%E7%BA%BF.mp4)　·　13.271 秒　·　637 帧　·　[原始画质](https://flight-atlas-zipeng.superboysb.chatgpt.site/films/005.mp4)

### 前路受阻·两种绕法

两架飞机都找到了右前方的凳子。对比左边新版和右边初版怎样绕开障碍、重新朝向目标。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-6)　·　[查看 MP4](006-%E5%89%8D%E8%B7%AF%E5%8F%97%E9%98%BB%C2%B7%E4%B8%A4%E7%A7%8D%E7%BB%95%E6%B3%95.mp4)　·　13.521 秒　·　649 帧　·　[原始画质](https://flight-atlas-zipeng.superboysb.chatgpt.site/films/006.mp4)

### 标准房间·绕行与直行

这次直行也能停对。右边只用 13 个控制步，左边的初版绕行用了 53 步，绕路有时反而更慢。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-7)　·　[查看 MP4](007-%E6%A0%87%E5%87%86%E6%88%BF%E9%97%B4%C2%B7%E7%BB%95%E8%A1%8C%E4%B8%8E%E7%9B%B4%E8%A1%8C.mp4)　·　13.271 秒　·　637 帧

### 红蓝门·按颜色选路

这是单独的彩色相机实验。同一房间只换红门或蓝门指令，看飞机怎样在六类布局里绕开柜子。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-8)　·　[查看 MP4](008-%E7%BA%A2%E8%93%9D%E9%97%A8%C2%B7%E6%8C%89%E9%A2%9C%E8%89%B2%E9%80%89%E8%B7%AF.mp4)　·　47.7 秒　·　954 帧　·　[原始画质](https://flight-atlas-zipeng.superboysb.chatgpt.site/films/008.mp4)

### 标准房间·机头视角

从机头回看初版如何找到目标。画面每秒更新四次，控制器实际依靠方向提示和测距作决定。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-9)　·　[查看 MP4](009-%E6%A0%87%E5%87%86%E6%88%BF%E9%97%B4%C2%B7%E6%9C%BA%E5%A4%B4%E8%A7%86%E8%A7%92.mp4)　·　13.5 秒　·　54 帧

### 受阻误停·测距面板

初版绕过障碍后主动停下，仍距目标约 4.96 米。看面板上哪里有空间，也想想哪里才是目的地。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-10)　·　[查看 MP4](010-%E5%8F%97%E9%98%BB%E8%AF%AF%E5%81%9C%C2%B7%E6%B5%8B%E8%B7%9D%E9%9D%A2%E6%9D%BF.mp4)　·　14.75 秒　·　59 帧

### 受阻到达·测距面板

这次初版成功绕到凳子旁。跟着四向测距的变化，观察飞机何时开始侧绕、何时恢复前进。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-11)　·　[查看 MP4](011-%E5%8F%97%E9%98%BB%E5%88%B0%E8%BE%BE%C2%B7%E6%B5%8B%E8%B7%9D%E9%9D%A2%E6%9D%BF.mp4)　·　13.75 秒　·　55 帧

### 寻找凳子·直行提前停

左边的初版绕行找到凳子，右边直行遇阻后提前停下。这是初版在受阻组中成功的七例之一。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-12)　·　[查看 MP4](012-%E5%AF%BB%E6%89%BE%E5%87%B3%E5%AD%90%C2%B7%E7%9B%B4%E8%A1%8C%E6%8F%90%E5%89%8D%E5%81%9C.mp4)　·　13.521 秒　·　649 帧

### 绕到凳子旁·机头视角

切到前视画面回看同一次成功绕行。对照地图，看看绕开遮挡后，凳子何时才进入视野。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-13)　·　[查看 MP4](013-%E7%BB%95%E5%88%B0%E5%87%B3%E5%AD%90%E6%97%81%C2%B7%E6%9C%BA%E5%A4%B4%E8%A7%86%E8%A7%92.mp4)　·　13.75 秒　·　55 帧

### 标准房间·停错位置

初版在 23 个控制步后停下，最终仍距目标约 2.07 米。没有发生碰撞，这一局仍未达标。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-14)　·　[查看 MP4](014-%E6%A0%87%E5%87%86%E6%88%BF%E9%97%B4%C2%B7%E5%81%9C%E9%94%99%E4%BD%8D%E7%BD%AE.mp4)　·　6 秒　·　24 帧

### 标准房间·测距到达

和标准房间的机头视角是同一次飞行。把视线移到测距面板，看看初版怎样在附近有家具时找到停点。

[播放这段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-15)　·　[查看 MP4](015-%E6%A0%87%E5%87%86%E6%88%BF%E9%97%B4%C2%B7%E6%B5%8B%E8%B7%9D%E5%88%B0%E8%BE%BE.mp4)　·　13.5 秒　·　54 帧

---

[浏览所有场景](../README.md#experiments)　·　[下一个实验 · 侧身穿过倾斜窄缝](../06-%E4%BE%A7%E8%BA%AB%E7%A9%BF%E8%BF%87%E5%80%BE%E6%96%9C%E7%AA%84%E7%BC%9D/)
