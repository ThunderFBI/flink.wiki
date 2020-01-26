# 水印watermark
水印的概念在flink里面算一个进阶知识点。在理解了时间窗口timewindow的前提下，使用好watermark是对于精确化实时统计以及flink的进阶必备条件。网上有很多watermark的讲解，但是都是抄来抄去，或者直接翻译外文原理略感生涩，比较好的watermark入门介绍：https://blog.csdn.net/u013560925/article/details/82285631
。
如果要进阶，一定要读懂这篇文章：https://blog.csdn.net/xorxos/article/details/80715113
，里面作者通过自己跑的一个demo，详细讲解了window计算的触发条件，对于真正理解实时计算何时算怎么算有非常大的帮助。https://blog.csdn.net/weixin_34233421/article/details/92531586
，这篇文章介绍了水位线的类型，帮助我们实战中做比如实时大盘监控有帮助思路。

# 检查点checkpoint
检查点的概念只是为了flink做高可用时的一个技术实现方案，保障消息处理的at least once，at most once，exactly once等语义。介绍比较透彻也算深入的可以参考简书中的这篇文章：https://www.jianshu.com/p/9b10313fde10
。