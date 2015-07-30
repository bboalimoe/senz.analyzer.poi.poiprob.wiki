API Blueprint
=============

FORMAT: 1A
HOST: http://senz-senz-analyzer-poi-poiprob.daoapp.io/

# senz.analyzer.poi.poiprob

提供服务用以初始化模型，训练模型，以及用训练好的模型分类。

## Group Algorithm

Resources related to algorithm in the API.

## Init GMM [/create/]

根据输入的参数和数据库中的config初始化模型

### Create Init Models [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ covariance_type(string, optional, dafault 'full'): model covariance type
+ covariance_value(float, optional, default 1.0): model covariance value
+ n_components(int, optional, default 24): model n_components

+ Request (application/json)
    
    + Headers
            
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Body

            {
                "covariance_type": "full",
                "covariance_value": 1,
                "n_components": 24
            }

+ Response 201 (application/json)

        {
            "code": 0,
            "message": "success",
            "result": ""
        }


## Train GMM Randomly [/trainRandomly/]

随机训练(输入的algo_type和tag对应的)模型

### Request Train GMM Randomly [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ sourceTag(string): model tag
+ targetTag(string): after train tag
+ covariance(float, optional, default 3600000 (1 hour)): sequence covariance. And seq means are from `config` table
+ algo_type(string, optional, default 'gmm'): algrithom type

+ Request (application/json)

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string
    
    + Body
    
            {
                "sourceTag": "init_model",
                "targetTag": "randomTrain",
            }
        
+ Response 201 (application/json)

        {
            "code": 0,
            "message": "success",
            "result": ""
        }
        

## Train GMM With Sequence [/trainWithSeq/]

使用输入的序列训练模型

### Train GMM with Seq [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ tag(string): model tag
+ poi_label(string): model label
+ seq(list): observation sequence, assert len(seq) >= n_component 
+ description(string): train message
+ algo_type(string, optional, default 'gmm'): algrithom type

+ Request (application/json)

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Body
    
            {
                "tag": "init_model",
                "poi_label": "poi#healthcare",
                "seq": [
                    1,
                    2,
                    3,
                    4,
                    5
                ],
                "description": "train demo"
            }
            
+ Response 201 (application/json)

        {
            "code": 0,
            "message": "success",
            "result": ""
        }

        
## Train GMM [/train/]

使用数据库中的数据训练模型

### Train GMM with seq in db [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ tag(string): model tag
+ poi_label(string): model label
+ description(string): train message
+ seq_type(int, optional, default 0): 0 代表用未被训练的数据训练，1 代表用所有数据训练
+ algo_type(string, optional, default 'gmm'): algrithom type

+ Request (application/json)

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Body

            {
                "tag": "init_model",
                "poi_label": "poi#healthcare",
                "description": "train demo"
            }
            
+ Response 201 (application/json)

        {
            "code": 0,
            "message": "success",
            "result": ""
        }
        

## Classify [/classify/]

用已训练好的模型对输入seq进行分类

### classify seq using models [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ tag(string): model tag
+ pois(list): list of poi labels
+ seq(list): observation sequence
+ algo_type(string, optional, default 'gmm'): algrithom type
+ Request (application/json)

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Body
    
            {
                "tag": "random_train",
                "seq": [ 3600000]，
                "pois": ["home", "office", "hotel"],
            }
            
+ Response 201 (application/json)

        {
            "code": 0,
            "message": "success",
            "result": ""
        }


## locationprob [/locationprob/]

推测用户将去poi的可能性

### location to poiprob [POST]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string
+ userId(string): user id
+ user_trace(list): elems are dict
+ dev_key(string): currently 'senz'
+ Request (application/json)

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Body
    
            {
              "userId": "5588d20be4b0dc547bacb2ce",
              "dev_key": "senz",
              "user_trace": [
                {
                  "timestamp": 1436486400000,
                  "location": {
                    "latitude": 39.987433,
                    "__type": "GeoPoint",
                    "longitude": 116.438513
                  }
                }
              ]
            }     
            
