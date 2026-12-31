# Solve UAV · 几千字节的规则能替代强化学习吗？

**[打开交互展厅](https://flight-atlas-zipeng.superboysb.chatgpt.site/)**　·　[逐局对照](https://flight-atlas-zipeng.superboysb.chatgpt.site/?view=paired)　·　[改变延迟占比](https://flight-atlas-zipeng.superboysb.chatgpt.site/?view=mix)　·　[全部 32 组实验](#experiments)

**[2027 新年推文排版模板](assets/wechat-2027/)**　[下载完整推文包](https://codeload.github.com/superboySB/solve-uav/zip/0710fac1922e6da0b3c2e6346e56dbaf047701ca)　含 Word 排版稿、纯文字正文、素材清单、12 段视频和 12 张封面。

无人机已经跟着目标飞完全程，拍出来的片子却经常找不到主角。这样的跟拍算成功吗？

我们拿 **32 组仿真实验、108 段录像** 来试这件事。12 m/s 跟拍时，规则比 PPO 多飞完了 22 场，目标出现在画面里的时间占比却低了 13.08 个百分点。换一个指标，答案就变了。

**几何关系清楚、偏差能测量时，短程序有机会替换某个决策环节。** 一旦需要辨认物体、从历史中推断未知动力学、在极短时间里连续修正接触动作，就更容易暴露局限。先从零做到能飞，再观察哪些问题值得交给网络。这是一次对无人机运动控制的探索，全部证据限于仿真。

| 三机如何把货物转正 | 为什么颠球会中断 | 如何穿过倾斜窄缝 |
|:--:|:--:|:--:|
| [![三机合力搬运与转向](03-%E4%B8%89%E6%9C%BA%E5%90%88%E5%8A%9B%E6%90%AC%E8%BF%90%E4%B8%8E%E8%BD%AC%E5%90%91/preview.jpg)](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75) | [![飞在空中连续颠球](16-%E9%A3%9E%E5%9C%A8%E7%A9%BA%E4%B8%AD%E8%BF%9E%E7%BB%AD%E9%A2%A0%E7%90%83/preview.jpg)](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-45) | [![侧身穿过倾斜窄缝](06-%E4%BE%A7%E8%BA%AB%E7%A9%BF%E8%BF%87%E5%80%BE%E6%96%9C%E7%AA%84%E7%BC%9D/preview.jpg)](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-50) |
| [吊点纠偏 · 1,690 B](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75) | [迎球时机 · 2,305 B](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-45) | [滚动规划 · 5,678 B](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-50) |

## 为什么要试

这组实验回应了 Jiayi Weng（n+e）于 2026 年 12 月 26 日在 X 上发起的讨论，也延续了他在《Learning Beyond Gradients》和《Beating Neural Nets with Code》中的思路。他用 365 字节的转笔策略等例子，追问编程智能体能否通过修改程序本身获得更好的策略。把这个问题搬到无人机上，一个直观的检验就是看程序为什么改、改完能否通过一批没用过的测试。

**启发式学习（HL）** 在这里有一个具体的过程。先用几何、反馈或经验写一版策略，观察失败，提出修改，在开发集选方案。接下来固定代码和参数，换一批初态或扰动复测。策略可以包含手写规则、历史状态、搜索或拟合出的参数。程序短，也可能用过大量先验和试验。

**RL** 用交互回报优化策略，PPO 是这里常用的一种强化学习算法。**BPTT** 沿时间把轨迹误差传回先前的动作和参数，在可微仿真中可以用来训练控制器。两者描述的层次不同，可以组合使用。下面比较的是各次试验中的具体策略和权重。只换内环、只换定位模块的实验会单独说明。

## 看懂一次改版

### 1　几何帮上了什么忙

[三机吊载](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75)像三个人抬桌子。只有中心走对了，桌面仍可能歪。已知载荷姿态和各自的吊点，就可以让每架飞机修正自己的高度。先积累位置偏差，再分别积累吊点的竖直偏差，让持续的小误差也能被修正。

在第二轮 1.4 kg 组的 128 个目标位姿里，规则有 127 次达标，长训 MAPPO 有 15 次。**新增规则只有 1,690 B**，但它继承了已有的几何控制、参数搜索经验和底层飞控。这里主要随机化目标位姿，不能据此判断任意吊绳、重心或起飞构型下的效果。

### 2　什么时候能说某个改动有用

[竞速穿门](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-1)首轮用同样的 100 条赛道，完整规则完成 98 条，单独撤掉电机延迟补偿只剩 11 条，去掉位置和速度纠偏则一条也未完成。这里能直接检查模块贡献。最终版换到 2,000 条测试赛道完成 1,955 条，缺少同场网络成绩，不能据此给 RL 排名。

[六机排球](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-43)首轮固定对手，在随机站位和阵风下测 512 局。保留 BPTT 击球控制，只把 MAPPO 选落点换成瞄准更难接的方向，胜场从 413 提到 504。再换掉击球控制，仍是 504。对这个对手，值得优先改的是落点选择。

### 3　为什么规则进步了，差距仍然很大

[带噪测距避障](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-41)只看传感器。前方变窄时，让无人机记住最近转向，持续从同一侧绕过去，并根据侧向回波限制横移。开发集比较 18 组新参数和原策略，选好后另抽 8 批初态。512 局里，成功数从 346 增到 418，PPO 仍有 488 次。新版同时改了记忆、速度等因素，难以分离其中一项的贡献。

[阵风颠球](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-45)中，抛物线能预测下一次落点，但上一次的击球误差会改变下一次相遇。轻球测试从 688 提到 787 次达标，微调 BPTT 达到 1,002 次。规则的 237 次失败中，232 次未能坚持到 10 秒。这里用 4.72 g 轻球，原来 47.2 g 的重球仍未解决。

### 4　赢了哪一项，又丢了哪一项

| 场景 | 第一项指标 | 同一组里的代价 |
|---|---|---|
| [高速跟拍](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-60) | 飞完全程 111/128，PPO 为 89/128 | 按计划帧统计的主体可见率 66.17%，PPO 为 79.25% |
| [吊载竞速](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-73) | 飞满 15 秒 92/96，PPO 为 80/96 | 平均通过 17.45 个航点，PPO 为 23.21 个 |
| [沿录制航迹跟飞](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-107) | 平均误差 1.627 mm，两个 BPTT 种子为 2.149 和 2.554 mm | 最差一局平均误差 7.43 mm，BPTT 为 4.13 和 4.40 mm |
| [编队穿障](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-100) | 通过数接近，规则 2,285/2,304，MAPPO 为 2,289/2,304 | 队形槽位误差 7.36 cm，MAPPO 为 4.73 cm |

## 同一局飞两次，谁救回了哪一局

从原始逐局记录按相同初态或目标复算。比如带噪测距改版后，**救回 103 局，也丢了原先能过的 31 局**。只报净增 72 局，恰好会漏掉新出现的失败。

| 同一测试 | 甲 | 乙 | 都成功 | 仅甲成功 | 仅乙成功 | 都失败 |
|---|---|---|---:|---:|---:|---:|
| [带噪测距避障](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-41) | 新版规则 | PPO | 408 | 10 | 80 | 14 |
| [带噪测距避障](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-39) | 新版规则 | APPO | 409 | 9 | 81 | 13 |
| [强扰动下追气球](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-30) | 新版规则 | BPTT | 650 | 38 | 69 | 11 |
| [阵风中颠轻球](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-45) | 新版规则 | 微调 BPTT | 784 | 3 | 218 | 19 |
| [三机协作吊起 1.4 千克](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75) | 新版规则 | 长训 MAPPO | 15 | 112 | 0 | 1 |
| [三机协作吊起 2.0 千克](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75) | 新版规则 | 长训 MAPPO | 12 | 116 | 0 | 0 |
| [带噪测距避障改版前后](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-41) | 新版规则 | 初版规则 | 315 | 103 | 31 | 63 |

测距三行共用同一批 512 局。两种质量的三机实验各有 128 个不同目标，行内按七维目标位姿配对。气球按限速内接触判分。录像用于解释动作，表中数字来自多次试验，不能把一段精选录像当作成功率。

## 域随机化能不能靠规则学会

可以对规则做域随机化测试，也可以在随机质量、风和延迟下搜索增益。困难在于**固定程序会用到哪些信息、能表达哪些修正，取决于怎么写它**。例如同样向下掉，是载荷更重、推力衰减，还是指令晚到了？单帧读数可能分不出来。需要时间历史、显式辨识、额外观测或适应机制。大量抽样能暴露盲点，无法自动给程序增加这些能力。网络可以从数据学习这种映射，同样会受观测缺失和分布外变化的限制。

[动手改变长延迟占比](https://flight-atlas-zipeng.superboysb.chatgpt.site/?view=mix)。四桨直控复测里，变轨和混合扰动合计，规则飞完 471/480，延迟训练的 BPTT 飞完 480/480。到了长延迟组，规则为 231/240，BPTT 为 138/240。按原配比混合，规则领先。固定各组已测完赛率，只把长延迟权重降到约 4.62% 以下，领先方就换了。滑块只做重新加权，无法预测未试过的延迟。

有条件做下一轮时，可以把惯量、推力衰减、传感器偏差和控制延迟的组合留作盲测，同时比较固定规则、带在线辨识的规则、训练网络和规则加学习残差。统一观测、动作频率和测试初态，记录任务完成、轨迹质量、最差一批结果和开发成本。这里尚没有这组完整实验，也没有实机结论。

<a id="experiments"></a>
## 32 组实验与策略字节数

点场景名阅读详细设计、复测结果、差距和局限，点录像数直接进入播放器。**32 组代表策略的字节数中位数为 2,202 B，范围为 817–5,678 B**。按每组代表性复测的决策源文件和必需的本地辅助文件整份计数，含注释与空白。相同文件可跨任务复用。其他版本单列，例如红蓝门修正版共 7,982 B。不同任务的替换范围不同，817 B 只给编队候选动作打分。

B 指字节。外置系数、模板、仿真器、既有飞控和评测工具另计。数字无法反映内存、延迟、调试工时和试错预算。同批网络对照、历史参考和单模块替换的证据强度各不相同。

### 竞速与穿越

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [高速穿门三圈赛](01-%E9%AB%98%E9%80%9F%E7%A9%BF%E9%97%A8%E4%B8%89%E5%9C%88%E8%B5%9B/) | 曲线规划与电机直控 | 5,409 B | 最终跑完三圈 1,955/2,000，加风 1,940/2,000，三叶形加风 1,796/2,000。500 Hz 四路电机直控，已知门图。独立仿真，没有同场网络成绩 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-1) |
| [侧身穿过倾斜窄缝](06-%E4%BE%A7%E8%BA%AB%E7%A9%BF%E8%BF%87%E5%80%BE%E6%96%9C%E7%AA%84%E7%BC%9D/) | 灯框定位与滚动规划 | 5,678 B | ±65° 钻缝 152/192，对角速度 GRU 165/192。绝对倾角 65–70° 时降至 63/192，对 GRU 129/192 | [10 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-50) |
| [五种形状的穿墙挑战](13-%E4%BA%94%E7%A7%8D%E5%BD%A2%E7%8A%B6%E7%9A%84%E7%A9%BF%E5%A2%99%E6%8C%91%E6%88%98/) | 跟踪发光轮廓 | 3,288 B | 五类开孔常规扰动 686/1,024，对 JEPA 948–961/1,024。强扰动 474 对 709–733，两档均低于初版规则 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-44) |
| [阵风中逐门竞速](17-%E9%98%B5%E9%A3%8E%E4%B8%AD%E9%80%90%E9%97%A8%E7%AB%9E%E9%80%9F/) | 弯前限速与侧滑纠偏 | 1,561 B | 完赛 1,437/1,440，PPO（29 号） 完赛 1,439/1,440。仅八条已知航线，阵风均速 5.409 对 5.571 m/s | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-99) |

