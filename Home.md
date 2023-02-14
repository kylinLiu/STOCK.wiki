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

table
个股板块关系表
CREATE TABLE `stock_plate` (
  `symbol` char(10) NOT NULL,
  `plate` bigint NOT NULL,
  `plate_type` tinyint DEFAULT '0',
  UNIQUE KEY `stock_plate_unique` (`symbol`,`plate`),
  KEY `idx_plate` (`plate`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;