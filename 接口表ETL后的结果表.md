# 1.用户快照表 dw_user_info_logs
 Field           | Type       | Label | Comment                                     |
+------------------------------------------------------------------------------------+
| platform        | string     |       |  IOS、ANDROID(大写)                                       
| bundle_id       | string     |       |  游戏包的id                                        
| server_id       | bigint     |       |  逻辑服id                                      
| user_id         | bigint     |       |  用户id                                  
| user_name       | string     |       |  用户名字                                
| ip              | string     |       |  ip                                        
| country         | string     |       |  国家                                        
| topic           | string     |       |  主题                                          
| value           | string     |       |  topic详细信息.json                                          
| create_time     | datetime   |       |  业务发生时间，utc+0,2017-11-27 01:01:04                                          
| create_ts       | bigint     |       |  业务发生时间戳，19位精度                                          
| create_date     | string     |       |  yyyy-mm-dd                                           
+------------------------------------------------------------------------------------+
| Partition Columns:                                                                 |
+------------------------------------------------------------------------------------+
| game_cd         | string     |    1001是放置奇兵                                           
+------------------------------------------------------------------------------------+