### 导航与避障

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [用深度相机穿百柱阵](02-%E7%94%A8%E6%B7%B1%E5%BA%A6%E7%9B%B8%E6%9C%BA%E7%A9%BF%E7%99%BE%E6%9F%B1%E9%98%B5/) | 预判惯性再选通道 | 2,045 B | 旋翼包络安全到达 63/64，对两阶段 YOPO 64/64。运动学仿真，终点固定，成功局均慢 2.14 秒 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-49) |
| [绕过家具找目标](05-%E7%BB%95%E8%BF%87%E5%AE%B6%E5%85%B7%E6%89%BE%E7%9B%AE%E6%A0%87/) | 方向词与测距纠偏 | 1,929 B | 受阻场景 13/66，航点 JEPA 历史值 22–24/66。红蓝门新房 739/768，同场 JEPA 700/768。红蓝门另设扩大组。标准 157 条与另一组找物任务重合。Tiny 直接动作网络另做配对复飞 | [11 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-5) |
| [只看彩色图像绕障](15-%E5%8F%AA%E7%9C%8B%E5%BD%A9%E8%89%B2%E5%9B%BE%E5%83%8F%E7%BB%95%E9%9A%9C/) | 按亮区宽度找空隙 | 1,955 B | 常规光照到达 176/192，对默认 RGB 182/192。灰色同路线 173/192 对材质增强网络 180/192，碰撞 19 对 1 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-48) |
| [换间房还能找对吗](18-%E6%8D%A2%E9%97%B4%E6%88%BF%E8%BF%98%E8%83%BD%E6%89%BE%E5%AF%B9%E5%90%97/) | 分段移动与转向修正 | 1,353 B | 原清单 120/157，新房 216/500，270 亿参数模型加停止修正的历史值 100、199。未重跑 270 亿参数模型。另抽起点 344/471、新房 619/1,500，只有四间新房 | [6 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-16) |
| [测距会出错，怎么绕障](21-%E6%B5%8B%E8%B7%9D%E4%BC%9A%E5%87%BA%E9%94%99%EF%BC%8C%E6%80%8E%E4%B9%88%E7%BB%95%E9%9A%9C/) | 记住最近的转向 | 2,466 B | ToF 到达 418/512，对 APPO 490/512。与 PPO 组共用初态，规则样本不能重复计数 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-39) |
| [听方向词绕家具](23-%E5%90%AC%E6%96%B9%E5%90%91%E8%AF%8D%E7%BB%95%E5%AE%B6%E5%85%B7/) | 四向测距绕障 | 1,929 B | 标准起点 123/157，视觉模型原记录 405/471（三个种子）。新起点 366/471。71 例受阻集曾用于上游调试。四间迁移房 652/1,500 | [12 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-86) |
| [有限视野下找路](26-%E6%9C%89%E9%99%90%E8%A7%86%E9%87%8E%E4%B8%8B%E6%89%BE%E8%B7%AF/) | 测距减速与侧向避让 | 2,466 B | ToF 到达 418/512，对 PPO 488/512。碰撞 94 对 24，单个发布权重 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-41) |

