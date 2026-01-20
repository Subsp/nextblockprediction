# nextblockprediction
A Minecraft Next Block Prediction repo

## Project Structure

```
minecraft-nbp
├── data
│   ├── raw/
│   │   ├── worlds/              # 原始 Minecraft 世界 / 日志
│   │   └── build_logs/           # 玩家建造序列（json / npy）
│   ├── processed/
│   │   ├── train.npy
│   │   ├── val.npy
│   │   └── meta.json             # block2id 等
│   └── README.md
│
├── tokenizer/
│   └── block_tokenizer.py        # Block ↔ ID
│
├── datasets/
│   └── minecraft_dataset.py      # PyTorch Dataset
│
├── models/ 
│   └── deepseek_block_lm.py      # 改造后的 DeepSeek 模型
│
├── train/
│   ├── train.py
│   └── trainer.py
│
├── inference/
│   └── generate_blocks.py
│
├── configs/
│   └── base.yaml
│
├── scripts/
│   ├── preprocess.py
│   └── build_block_vocab.py
│
└── README.md
```