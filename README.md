# RWE 证据抽取与验证

把指南与研究文献里的研究设计、数据来源和质量核查要求整理成字段，保留段落定位和原文证据。研究问题是可追溯工作流能否在降低人工审核时间的同时改善引用质量。

**项目状态**：独立研究原型。离线演示已具备结构化抽取的评测接口、引用定位检查和错误分类。真实文献对照与模型比较待执行。

**团队与个人贡献**：这个独立样例源于我在 RWE 主题上的资料整理与工作流设计。样例单独建立，使用虚构数据和公开文档索引。

## 运行

Python 3.10+，仅用标准库。离线演示的数据、时长和 token 计数均为人工构造，用于检查评分逻辑。

```sh
python bench.py demo
```

查看 [语料索引](sources.md)、[公开资料标注试读](public-pilot.md)、[评测规范](protocol.md) 和 [合成测试输入](fixtures/demo.json)。三个演示组覆盖正确引用、丢失字段、原句不存在、原句存在但语义不支持。

## 实验接口

```sh
python bench.py extract --documents public-passages.json --method direct --model MODEL_ID --output direct.json --confirm-share
python bench.py extract --documents public-passages.json --method trace --model MODEL_ID --output trace.json --confirm-share
python bench.py score --documents public-passages.json --gold gold.json --run trace.json
```

将经核准的公开段落按示例里的 `documents` 结构保存成 JSON 数组。模型标识取自当前 Kimi API 账户，运行前通过环境设置 `MOONSHOT_API_KEY` 或 `KIMI_API_KEY`。两组使用同一模型、同一文档和字段。 `trace` 增加模型复核与确定性原句定位；模型复核的判断与人工支持判定分别记录。人工组使用相同的 `run` 结构手工填写。接口依据 [Kimi API 快速入门](https://platform.kimi.com/blog/posts/kimi-api-quick-start-guide)。

**English** A research prototype for extracting traceable evidence from public RWE documents. The offline example demonstrates the scoring rules. Live model and reviewer performance will be reported after the controlled evaluation.
