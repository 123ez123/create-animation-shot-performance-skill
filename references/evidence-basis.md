# 动画镜头设计证据基础

核对日期：2026-07-28

本文件只保存能支持设计器方法的外部依据。它不是“所有动画镜头的标准答案”。使用时还必须完整分析用户给出的参考视频。

## 证据等级

- **A｜原始或官方来源**：动画公司官方制作流程、原始论文、正式会议论文。
- **B｜权威教育或行业机构**：大学电影术语库、BFI、BAFTA 等。
- **C｜创作者经验**：导演、动画师或制作人员访谈，只证明其具体经验，不自动成为普遍规律。
- **D｜设计器推导**：根据来源与参考片为实际任务制定的工作规则。

任何专项 Skill 都要注明规则属于哪一级，不得把 C 或 D 写成“行业公认定律”。

## 可作为稳定基础的结论

### E1｜人物表演需要清晰分期

**来源**

- John Lasseter, *Principles of Traditional Animation Applied to 3D Computer Animation*, ACM SIGGRAPH Computer Graphics 21(4), 1987：  
  https://graphics.cs.cmu.edu/nsp/course/15-464/Fall05/papers/lasseter.pdf
- Walt Disney Animation Studios, *Animation*：  
  https://www.disneyanimation.com/process/animation/
- Walt Disney Animation Studios, *Hand-Drawn Animation*：  
  https://www.disneyanimation.com/process/hand-drawn-animation/

**来源事实**

- Lasseter 论文系统讨论传统动画原则在三维动画中的应用，包括预备动作、时间、舞台调度、跟随与重叠动作、次级动作等。
- Disney 官方把 timing、clear staging、anticipation、follow-through、secondary action、weight、movement 等列为角色表演的重要组成。
- Disney 手绘流程强调用强姿态和面部表情表现角色当下的思想与感受，同时保持角色造型一致。

**设计器可采用的规则**

- 拆解表演时至少检查：角色目标/想法 → 预备 → 主动作 → 跟随或缓冲 → 结果/反应。
- “至少检查”不是要求每个镜头机械出现五段；短动作、故意突发和不同风格可以省略或压缩阶段。
- 重量不能只凭慢动作判断，还要查看重心转移、接触反馈、时间分配和次级动作。

### E2｜镜头选择应服务情绪、信息、视点和剪辑关系

**来源**

- Walt Disney Animation Studios, *Layout & Final Layout*：  
  https://www.disneyanimation.com/process/layout/
- Li-wei He, Michael F. Cohen, David H. Salesin, *The Virtual Cinematographer*, ACM, 1996：  
  https://www.microsoft.com/en-us/research/publication/the-virtual-cinematographer-a-paradigm-for-automatic-real-time-camera-control-and-directing/

**来源事实**

- Disney Layout 官方流程把角色、场景、道具和摄影机一起用于逐镜头的 staging、blocking 和 shooting。
- 其布局选择明确考虑情绪、视点、动作清晰度、镜头之间如何剪接，以及某个镜头是否应增加、合并或删除。
- *The Virtual Cinematographer* 把不同事件类型组织成电影化“idiom”，由相应结构选择镜头类型和转场时机，以传达正在发生的事件。

**设计器可采用的规则**

- 先写镜头的叙事任务，再选择景别、机位、运动和剪辑点。
- 每次运镜至少说明：触发事件、跟随对象、揭示的新信息、停止条件。
- 可以为一种重复镜头建立“事件阶段图”，但阶段必须由参考和任务校正，不能只靠预制模板。

### E3｜连续性规则用于保持空间清楚，也可以有意打破

**来源**

- Columbia University Film Language Glossary, *180-Degree Rule*：  
  https://filmglossary.ccnmtl.columbia.edu/term/180-degree-rule/
- Columbia University Film Language Glossary, *Eye-Line Match*：  
  https://filmglossary.ccnmtl.columbia.edu/term/eye-line-match/
- Columbia University Film Language Glossary, *Establishing Shot*：  
  https://filmglossary.ccnmtl.columbia.edu/term/establishing-shot/

**来源事实**

- 180 度规则通过保持动作轴一侧的摄影机位置，避免人物或动作方向在剪辑后看似反转。
- 视线匹配通过前一镜头的观看动作与后一镜头的对象建立连续关系。
- 建立镜头可帮助观众辨认后续动作发生的地点和空间。
- 哥伦比亚术语库也明确展示了故意越轴的案例；越轴不是绝对错误，但会改变观众的空间感受。

**设计器可采用的规则**

- 对追逐、打斗、救场和多人调度，默认记录动作轴、视线、出入画方向与相对位置。
- 越轴必须标明是有意制造不安/反转，还是无意的连续性错误。
- 当连续近景或高速运动使地理关系难以判断时，考虑重新建立空间；是否插入远景由实际样片和节奏决定。

### E4｜变身可分析为“状态转换”，但不存在通用固定镜头表

