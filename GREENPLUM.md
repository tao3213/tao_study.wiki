http://blog.csdn.net/mavs41/article/details/44918529
[优化篇](http://blog.csdn.net/u012948976/article/details/52695397#1-vacuum)
1、数据写入、查询分别使用不同的用户，GP创建用户时为不同用户指定不同的资源队列
2、用group by对distinct改写，因为DISTINCT要进行排序操作
3、用UNION ALL加GROUP BY的方式对UNION改写
4、尽量使用GREENPLUM自身提供的聚合函数和窗口函数去完成一些复杂的分析
