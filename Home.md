root/mt7601u/init.c: 在函数‘mt76_init_sband’中:
/root/mt7601u/init.c:535:2: 错误：隐式声明函数‘devm_kmemdup’ [-Werror=implicit-function-declaration]
  chanlist = devm_kmemdup(dev->dev, chan, size, GFP_KERNEL);
  ^
/root/mt7601u/init.c:535:11: 错误：赋值时将整数赋给指针，未作类型转换 [-Werror]
  chanlist = devm_kmemdup(dev->dev, chan, size, GFP_KERNEL);