### 多机协作

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [三机合力搬运与转向](03-%E4%B8%89%E6%9C%BA%E5%90%88%E5%8A%9B%E6%90%AC%E8%BF%90%E4%B8%8E%E8%BD%AC%E5%90%91/) | 按吊点分别纠偏 | 1,690 B | 1.4 kg、2.0 kg 各 128 局，达标 127、128，长训 MAPPO 15、12。随机化目标位姿，沿用原版起飞构型 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-75) |
| [四机绕柱对角换位](08-%E5%9B%9B%E6%9C%BA%E7%BB%95%E6%9F%B1%E5%AF%B9%E8%A7%92%E6%8D%A2%E4%BD%8D/) | 同步靠右让行 | 1,300 B | 三倍风换位 983/1,024，对 MA-BPTT 676–838/1,024。同批常规风 1,023 对 986–1,002，只看全队成功 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-98) |
| [编队穿柱躲来球](11-%E7%BC%96%E9%98%9F%E7%A9%BF%E6%9F%B1%E8%BA%B2%E6%9D%A5%E7%90%83/) | 逐个动作评估风险 | 817 B | 编队通过 2,285/2,304，MAPPO（73 号） 通过 2,289/2,304。槽位误差 7.36 对 4.73 cm | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-100) |
| [三机在柱阵中围追](22-%E4%B8%89%E6%9C%BA%E5%9C%A8%E6%9F%B1%E9%98%B5%E4%B8%AD%E5%9B%B4%E8%BF%BD/) | 分路追踪与速度反馈 | 1,045 B | 安全捕获 780/1,024，对 BPTT 771/1,024。共用 ES 引导，只换内环，八批四胜两平两负 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-47) |
| [双机吊着货物飞八字](25-%E5%8F%8C%E6%9C%BA%E5%90%8A%E7%9D%80%E8%B4%A7%E7%89%A9%E9%A3%9E%E5%85%AB%E5%AD%97/) | 各自调节四个电机 | 2,204 B | 双机八字 223/256，网络 221/256。重载 125 对 132。八字差值区间含零。三机普通达标 106 对 119，严格达标 78 对 4 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-69) |
| [机群合力绕障搬运](28-%E6%9C%BA%E7%BE%A4%E5%90%88%E5%8A%9B%E7%BB%95%E9%9A%9C%E6%90%AC%E8%BF%90/) | 整队绕行与间距控制 | 2,940 B | 标准安全送达 887/900，带保护的微调 DGPPO 698/900。六机 894 对 582。集中读取全队可见信息，网络分散决策 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-71) |

