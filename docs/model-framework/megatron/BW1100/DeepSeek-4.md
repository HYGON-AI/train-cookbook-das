# DeepSeek-V4

## 模型简介

DeepSeek-V4.1-Flash，这是一款多模态混合专家（MoE）模型，主干参数量达 5520 亿，并支持高达一百万 token 的上下文长度。该模型原生支持图像和文本输入，并以自回归方式生成文本。

## 使用示例
1. 根据所用框架 查看对应框架的快速开始
    - [megatron-lm 快速开始](https://github.com/HYGON-AI/Megatron-LM-das/blob/core_v0.18.2/docs/getting-started.md)
    - [llamafactory 快速开始]()
    - [ms-swift 快速开始]()
    - [megatron-bridge 快速开始]()
2. 执行模型对应的脚本

## 模型列表

### 全参 预训练/sft

<table>
  <thead>
    <tr>
      <th rowspan="2">模型</th>
      <th rowspan="2">框架</th>
      <th rowspan="2">精度</th>
      <th rowspan="2">镜像</th>
      <th rowspan="2">推荐卡数</th>
      <th rowspan="2">序列长度</th>
      <th rowspan="2">示例脚本</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://www.modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash">DeekSeek V4.1-Flash</a></td>
      <td>ms-swift</td>
      <td>BF16</td><td>42.228.13.241:5000/jenkins/model_test_env/megatron:0.19.2-ubuntu22.04-dtk2610-py3.12-20261204-1146</td>
      <td>128</td>
      <td>131072</td>
      <td align="center"><a href="https://developer.sourcefind.cn/codes/OpenDAS/ms-swift-das/-/blob/main/examples/deepseek/guide.md">link</a></td>
    </tr>
  </tbody>
</table>

### lora 微调

<table>
  <thead>
    <tr>
      <th rowspan="2">模型</th>
      <th rowspan="2">框架</th>
      <th rowspan="2">精度</th>
      <th rowspan="2">镜像</th>
      <th rowspan="2">推荐卡数</th>
      <th rowspan="2">序列长度</th>
      <th rowspan="2">示例脚本</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>-</td>
      <td>-</td><td>-</td>
      <td>-</td>
      <td>-</td>
      <td align="center">正在适配</td>
    </tr>
  </tbody>
</table>

## HCU 适配注意

- DeepSeek-V4.1 包含dsa,mhc等融合算子, 需要dtk2610版本以上的环境