+ Response 201 (application/json)

        {
        	"message": "success",
        	"code": 0,
        	"results": {
        		"pois": [
        			{
        				"timestamp": 1436486400000,
        				"pois": [
        					{
        						"title": "芍药居5号院",
        						"address": "太阳宫",
        						"location": {
        							"latitude": 39.981453,
        							"longitude": 116.431976
        						},
        						"_distance": 0,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "9263929552708456988",
        						"_dir_desc": "内"
        					},
        					{
        						"title": "对外经济贸易大学",
        						"address": "惠新东街10号",
        						"location": {
        							"latitude": 39.981434,
        							"longitude": 116.430954
        						},
        						"_distance": 88,
        						"type": {
        							"source": "tencent",
        							"type": "大学",
        							"mapping_type": "unkown"
        						},
        						"id": "11509550797047545467",
        						"_dir_desc": "东"
        					},
        					{
        						"title": "芍药居2号院",
        						"address": "北京市朝阳区芍药居2号院1号",
        						"location": {
        							"latitude": 39.980679,
        							"longitude": 116.431984
        						},
        						"_distance": 86.4,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "12472555207126328177",
        						"_dir_desc": "北"
        					},
        					{
        						"title": "神舟商旅酒店(芍药居店)",
        						"address": "北京市朝阳区芍药居甲三号院甲三号楼(对外经贸大学东门对面)        ",
        						"location": {
        							"latitude": 39.981258,
        							"longitude": 116.431984
        						},
        						"_distance": 21.8,
        						"type": {
        							"source": "tencent",
        							"type": "经济型酒店",
        							"mapping_type": "unkown"
        						},
        						"id": "17585453796931759641",
        						"_dir_desc": "北"
        					},
        					{
        						"title": "吉利家园",
        						"address": "太阳宫",
        						"location": {
        							"latitude": 39.981464,
        							"longitude": 116.43293
        						},
        						"_distance": 80.5,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "4169589921550371832",
        						"_dir_desc": "西"
        					},
        					{
        						"title": "神舟商务酒店购物街",
        						"address": "北京市朝阳区育慧南路",
        						"location": {
        							"latitude": 39.98114,
        							"longitude": 116.431664
        						},
        						"_distance": 43.9,
        						"type": {
        							"source": "tencent",
        							"type": "商业步行街",
        							"mapping_type": "unkown"
        						},
        						"id": "15393004229474340993",
        						"_dir_desc": ""
        					},
        					{
        						"title": "对外经济贸易大学虹远楼",
        						"address": "北京市朝阳区惠新东街10号(中日友好医院北侧)",
        						"location": {
        							"latitude": 39.982098,
        							"longitude": 116.430664
        						},
        						"_distance": 133,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "13977279533584913141",
        						"_dir_desc": "东南"
        					},
        					{
        						"title": "芍药居4号院",
        						"address": "文学馆路",
        						"location": {
        							"latitude": 39.982376,
        							"longitude": 116.432907
        						},
        						"_distance": 129.9,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "15317958825010779300",
        						"_dir_desc": "西南"
        					},
        					{
        						"title": "芍药居14号院",
        						"address": "北京市朝阳区",
        						"location": {
        							"latitude": 39.981419,
        							"longitude": 116.434479
        						},
        						"_distance": 213.5,
        						"type": {
        							"source": "tencent",
        							"type": "住宅小区",
        							"mapping_type": "unkown"
        						},
        						"id": "17757967159457628427",
        						"_dir_desc": "西"
        					}
        				],
        				"location": {
        					"latitude": 39.987433,
        					"__type": "GeoPoint",
        					"longitude": 116.438513
        				},
        				"user_place": [
        					{
        						"ratio": 0.8125,
        						"objectId": "559d6e47e4b032543bc125f1",
        						"estimateTime": 8400,
        						"timeEnd": -1,
        						"timeStart": -1,
        						"tag": "home",
        						"location": {
        							"latitude": 39.9874522,
        							"__type": "GeoPoint",
        							"longitude": 116.4383624
        						},
        						"updatedAt": "2015-07-08T18:39:03.040Z",
        						"createdAt": "2015-07-08T18:39:03.040Z",
        						"user": {
        							"className": "_User",
        							"__type": "Pointer",
        							"objectId": "5588d20be4b0dc547bacb2ce"
        						}
        					}
        				]
        			}
        		],
        		"poi_probability": [
        			{
        				"life_service": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"ticket_agent": 0,
        						"electricity_office": 0,
        						"housekeeping": 0,
        						"talent_market": 0,
        						"telecom_offices": 0,
   
        					}
        				},
        				"infrastructure": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"other_infrastructure": 0,
        						"public_utilities": 0,
        						"traffic": 0,
        						"toll_station": 0
        					}
        				},
        				"shopping": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"gift_store": 0,
        						"convenience_store": 0,
        						"bike_store": 0,
        						"photography_store": 0,
        						"pawnshop": 0,
        						"flea_market": 0
        					}
        				},
        				"finance": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"insurance_company": 0,
        						"atm": 0,
        						"security_company": 0,
        						"bank": 0
        					}
        				},
        				"office": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"work_office": 0
        					}
        				},
        				"entertainment": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"coffee": 0,
        						"outdoor": 0,
        						"bar": 0,
        						"odeum": 0,
        						"cinema": 0,
        						"game_room": 0,
        						"ktv": 0,
        						"resort": 0,
        						"night_club": 0,
        						"bath_sauna": 0,
        						"internet_bar": 0
        					}
        				},
        				"estate": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"business_building": 0,
        						"residence": 0
        					}
        				},
        				"hotel": {
        					"level1_prob": 0.5,
        					"level2_prob": {
        						"economy_hotel": 0,
        						"hotel": 0.5,
        						"motel": 0,
        						"guest_house": 0,
        						"hostel": 0
        					}
        				},
        				"auto_related": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"car_maintenance": 0,
        						"parking_plot": 0,
        						"auto_repair": 0,
        						"gas_station": 0,
        						"car_wash": 0,
        						"motorcycle": 0,
        						"auto_sale": 0
        					}
        				},
        				"dining": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"chinese_restaurant": 0,
        						"cooler": 0,
        						"dessert": 0,
        					}
        				},
        				"exhibition": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"exhibition_hall": 0,
        						"convention_center": 0,
        						"library": 0,
        						"gallery": 0,
        						"museum": 0,
        						"science_museum": 0
        					}
        				},
        				"healthcare": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"emergency_center": 0,
        						"clinic": 0,
        						"drugstore": 0,
        						"hospital": 0
        					}
        				},
        				"home": {
        					"level1_prob": 0.5,
        					"level2_prob": {
        						"home": 0.5
        					}
        				},
        				"education": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"adult_education": 0,
        						"technical_school": 0,
        						"training_institutions": 0,
        						"university": 0,
        						"kinder_garten": 0,
        						"primary_school": 0,
        						"high_school": 0
        					}
        				},
        				"scenic_spot": {
        					"level1_prob": 0,
        					"level2_prob": {
        						"scenic_spot": 0
        					}
        				}
        			}
        		]
        	}
        }        

## is_alive [/isAlive/]

### test if server is alive [GET]

+ X-request-Id(string): 每次请求在headers里必须带上，可以是任意string

    + Headers
    
            X-request-Id: (example)"5577f12ee4b01db3e6e6bd9f", can be any string

    + Response 200 (application/json)
    
            {
                "code": 0,
                "message": "Alive"
            }