### 空中作业

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [降落到管道上拧阀门](07-%E9%99%8D%E8%90%BD%E5%88%B0%E7%AE%A1%E9%81%93%E4%B8%8A%E6%8B%A7%E9%98%80%E9%97%A8/) | 延迟补偿与异常值降权 | 1,774 B | 4 Hz 首次锁紧均 7/8，复飞后均 8/8。增强相机定位误差 10.40 对 BPTT 10.52 mm。8 个物理起点，两档共用。合成标记观测。使用物理引擎位姿与模型回放，未验证 RTX 渲染 | [5 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-64) |
| [空中机械臂精细操作](10-%E7%A9%BA%E4%B8%AD%E6%9C%BA%E6%A2%B0%E8%87%82%E7%B2%BE%E7%BB%86%E6%93%8D%E4%BD%9C/) | 分步规划夹爪轨迹 | 1,939 B | 同轨迹对比固定增益与神经观测器，均 144/144。规划器用物体位姿真值。插销跟踪神经观测器好约 0.50 mm，未同观测比较完整扩散策略 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-79) |
| [吊着货物抢过航点](14-%E5%90%8A%E7%9D%80%E8%B4%A7%E7%89%A9%E6%8A%A2%E8%BF%87%E8%88%AA%E7%82%B9/) | 提前刹车抑制摆动 | 1,560 B | 随机起飞加风与延迟，飞满 15 秒 92/96，PPO 80/96。平均只过 17.45 个航点，PPO 23.21 个 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-73) |

