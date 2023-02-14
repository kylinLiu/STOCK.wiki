Welcome to the STOCK wiki!

集合竞价，今开，行业，追涨，可转债

日k,板块标签

板块涨跌幅，成分股涨跌幅

个股今开大于昨收，当日最高价于今开涨跌幅

kzz

板块

url

1.板块成分股
https://flash-api.xuangubao.cn/api/plate/plate_set?id=84058014&display_premium_stock=true
2.全部板块
https://flash-api.xuangubao.cn/api/plate/rank?field=core_avg_pcp&type=0
3.行业板块
https://flash-api.xuangubao.cn/api/plate/rank?field=core_avg_pcp&type=2
4.概念板块
https://flash-api.xuangubao.cn/api/plate/rank?field=core_avg_pcp&type=1
5.板块信息
https://flash-api.xuangubao.cn/api/plate/data?fields=plate_id,plate_name,fund_flow,rise_count,fall_count,stay_count,limit_up_count,core_avg_pcp,core_avg_pcp_rank,core_avg_pcp_rank_change,top_n_stocks,bottom_n_stocks&plates=18771249,1640169,35385585,6039890,1914418,17906113,18651017,24706738,5464089,38053809,18258169,19939217,43704990,43539673,22614482,5765970,44499598,37713330,21934737,2525138,22114510,26676721,22411474,17819721,19676882,59860753,17014769,16806857,22331201,54724617

https://flash-api.xuangubao.cn/api/plate/data?fields=plate_id,plate_name,core_avg_pcp&plates=18771249,1640169,35385585,6039890,1914418,17906113,18651017,24706738,5464089,38053809,18258169,19939217,43704990,43539673,22614482,5765970,44499598,37713330,21934737,2525138,22114510,26676721,22411474,17819721,19676882,59860753,17014769,16806857,22331201,54724617

6.kzz列表
https://www.jisilu.cn/webapi/cb/list_new/

table
板块信息表
CREATE TABLE `xgb_plate` (
  `plate` bigint NOT NULL,
  `plate_name` varchar(255) DEFAULT NULL,
  `plate_type` tinyint DEFAULT '0',
  `create_time` bigint NOT NULL,
  `update_time` bigint NOT NULL,
  PRIMARY KEY (`plate`),
  KEY `idx_plate_type` (`plate_type`),
  KEY `idx_create_time` (`create_time`),
  KEY `idx_update_time` (`update_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

个股板块关系表
CREATE TABLE `xgb_stock_plate` (
  `symbol` char(10) NOT NULL,
  `plate` bigint NOT NULL,
  `plate_type` tinyint DEFAULT '0',
  `create_time` bigint NOT NULL,
  `update_time` bigint NOT NULL,
  UNIQUE KEY `stock_plate_unique` (`symbol`,`plate`),
  KEY `idx_plate` (`plate`),
  KEY `idx_create_time` (`create_time`),
  KEY `idx_update_time` (`update_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;