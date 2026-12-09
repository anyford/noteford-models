# Noteford 模型文件

Noteford 搜索“精排”用的模型，转换成 Core ML 格式（8 位权重），供 App 在 设置 → 搜索与索引 里按需下载。文件在 [Releases](../../releases) 里。

| 模型 | 来源 | 许可证 |
| --- | --- | --- |
| bge-reranker-base | [BAAI/bge-reranker-base](https://huggingface.co/BAAI/bge-reranker-base) | MIT |
| bge-reranker-v2-m3 | [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3) | Apache License 2.0 |

模型由北京智源人工智能研究院（BAAI）发布。这里的文件只做了格式转换和权重量化（PyTorch → Core ML，8 位），没有重新训练。各模型的许可证见 [LICENSES.md](LICENSES.md)。

## 文件命名

Release 附件不能带文件夹，所以文件名是“模型编号--路径”，路径里的 `/` 换成了 `--`。例如：

```
bge-reranker-base--Reranker.mlpackage--Data--com.apple.CoreML--weights--weight.bin
→ bge-reranker-base/Reranker.mlpackage/Data/com.apple.CoreML/weights/weight.bin
```

`reranker-vocab.tsv` 是分词词表（每行“词片<TAB>分数”，行号即编号），取自原模型的 `tokenizer.json`。
