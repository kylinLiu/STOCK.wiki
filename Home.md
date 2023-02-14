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


table
板块信息表
CREATE TABLE `xgb_plate` (
  `plate` bigint NOT NULL,
  `plate_name` varchar(255) DEFAULT NULL,
  `plate_type` tinyint DEFAULT '0',
  `create_time` bigint NOT NULL,
  `update_time` bigint NOT NULL,
  PRIMARY KEY (`plate`),
  KEY `idx_plate_typee` (`plate_type`),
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