### 球类与跟拍

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [六架无人机打排球](04-%E5%85%AD%E6%9E%B6%E6%97%A0%E4%BA%BA%E6%9C%BA%E6%89%93%E6%8E%92%E7%90%83/) | 预判接球与远角进攻 | 2,265 B | 排球胜场 1,021/1,024，对 MAPPO + BPTT 731–838/1,024。五个训练种子，固定对手与发球方 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-43) |
| [追上气球还要减速](09-%E8%BF%BD%E4%B8%8A%E6%B0%94%E7%90%83%E8%BF%98%E8%A6%81%E5%87%8F%E9%80%9F/) | 看检测框变大来刹车 | 2,561 B | 强扰动下接触速度达标 688/768，BPTT 719/768。初版制动 664，新版仍有 23 次超速 | [9 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-30) |
| [高速跟拍也要顾构图](12-%E9%AB%98%E9%80%9F%E8%B7%9F%E6%8B%8D%E4%B9%9F%E8%A6%81%E9%A1%BE%E6%9E%84%E5%9B%BE/) | 跟随速度并调整高度 | 4,113 B | 13 套规则和 11 个网络开发集选型。12 m/s 跟完 111/128，PPO 89/128。主体可见率 66.17% 对 79.25%。频繁变速时几何达标 22/128，专项网络 84/128 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-60) |
| [飞在空中连续颠球](16-%E9%A3%9E%E5%9C%A8%E7%A9%BA%E4%B8%AD%E8%BF%9E%E7%BB%AD%E9%A2%A0%E7%90%83/) | 抛物线预判与迎球 | 2,305 B | 阵风颠球 787/1,024，对微调 BPTT 1,002/1,024。用 4.72 g 轻球，原重球未解决 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-45) |
| [双机空中打排球](20-%E5%8F%8C%E6%9C%BA%E7%A9%BA%E4%B8%AD%E6%89%93%E6%8E%92%E7%90%83/) | 预判落点调整拍面 | 3,254 B | 强风扣球命中 490/512，PPO（44 号） 命中 405/512。强风对抗反而落后，胜场 299 对 372，各 512 局 | [3 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-104) |

### 轨迹控制

