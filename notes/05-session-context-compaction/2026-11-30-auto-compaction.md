# 2026-11-30：自动压缩的执行

`threshold` 是上下文达到提前压缩阈值，为后续请求腾空间；`overflow` 是已经溢出或发生符合恢复条件的截断，尝试从问题中恢复。`willRetry` 表示压缩成功后是否继续尝试未完成的请求。

例如回复已完成后达到阈值：reason 为 threshold、willRetry 为 false，压缩后不重复回答；模型因上下文过长未完成：reason 为 overflow、willRetry 为 true，压缩成功后尝试继续。overflow 也可能在回复已完成时发生，此时 willRetry 为 false。以上为帮助理解的假设例子。
