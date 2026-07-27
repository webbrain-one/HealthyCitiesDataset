# Healthy Cities：英格兰城市健康环境决定因素综合数据集

## 介绍

本仓库包含了用于生成 Nature Scientific Data 论文中描述的数据集的代码：[Healthy Cities, A comprehensive dataset for environmental determinants of health in England cities](https://www.nature.com/articles/s41597-023-02060-y)。

## 文件夹结构
```none
├── HealthyCitiesDataset
│   ├── environmental_determinants
│   │   ├── basic_statistics 
│   │   │   ├── area
│   │   │   ├── population
│   │   │   ├── boundary
│   │   │   ├── centroid
│   │   ├── health_related_behaviour_environment
│   │   ├── built_environment
│   │   │   ├── house_price
│   │   │   ├── building_density
│   │   │   ├── road_density
│   │   │   ├── street_view_features
│   │   │   ├── walkability
│   │   ├── natural_environment
│   │   │   ├── air_quality
│   │   │   ├── weather
│   ├── health_outcome
│   │   ├── physical_health
│   │   │   ├── asthma
│   │   │   ├── cancer
│   │   │   ├── dementia
│   │   │   ├── diabetes
│   │   │   ├── hyperlipidemia
│   │   │   ├── hypertension
│   │   │   ├── obesity
│   │   │   ├── covid_data
│   │   ├── mental_health
│   │   ├── life_expectancy
```

## 附加信息
对于数据的每个子部分，我们在相应的文件夹中提供了详细的 README 文件和元数据。

我们还在 `all_data.csv.zip`（请先解压）中提供了一个包含所有子部分的综合数据表。子部分被组织成一个长表格式，列定义如下：
| 列名 | 描述 | 示例 |
| ------ | -----------|-----------|
| TopCategory| 数据集的顶层类别。| HealthOutcome, EnvironmentalDeterminants|
| SecondCategory |数据集的第二层类别。| PhysicalHealth, MentalHealth, LifeExpectancy, NaturalEnvironment, BehaviourEnvironment, BuiltEnvironment, BasicStatistics|
| ThirdCategory | 数据集的第三层类别。| DementiaExpenditure, Weather, TobaccoAvailability, RoadDensity, Population |
| CityCode | 每个城市的唯一 ID。 | J01000007|
| CityName | 城市名称。 | Birmingham|
| MSOACode | 每个 MSOA 的唯一 ID。| E02001834|
| MSOAName | MSOA 名称。 |Birmingham 008 |
| Time | 数据记录的时间。对于没有时间戳的数据，该列填充为 `None`。| 2019-01-01
| Key | 记录的规格，例如 `HousePrice` 的 `Mean` 或 `LifeExpectancy` 的 `Female`） |  Mean, Female, PM2.5 |
| Value | 数据记录的值。| |
