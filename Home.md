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

accept: application/json, text/plain, */*
accept-encoding: gzip, deflate, br
accept-language: zh-CN,zh;q=0.9,en;q=0.8
columns: 1,70,2,3,5,6,11,12,14,15,16,29,30,32,34,44,46,47,50,52,53,54,56,57,58,59,60,62,63,67
cookie: kbz_newcookie=1; kbzw__Session=uib7mbqc92jd6ifor8pkg0l3n6; Hm_lvt_164fe01b1433a19b507595a43bf58262=1675935931,1676363388; kbzw__user_login=7Obd08_P1ebax9aX4tviyuXk6OXWkZyh6dbc7OPm1Nq_1KKo3sSmkqauqJ-voNyVqparp6jdk9OZqdvYod6kqZatlpiyoO3K1L_RpKadrJ-tkq6CsqTIub_NjMHo79Ll2NiRq4-nl5vPyt7F4_DoicfAl5Omj6eyk8_K3peotJXhr6CggrfR5-PYz8bSrN3tpJ6so6WVrIGfwrvMrryNlOXe1N6MvsfZzOagk7vJ4tDh3qSaqpylkqSRpaeTy8LWwubipJ6so6WVrA..; Hm_lpvt_164fe01b1433a19b507595a43bf58262=1676363735
if-modified-since: Tue, 14 Feb 2023 08:29:22 GMT
init: 1
referer: https://www.jisilu.cn/web/data/cb/list
sec-ch-ua: "Chromium";v="110", "Not A(Brand";v="24", "Google Chrome";v="110"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-fetch-dest: empty
sec-fetch-mode: cors
sec-fetch-site: same-origin
user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/110.0.0.0 Safari/537.36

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

个股日行情
CREATE TABLE `xgb_symbol_data_d` (
  `symbol` char(10) NOT NULL,
  `ts` bigint NOT NULL,
  `data` text,
  `d_type` char(10) NOT NULL,
  `create_time` bigint NOT NULL,
  `update_time` bigint NOT NULL,
  `tradedate` datetime DEFAULT NULL,
  UNIQUE KEY `kzz_data_m_unique` (`symbol`,`ts`,`d_type`),
  KEY `idx_create_time` (`create_time`),
  KEY `idx_update_time` (`update_time`),
  KEY `idx_tradedate` (`tradedate`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;


日志
2023-02-14，个股，kzz日k入库；板块信息，板块成分股，kzz个股关系入库；
2023-02-15，以42193042为例，验证成分股今开>昨收的比例>=60%时，最高价是否超过开盘价；
2023-02-22，统计True * True True 和 True * False True 前一天的状态



结论1
前一天 False False True False 
All
False False Truee False	74610	0.1907384115102617
Truee False Truee Truee	68784	0.1758444028591588
Truee False Truee False	51521	0.13171201848840897
Truee False False False	11115	0.028415191582047427
False False False False	10171	0.026001881563743084
False False Truee Truee	144092	0.3683672321583786
Truee Truee Truee False	9834	0.02514035033898825
Truee Truee False False	3493	0.008929758362221473
Truee Truee Truee Truee	17544	0.04485075313679173

Truee Truee Truee Truee >=0.7

False False Truee Truee	2641	0.4478548414448024
Truee False Truee Truee	986	0.16720366287943023
Truee False Truee False	535	0.0907240969984738
False False Truee False	1110	0.18823130405290825
False False False False	127	0.02153637442767509
Truee False False False	143	0.02424961845005935
Truee Truee Truee Truee	221	0.037476683059182635
Truee Truee Truee False	113	0.01916228590808886
Truee Truee False False	21	0.0035611327793793456


False False Truee Truee >=0.7
False False Truee False	750	0.17981299448573485
Truee False Truee Truee	501	0.12011508031647088
False False Truee Truee	1975	0.4735075521457684
Truee False Truee False	401	0.09614001438503957
False False False False	143	0.03428434428194677
Truee Truee Truee False	87	0.02085830736034524
Truee Truee Truee Truee	163	0.03907935746823304
Truee False False False	87	0.02085830736034524
Truee Truee False False	64	0.015344042196116039



anti False False Truee Truee >=0.7
Truee False Truee Truee	4236	0.29591337757596925
Truee Truee Truee False	1669	0.11659098847362906
Truee Truee Truee Truee	2641	0.18449179182675515
Truee False False False	233	0.016276632902549774
Truee False Truee False	2540	0.1774362556758645
False False Truee Truee	1975	0.1379671673070206
False False Truee False	708	0.04945860984980789
Truee Truee False False	254	0.01774362556758645
False False False False	59	0.0041215508208173246