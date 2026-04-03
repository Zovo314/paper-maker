# 毕业论文项目文件结构模板

使用 paper-maker skill 时，按以下结构组织文件：

```
Paper/
│
├── 开题报告.md                # Phase 0 产出
│
├── 论文总纲.md                # Phase 3 第一层：全局结构与一致性约定
│
├── 大纲/                      # Phase 3 第二层：每章详细大纲
│   ├── 第1章.md
│   ├── 第2章.md
│   ├── 第3章.md
│   ├── 第4章.md
│   └── 第5章.md
│
├── chapters/                  # Phase 3 第三层：每章正文
│   ├── 第1章.md
│   ├── 第2章.md
│   ├── 第3章.md
│   ├── 第4章.md
│   └── 第5章.md
│
├── references/                # Phase 1 产出
│   ├── 文献库.md              # 所有文献的结构化记录
│   └── 文献综述框架.md         # 按维度分类的综述骨架
│
├── experiments/               # Phase 2 产出
│   ├── README.md              # 环境配置 + 一键复现说明
│   ├── requirements.txt       # 依赖锁定
│   ├── config/                # 实验配置（与代码分离）
│   │   ├── default.yaml
│   │   └── ablation/
│   ├── code/                  # 实验代码
│   │   ├── data/              # 数据处理
│   │   ├── models/            # 模型定义
│   │   ├── train.py           # 训练入口
│   │   ├── evaluate.py        # 评估入口
│   │   └── utils/             # 工具函数
│   ├── scripts/               # 运行脚本
│   │   ├── run_main.sh
│   │   └── run_ablation.sh
│   └── results/               # 实验输出
│       ├── logs/              # 训练日志
│       ├── checkpoints/       # 模型存档
│       └── figures/           # 结果图表
│
├── 实验方案.md                 # Phase 2 实验设计文档
├── 实验结果.md                 # Phase 2 结果汇总
│
├── figures/                   # 论文中使用的所有图表
│   ├── fig3-1-framework.pdf   # 矢量格式
│   ├── fig3-1-framework.png   # 位图备份
│   └── ...
│
├── 论文终稿.md                 # Phase 4 合并定稿
│
└── 答辩/                      # Phase 5 产出
    ├── 答辩PPT.md             # PPT内容/脚本
    └── 答辩QA.md              # 预判问答
```

## 文件命名说明

- 中文文件名用于论文文档（方便用户理解）
- 英文目录名用于代码目录（避免编码问题）
- 图表文件名格式：`fig{章号}-{序号}-{简述}.{格式}`
