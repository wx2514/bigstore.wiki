Welcome to the bigstore wiki!

# 适用场景
## 场景
1、写多读少的场景，例如：日常场景  
2、数据分析场景，支持窗口聚合，例如1分钟，1小时，1天维度的 统计分析  
3、通过JSON插件可以对接 Grafana 监控  

## 优势
1、写入速度非常快。单机可以承担 5万 TPS。集群下 机器数 * 5万 TPS  
2、支持聚合分析函数。支持窗口聚合分析函数，可以按时间维度进行窗口聚合  
3、支持水平扩展的集群模式、支持高性能的主从同步（有秒级延迟）。  

# 使用说明

## 建表
```
//静态单例 [线程安全]

private static final BigstoreClient client = new BigstoreClient(TARGET_IP, Constants.PORT, DB);

//必须要有一个分区字段，并且基本有序，一般使用时间戳作为分区字段。类型为 ：ColumnDef.LONG_ORDER_TYPE
//数值类型，检索频率低用ColumnDef.LONG_TYPE，检索频率高用 ColumnDef.LONG_FIND
//字符类型，检索频率低用ColumnDef.STRING_TYPE，检索频率高用 ColumnDef.STRING_FIND

//变长时可不设定长度，如果是定长建议设置长度，提高检索效率
List<ColumnDef> list = new ArrayList<ColumnDef>();
list.add(new ColumnDef("time", ColumnDef.LONG_ORDER_TYPE, 13));
list.add(new ColumnDef("name", ColumnDef.STRING_FIND, 10));
list.add(new ColumnDef("desc", ColumnDef.TEXT_INDEX));
list.add(new ColumnDef("extend", ColumnDef.STRING_TYPE));
list.add(new ColumnDef("extendLong", ColumnDef.LONG_FIND, 10));
list.add(new ColumnDef("menu", ColumnDef.STRING_MENU, 1));
list.add(new ColumnDef("shuzi", ColumnDef.LONG_TYPE));

client.createTable("test_table", list);

```

## 一般查询
```
//静态单例 [线程安全]
private static final BigstoreClient client = new BigstoreClient(TARGET_IP, Constants.PORT, DB);

//查询条件只支持and 不支持or（如果单字段or可以使用likeor 或 in）
//查询支持 between and, =, !=, like, likeor, likeand, in

Condition con = new Condition();
String sql = "select * from   test_table where time between 1527827155537 and  1527827156408 and  menu='menu0' and desc likeor ('*描述1*','*描述2*') and menu in('menu0','menu2') limit 0, 100"; 
con.setSql(sql);
ResponseData responseData = client.query(con);
long total = responseData.getData().getTotal();
```

## 窗口聚合查询
```
//静态单例 [线程安全]
private static final BigstoreClient client = new BigstoreClient(TARGET_IP, Constants.PORT, DB);



//聚合函数支持 scount, smin, smax, ssum
//[3600] 代表窗口大小，单位：秒。 

Condition con = new Condition();
String sql = "select scount(time)[3600] from   test_table where time between 1 and  99999999999999 and shuzi between 10 and 99  group by desc, shuzi";
con.setSql(sql);
ResponseData responseData = client.query(con);

```

## 函数支持（SQL示例）
```
//String sql = "select * from   test_table where time between 1527827155537 and  1527827156408 and  menu='menu0' and desc search '1497544081' limit 2,2";

//String sql = "select * from   test_table where time between 0 and  99999999999999 limit 100";

//String sql = "select * from test_table limit 10";

//String sql = "select * from   test_table where time between 1598346533243 and  1598346533573 limit 0, 10";



//String sql = " select * from test_table where desc likeor ('*描述1*','*描述2*') limit 100";

//String sql = " select * from test_table where id = 'sss' limit 10";

//String sql = "select * from operate_log where id = 98 limit 10";

//String sql = "select * from operate_log limit 10";

//con.setSql(sql);



//String sql = "select ssum(time) from test_table group by menu,name limit 10";

//String sql = "select scount(time)[10] from test_table where shuzi between 30 and 33 group by menu limit 10";

String sql = "select distinct(time)[10] from test_table where shuzi between 30 and 33 group by menu limit 10";

//String sql = "select count( distinct(time ))[10] from test_table where shuzi between 30 and 33 limit 10";

//String sql = "select time from test_table where time between 152782715553 and 15278271564080 and extendLong = 10 limit 10";



//String sql = "select sdelta(time)[1] as dt from test_table where shuzi between 30 and 50 and dt between 120 and 999999999999 group by menu limit 10";

//String sql = "select sdelta(time)[1] as dt from test_table where shuzi between 30 and 50 and dt likeand ('1*', '*1') group by menu limit 10";

//String sql = "select sdelta(time)[1] as dt from test_table where shuzi between 30 and 50 and dt = 122 group by menu limit 10";

//String sql = "select sdelta(time)[1] as dt from test_table where shuzi between 30 and 50 and dt = 122 group by menu limit 10";

//String sql = "select sdelta(time)[1] from test_table where shuzi between 30 and 50  group by menu limit 10";

//String sql = "select scount(time)[3600] from   test_table where time between 1 and  99999999999999 and shuzi between 10 and 99  group by desc, shuzi";

//String sql = "select ssum(shuzi)[3600], scount(shuzi)[3600] from   test_table where time between 1 and  99999999999999 and shuzi between 10 and 99 and id = 80  ";

//String sql = "select * from   test_table where time between 1 and  99999999999999 and shuzi between 10 and 99 and id = 80  ";

//String sql = "select * from test_table where time between 1 and  99999999999999 and shuzi between 10 and 20 and id between 9000 and 10000  ";

//String sql = "select * from test_table where time between 0 and 99999999999999 and id = 10000  ";

//String sql = "select * from test_table where time between 0 and 99999999999999 and shuzi in(10,11,12) and menu in('menu0', 'menu1')";

//String sql = "select * from test_table where time between 0 and 99999999999999 and menu = 'menu1' limit 0, 10";

//String sql = "select * from test_table where time between 0 and 99999999999999 and extend = 'extend72010360' ";

//String sql = "select count(dec) as ddd from test_table where time between 0 and 99999999999999  and menu in('menu0', 'menu2') limit 10";

//String sql = "select time, shuzi, dec, menu as mm from test_table where time between 0 and 99999999999999  and mm in('menu0', 'menu2') limit 10000";

//String sql = "select time, shuzi, dec, menu as mm from test_table where mm in('menu0', 'menu2') and time between 0 and 99999999999999 limit 10000";

//String sql = "select scount(time)[2] as ct from test_table where time between 0 and 99999999999999  and ct between 284946 and 99999999999999 and ct in ('475059', '111') limit 10000";

//String sql = "select segment_id, start_time, endpoint_name, latency,is_error,trace_id from segment where trace_id = 'f1d09f3cefe342aeb20003bb69e50b9d.1905.16391207894155193' and trace_id_timestamp=16391207894155193 limit 100";

//String sql = "select content from cthulhu_task_result where instance_id = 1016406845232063858";

```


# 警告
1、第一个分区字段为主分区字段，数值不能为空


