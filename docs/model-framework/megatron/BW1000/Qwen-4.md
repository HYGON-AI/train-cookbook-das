# Qwen4

## 模型简介

Qwen4-35B-A3B 是支持图文理解的多模态 MoE 模型，语言主干包含 40 层。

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
      <td><a href="https://www.modelscope.cn/models/Qwen/Qwen4-35B-A3B">Qwen4-35B-A3B</a>（SFT）</td>
      <td>megatron-bridge</td>
      <td>BF16</td><td>42.228.13.241:5000/jenkins/model_test_env/megatron:0.19.2-ubuntu22.04-dtk2610-py3.12-20261215-0914</td>
      <td>32</td>
      <td>4096</td>
      <td align="center"><a href="https://github.com/HYGON-AI/Megatron-bridge-das/blob/4e1859992f822dc5cf20585d06bdc24019277cac/examples_hcu/qwen4_35b_a3b/train_qwen4_35b_a3b_sft.sh">sft</a></td>
    </tr>
  </tbody>
</table>

### lora 微调

暂无实测数据。