| 场景 | 规则怎么做 | 字节数 | 代表性结果与对照 | 回放 |
|---|---|---:|---|---:|
| [四桨直控飞八字](19-%E5%9B%9B%E6%A1%A8%E7%9B%B4%E6%8E%A7%E9%A3%9E%E5%85%AB%E5%AD%97/) | 估算桨速并分配推力 | 2,846 B | 三档合计飞完 702/720，延迟训练 BPTT 飞完 618/720。240 组起点各飞三种工况，位置沿单一方向扰动 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-83) |
| [带延迟追踪高速八字](24-%E5%B8%A6%E5%BB%B6%E8%BF%9F%E8%BF%BD%E8%B8%AA%E9%AB%98%E9%80%9F%E5%85%AB%E5%AD%97/) | 预判倾斜补偿滞后 | 2,296 B | 2,304 局平均位置误差 1.893 cm，延迟训练 BPTT 三模型均值 2.451 cm。混合与强扰共用起点，动作变化比初版大 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-103) |
| [顶风描出五角星](27-%E9%A1%B6%E9%A3%8E%E6%8F%8F%E5%87%BA%E4%BA%94%E8%A7%92%E6%98%9F/) | 预判转角与补偿风扰 | 2,200 B | 1,536 局平均位置误差 4.489 cm，标准 BPTT 三模型均值 6.702 cm。混合与强扰共用起点。另抽 1,536 局规则失败 2 次，BPTT 未失败 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-102) |
| [偏离起点后追上八字](29-%E5%81%8F%E7%A6%BB%E8%B5%B7%E7%82%B9%E5%90%8E%E8%BF%BD%E4%B8%8A%E5%85%AB%E5%AD%97/) | 曲线预判与倾角限幅 | 2,193 B | 八字 RMSE 低于 5 cm，冻结候选 226/256，PPO 201/256，BPTT 148/256。初版 230/256，新候选未提升。两种周期各用一个随机键 | [1 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-85) |
| [沿录制航迹精细跟飞](30-%E6%B2%BF%E5%BD%95%E5%88%B6%E8%88%AA%E8%BF%B9%E7%B2%BE%E7%BB%86%E8%B7%9F%E9%A3%9E/) | 双点预判与推力纠偏 | 824 B | 256 次平均误差 1.627 mm，重训 BPTT 两个种子 2.149、2.554 mm。最坏单次平均误差 7.43 对 4.13、4.40 mm。同一参考轨迹 | [2 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-107) |
| [四项基础飞行挑战](31-%E5%9B%9B%E9%A1%B9%E5%9F%BA%E7%A1%80%E9%A3%9E%E8%A1%8C%E6%8C%91%E6%88%98/) | 提前刹车与航点预判 | 4,635 B | 速度末秒达标 2,048/2,048，PPO 1,221/2,048。全程 RMSE 反而较高，0.3745 对 0.1645 m/s。PPO 坠地后停计 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-22) |
| [换个仿真版本再飞](32-%E6%8D%A2%E4%B8%AA%E4%BB%BF%E7%9C%9F%E7%89%88%E6%9C%AC%E5%86%8D%E9%A3%9E/) | 固定参数的制动规则 | 4,635 B | 速度末秒达标 2,048/2,048，PPO 1,215/2,048。全程 RMSE 反而较高，0.3755 对 0.1643 m/s。PPO 坠地后停计 | [4 段](https://flight-atlas-zipeng.superboysb.chatgpt.site/#film-26) |

## 怎么看录像和数据

**在线**　[打开飞行实验室](https://flight-atlas-zipeng.superboysb.chatgpt.site/)。按场景或方法浏览，点字节数看统计范围，点“差距在哪”看逐局记录或消融证据。收藏只保存在当前浏览器。

**离线**　下载并解压整个项目，双击根目录的 **index.html**。视频和封面使用相对路径，保留各文件夹的位置即可离线观看。每组目录也可直接打开 MP4。108 段均为无声仿真录像，其中 11 段在本目录重新编码，保留原分辨率、时长和帧数。网页展厅提供所有录像的原始画质。

**读数**　文中复算使用已保存的逐局数据。首轮录像可能早于代表性复测，画面里的地图和仪表也可能只供观看。部分任务用了同一批初态、同一房间的不同指令、同一对手或多个训练种子。已经用来改过策略的样本适合检查回归，评价新版本还要换一批测试。

**术语**　ToF 通过光的飞行时间估计距离，RGB 表示彩色图像。PPO、APPO、MAPPO 是强化学习方法，分别对应常用的策略更新、异步训练和多智能体训练。GRU 用记忆保留历史信息，JEPA 在特征空间做预测，RMSE 指均方根误差。

这里只提供科普图文、静态播放器和仿真回放。所有结果都来自仿真，未验证真实飞行安全性。