**来源**

- Han Ji-yeon, *A Study on the Structural Transformation of Magical Girl Anime Transformation Sequences*, Korean Society of Cartoon and Animation Studies, 2026：  
  https://k-knowledge.kr/srch/read.jsp?id=286262740
- Seki Ryutaro et al., *Design Support System for Transformation Scenes in Animation Production*, Institute of Image Electronics Engineers of Japan, 2021：  
  https://cir.nii.ac.jp/crid/1390577078293095680?lang=en

**来源事实**

- 2026 年研究把特定魔法少女样本中的变身拆为 trigger、medium、visual marker、result 四个分析元素，并指出不同作品会重复固定结果、固定程序或“条件—结果”规则。
- 2021 年研究通过分析既有变身场景的摄影机信息、剪辑顺序和效果，制作预演式设计支持系统；这证明“比较样片后建立变身镜头结构”是可行研究路径。

**适用边界**

- “触发—媒介—造型标记—结果”适合用作变身分析维度，尤其适用于魔法少女及相近类型。
- 它不能自动覆盖机械变形、怪物异变、换装、合体或写实 VFX；这些类型仍要从参考片重新归纳。
- 原设计器中的八阶段变身表只是 D 级候选框架，不是外部来源证明的固定标准。

### E5｜追逐需要兼顾客观空间和主观体验

**来源**

- Columbia University 的连续性与建立镜头资料，见 E3。
- BFI 对 Walter Hill 的访谈，谈及 *Bullitt* 追车段落：  
  https://www.bfi.org.uk/interviews/walter-hill-stories-from-50-years-hollywood-action-filmmaking
- David Bordwell, *Bond vs. Chan: Jackie shows how it’s done*：  
  https://www.davidbordwell.net/blog/2010/09/15/bond-vs-chan-jackie-shows-how-its-done/

**来源事实与经验**

- 连续性规则为追逐双方的位置、方向和目标提供空间基础。
- Walter Hill 认为 *Bullitt* 追逐的车内 POV 是其效果的重要来源。这是创作者对一个案例的经验判断，不是“所有追逐必须用 POV”。
- Bordwell 对动作场面的分析指出，过多近景、过少全景、角度和景别突变过快，可能降低动作与空间的可读性。

**设计器可采用的规则**

- 同时记录“客观地图信息”和“角色主观压力”；两者可用不同镜头承担。
- 障碍应检查是否真正改变路线、距离、策略或风险，而不是只增加画面杂物。
- POV、贴地跟拍、甩镜等属于有条件的体验镜头，不是必选项。
- 原设计器中的七阶段追逐表只是 D 级候选框架。

### E6｜特效要参与叙事和表演，而不只是覆盖画面

**来源**

- Walt Disney Animation Studios, *Effects Animation*：  
  https://www.disneyanimation.com/process/effects-animation/
- Walt Disney Animation Studios, *Creating the Wind Spirit*：  
  https://www.disneyanimation.com/publications/creating-the-wind-spirit/

**来源事实**

- Disney 官方案例把风暴、火、水、树叶等效果作为可传递情绪、角色意图和故事推进的表演元素。
- 不可见角色也能通过头发、布料、树叶和环境反馈被观众感知。

**设计器可采用的规则**

- 对每层特效说明其信息职责：触发、力量方向、接触、速度、遮挡转场、情绪或结果。
- 如果删除某层特效不损失叙事信息，应把它标为装饰层而非核心表演层。
- “特效遮挡时长上限”没有通用秒数，必须按关键表演是否仍可读来判断。

### E7｜AI 角色视频的一致性是已知难题，但提示词补救效果需实测

**来源**

- Li Hu et al., *Animate Anyone: Consistent and Controllable Image-to-Video Synthesis for Character Animation*, CVPR 2024：  
  https://cvpr.thecvf.com/virtual/2024/poster/31222

**来源事实**

- 论文把参考角色细节的时间一致性、动作可控性和帧间连续性列为角色图生视频的重要挑战，并以专门的参考与姿态模块处理。

**适用边界**

- 该论文证明问题存在，不证明“某一句提示词”必然解决问题。
- “减少同一时间发生的复杂变化”“重复身份锚点”“拆成多段生成”等只能标为模型适配推导，必须针对目标模型实测。
- 模型版本、输入限制和参数属于会变化的事实，每次制作专项 Skill 时应查目标模型当时的官方资料；查不到时明确写成未知。

## 不得伪装成权威结论的内容

- 环绕镜头一定比推镜更适合变身；
- 变身必须先局部后全身；
- 追逐镜头必须越来越短；
- 高燃镜头必须使用甩镜、手持、运动模糊或子弹时间；
- 某个固定秒数是所有平台或所有模型的最佳节奏；
- 只要提示词写了“角色一致”，模型就能稳定保持身份。

这些都必须通过同类型参考、目标叙事和实际生成测试判断。
