# 项目名称：抖音电商用户数据分析案例

## 一、 项目简介
项目使用MySQL和Tableau对来自抖音电商平台的数据集进行处理与分析。

## 二、 数据概览
- 数据来源：https://tianchi.aliyun.com/dataset/204698
- 数据总量：999 条
- 数据描述：2024年，抖音部分用户特征数据 数据由客观来源和用户自主填写组成，例如收入为用户自主填写，购买商品类型为用户花费最多的商品类型，同理总花费为购买同类商品的总花费。
- 主要字段：

| 字段名称 | 含义 |
| :--- | :--- |
| User_ID | 用户ID |
| Age | 用户年龄 |
| Gender | 用户性别 |
| Location | 用户所在地区：郊区、农村、城市 |
| Income | 用户收入水平 |
| Interests | 用户的兴趣 |
| Last_Login_Days_Ago | 用户上次登录以来的天数 |
| Purchase_Frequency | 用户进行购买的频率 |
| Average_Order_Value | 用户下单的平均价值 |
| Total_Spending | 用户消费的总金额 |
| Product_Category_Preference | 用户偏好的特定产品类别 |
| Time_Spent_on_Site_Minutes | 用户在登录状态的时间 |
| Pages_Viewed | 用户在访问期间浏览的页面数量 |
| Newsletter_Subscription | 用户是否订阅了营销活动通知 |


## 三、 数据预处理
### 1. 查看数据：
```sql
select * from user_personalized_features limit 10;
```
![前10行](images/1.png)   ![前10行](images/2.png)

查看前10行数据，可以看到`User_ID`字段和`Average_Order_Value`字段的表示有问题。

### 2.数据清洗：
- 对于`User_ID`字段，去除#号：
```sql
UPDATE user_personalized_features
SET User_ID = SUBSTRING(User_ID, 2);
```
- 对于`Average_Order_Value`字段，保留两位小数：
```sql
ALTER TABLE user_personalized_features
MODIFY Average_Order_Value DECIMAL(10,2);
```
- 缺失值检测及处理：
```sql
SELECT *
FROM user_personalized_features
WHERE User_ID IS NULL 
   OR Age IS NULL 
   OR Gender IS NULL 
   OR Location IS NULL 
   OR Income IS NULL 
   OR Interests IS NULL 
   OR Last_Login_Days_Ago IS NULL 
   OR Purchase_Frequency IS NULL 
   OR Average_Order_Value IS NULL 
   OR Total_Spending IS NULL 
   OR Product_Category_Preference IS NULL 
   OR Time_Spent_on_Site_Minutes IS NULL 
   OR Pages_Viewed IS NULL 
   OR Newsletter_Subscription IS NULL;
```
发现无缺失值。

- 重复值检测及处理：
```sql
SELECT 
    *,
    COUNT(*) AS duplicate_count
FROM 
    user_personalized_features
GROUP BY 
    User_ID,
    Age,
    Gender,
    Location,
    Income,
    Interests,
    Last_Login_Days_Ago,
    Purchase_Frequency,
    Average_Order_Value,
    Total_Spending,
    Product_Category_Preference,
    Time_Spent_on_Site_Minutes,
    Pages_Viewed,
    Newsletter_Subscription
HAVING 
    COUNT(*) > 1;
```
发现无重复值（部分字段的部分数据重复不考虑为重复值）。

## 四、 数据分析
### 1. 整体思路
![整体思路](images/3.png)

### 2. 用户分类
通过RFM模型对用户进行分类，RFM模型是一种常用的客户价值分析工具，它将每个客户的价值和重要性分为三个维度：
- R：最近一次消费时间
- F：消费频率
- M：消费金额

```sql
CREATE TABLE rfm_customer_segment AS
WITH rfm AS (
    SELECT User_ID,
           Last_Login_Days_Ago AS R,
           Purchase_Frequency  AS F,
           Total_Spending      AS M
    FROM user_personalized_features
),
rfm_score AS (
    SELECT
        User_ID,
        R, F, M,
        6 - NTILE(5) OVER (ORDER BY R) AS R_score,
        NTILE(5) OVER (ORDER BY F)     AS F_score,
        NTILE(5) OVER (ORDER BY M)     AS M_score,
        (6 - NTILE(5) OVER (ORDER BY R))
        + NTILE(5) OVER (ORDER BY F)
        + NTILE(5) OVER (ORDER BY M)   AS RFM_score
    FROM rfm
),
rfm_bins AS (
    SELECT
        MIN(RFM_score) AS min_score,
        MAX(RFM_score) AS max_score,
        (MAX(RFM_score) - MIN(RFM_score)) / 8.0 AS bin_width
    FROM rfm_score
)
SELECT
    r.User_ID,
    r.R AS Recency,
    r.F AS Frequency,
    r.M AS Monetary,
    r.RFM_score,
    CASE
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 1) THEN '流失客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 2) THEN '一般维持客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 3) THEN '新客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 4) THEN '潜力客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 5) THEN '重要挽留客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 6) THEN '重要深耕客户'
        WHEN r.RFM_score <= (b.min_score + b.bin_width * 7) THEN '重要唤回客户'
        ELSE '重要价值客户'
    END AS customer_segment
FROM rfm_score r
CROSS JOIN rfm_bins b
ORDER BY
    r.RFM_score DESC;
```
![用户分类](images/4.png)

### 3. 用户画像

在用户分类的基础上，进一步刻画用户画像，用户画像可以帮助我们了解不同用户的需求和喜好，从而为用户提供更好的服务。
```sql
CREATE TABLE analysis_customer_segments AS
WITH segment_data AS (
    SELECT
        rcs.customer_segment,
        rcs.Recency,
        rcs.Frequency,
        rcs.Monetary,
        rcs.RFM_score,
        upf.*
    FROM rfm_customer_segment rcs
    LEFT JOIN user_personalized_features upf ON rcs.User_ID = upf.User_ID
),
segment_stats AS (
    SELECT
        customer_segment,
        -- 用户规模
        COUNT(*) AS user_cnt,

        -- 人口特征
        ROUND(AVG(Age), 1) AS avg_age,
        ROUND(AVG(Income), 0) AS avg_income,

        -- 性别分布（找出主导性别）
        (SELECT Gender
         FROM segment_data sd2
         WHERE sd2.customer_segment = sd1.customer_segment
         GROUP BY Gender
         ORDER BY COUNT(*) DESC
         LIMIT 1) AS dominant_gender,

        -- 地区分布（找出主导地区）
        (SELECT Location
         FROM segment_data sd2
         WHERE sd2.customer_segment = sd1.customer_segment
         GROUP BY Location
         ORDER BY COUNT(*) DESC
         LIMIT 1) AS dominant_location,

        -- 行为特征
        ROUND(AVG(Last_Login_Days_Ago), 1) AS avg_login_gap,
        ROUND(AVG(Total_Spending), 2) AS avg_total_spending,
        ROUND(AVG(Average_Order_Value), 2) AS avg_order_value,
        ROUND(AVG(Purchase_Frequency), 2) AS avg_purchase_freq,
        ROUND(AVG(Time_Spent_on_Site_Minutes), 1) AS avg_time_min,
        ROUND(AVG(Pages_Viewed), 1) AS avg_pages_viewed,

        -- 订阅率
        ROUND(SUM(CASE WHEN Newsletter_Subscription = 'TRUE' THEN 1 ELSE 0 END) * 1.0 / COUNT(*), 2) AS sub_rate,

        -- 兴趣偏好（最多兴趣）
        (SELECT Interests
         FROM segment_data sd2
         WHERE sd2.customer_segment = sd1.customer_segment
           AND Interests IS NOT NULL AND Interests != ''
         GROUP BY Interests
         ORDER BY COUNT(*) DESC
         LIMIT 1) AS top_interest,

        -- 品类偏好（最多品类）
        (SELECT Product_Category_Preference
         FROM segment_data sd2
         WHERE sd2.customer_segment = sd1.customer_segment
           AND Product_Category_Preference IS NOT NULL AND Product_Category_Preference != ''
         GROUP BY Product_Category_Preference
         ORDER BY COUNT(*) DESC
         LIMIT 1) AS top_category
    FROM segment_data sd1
    GROUP BY customer_segment
)
SELECT
    customer_segment,
    user_cnt,
    avg_age,
    avg_income,
    dominant_gender,
    dominant_location,
    avg_login_gap,
    avg_total_spending,
    avg_time_min,
    sub_rate,
    top_interest,
    top_category
FROM segment_stats
ORDER BY
    CASE customer_segment
        WHEN '重要价值客户' THEN 1
        WHEN '重要深耕客户' THEN 2
        WHEN '重要唤回客户' THEN 3
        WHEN '重要挽留客户' THEN 4
        WHEN '潜力客户' THEN 5
        WHEN '新客户' THEN 6
        WHEN '一般维持客户' THEN 7
        WHEN '流失客户' THEN 8
        ELSE 9
    END;
```
![用户画像](images/5.png)

完整结果如下：
| customer_segment | user_cnt | avg_age | avg_income | dominant_gender | dominant_location | avg_login_gap | avg_total_spending | avg_time_min | sub_rate | top_interest | top_category |
|---------|---------|---------|---------|---------|---------|-----------------|----------|------------------|--------|---------|-------------|
| 重要价值客户 | 27 | 40.3 | 69388 | Male | Urban | 5.7 | 3751.48 | 278.2 | 0.52 | Food | Health & Beauty |
| 重要深耕客户 | 207 | 41.0 | 65031 | Male | Suburban | 10.1 | 3023.46 | 300.4 | 0.51 | Food | Electronics |
| 重要唤回客户 | 42 | 38.3 | 77290 | Female | Suburban | 6.8 | 3336.79 | 314.9 | 0.57 | Food | Apparel |
| 重要挽留客户 | 132 | 41.0 | 67446 | Female | Suburban | 14.2 | 2691.56 | 296.2 | 0.55 | Travel | Health & Beauty |
| 潜力客户 | 324 | 41.1 | 58192 | Male | Urban | 17.3 | 2536.09 | 293.1 | 0.48 | Travel | Apparel |
| 新客户 | 116 | 39.9 | 51769 | Male | Rural | 19.1 | 1706.89 | 298.0 | 0.50 | Fashion | Apparel |
| 一般维持客户 | 121 | 42.5 | 43994 | Female | Rural | 21.3 | 1417.79 | 303.5 | 0.50 | Fashion | Electronics |
| 流失客户 | 31 | 42.0 | 41305 | Female | Rural | 24.7 | 752.03 | 293.5 | 0.55 | Technology | Books |

根据上面的结果，可以刻画出大致的用户画像：
| 客户细分 | 用户画像描述 | 核心特征 |
|---------|-------------|----------|
| **重要深耕客户** | 41岁的郊区电子产品消费主力军，时尚与科技结合，消费稳定且活跃，是平台的中坚力量。 | 高活跃、高消费、郊区主导 |
| **重要挽留客户** | 40岁的郊区科技书籍爱好者男性，消费额中等但活跃度下降，需立即采取措施防止进一步流失。 | 需紧急挽留、活跃度下降 |
| **重要唤回客户** | 38岁的郊区高收入美食家男性，偏好服饰消费，虽活跃但需防止转向竞品，需强化留存。 | 高收入、需强化留存 |
| **重要价值客户** | 42岁的高收入郊区女性，食品与美妆核心消费者，活跃度高且消费强劲，是最优质的VIP客户。 | VIP客户、高收入、高活跃 |
| **潜力客户** | 42岁的郊区科技书籍爱好者男性，消费频次和金额中等，是向高价值转化的重要目标群体。 | 转化潜力大、中等消费 |
| **流失客户** | 42岁的乡村科技书籍阅读者，消费已降至最低，但仍有订阅习惯，是紧急召回对象。 | 低消费、有召回基础 |
| **新客户** | 40岁左右的乡村男性，时尚爱好者，刚刚开始在家居品类消费，是值得培养的潜力群体。 | 新用户、乡村地区 |
| **一般维持客户** | 42岁左右的乡村女性，对电子产品保持稳定但较低的消费水平，科技兴趣浓厚但购买力有限。 | 低消费、乡村用户 |

画像特征总结：
- **地域**：高价值→郊区，低价值→乡村
- **性别**：女性占优高价值，男性占优潜力用户  
- **兴趣**：科技、食品、时尚为核心
- **消费**：价值与消费额、活跃度、收入正相关
- **召回**：流失客户订阅率52%，有召回价值

<br>

**营销策略：**
| 价值排序 | 客户细分 | 营销策略定位 | 核心策略 |
|---------|---------|------------|---------|
| **1** | **重要价值客户** | 尊享服务 + 专属特权 | • 高端新品优先体验<br>• 24小时专属客服通道<br>• 消费积分兑换高端权益<br>• 生日专属礼包与个性化关怀<br>• 社交裂变激励：邀请好友获高价值奖励 |
| **2** | **重要唤回客户** | 防流失 + 深度绑定 | • 每月定期发送专属优惠券防止转向竞品<br>• 推送个性化时尚资讯和限量款信息<br>• 设置忠诚度计划，消费满额升级VIP等级<br>• 建立连续购买奖励机制，强化复购习惯 |
| **3** | **重要深耕客户** | 稳定提升 + 交叉销售 | • 推荐相关高端品类（如科技配件→时尚科技）<br>• 消费满额可升级至更高会员等级<br>• 建立科技爱好者社群，增强用户黏性<br>• 季度会员专属促销活动 |
| **4** | **重要挽留客户** | 紧急召回 + 刺激复购 | • 登录间隔超过10天触发自动召回短信<br>• 提供"回归专属"大额优惠券刺激复购<br>• 调研流失原因，针对性改善服务质量<br>• 设置7天内回归专属权益，限时生效 |
| **5** | **潜力客户** | 规模转化 + 习惯培养 | • 设计完整的新用户成长路径引导<br>• 首次购买后提供递增式优惠阶梯<br>• 基于浏览行为推荐相关兴趣品类<br>• 社交裂变：邀请新用户可获得双倍奖励 |
| **6** | **新客户** | 体验优化 + 首单转化 | • 注册即送新人专属优惠券礼包<br>• 优化购物流程，减少操作步骤<br>• 展示真实用户评价建立信任感<br>• 首单完成后发送个性化感谢信 |
| **7** | **一般维持客户** | 成本控制 + 选择性维护 | • 自动化定期触达，降低人工成本<br>• 参与低成本促销活动<br>• 针对重点品类推送优惠信息<br>• 监控活跃度变化，及时调整策略 |
| **8** | **流失客户** | 低成本召回 + 资源优化 | • 季度性大促期间发送召回短信<br>• 提供极低成本优惠券尝试召回<br>• 监控订阅状态变化，捕捉回流机会<br>• 根据ROI评估结果决定是否继续维护 |

### 4. 用户行为深度分析
#### 4.1 用户参与度指标体系构建
基于`Time_Spent_on_Site_Minutes`(用户在登录状态的时间)和`Pages_Viewed`(用户在访问期间浏览的页面数量)，创建综合参与度评分：

```sql
-- 创建用户参与度分析表
CREATE TABLE analysis_user_engagement AS
SELECT 
    CASE 
        WHEN ((CASE WHEN Time_Spent_on_Site_Minutes < 10 THEN 20
                    WHEN Time_Spent_on_Site_Minutes < 30 THEN 50
                    WHEN Time_Spent_on_Site_Minutes < 60 THEN 80
                    ELSE 100 END +
               CASE WHEN Pages_Viewed < 5 THEN 20
                    WHEN Pages_Viewed < 15 THEN 50
                    WHEN Pages_Viewed < 30 THEN 80
                    ELSE 100 END) / 2) >= 80 THEN '高参与度'
        WHEN ((CASE WHEN Time_Spent_on_Site_Minutes < 10 THEN 20
                    WHEN Time_Spent_on_Site_Minutes < 30 THEN 50
                    WHEN Time_Spent_on_Site_Minutes < 60 THEN 80
                    ELSE 100 END +
               CASE WHEN Pages_Viewed < 5 THEN 20
                    WHEN Pages_Viewed < 15 THEN 50
                    WHEN Pages_Viewed < 30 THEN 80
                    ELSE 100 END) / 2) >= 50 THEN '中参与度'
        ELSE '低参与度'
    END AS engagement_level,
    COUNT(*) AS user_count,
    ROUND(AVG(Purchase_Frequency), 2) AS avg_purchase_freq,
    ROUND(AVG(Total_Spending), 2) AS avg_spending,
    ROUND(AVG(Time_Spent_on_Site_Minutes), 2) AS avg_time_spent
FROM user_personalized_features
GROUP BY engagement_level
ORDER BY 
    CASE engagement_level
        WHEN '高参与度' THEN 1
        WHEN '中参与度' THEN 2
        WHEN '低参与度' THEN 3
    END;
```
结果如下：
![用户参与度分析](images/6.png)

#### 4.2 浏览行为与购买转化关联分析
```sql
CREATE TABLE analysis_browse_to_buy AS
SELECT
    -- 浏览深度分组
    CASE
        WHEN Pages_Viewed < 5 THEN '浅层浏览(<5页)'
        WHEN Pages_Viewed < 15 THEN '中度浏览(5-14页)'
        ELSE '深度浏览(15+页)'
    END AS browsing_depth,

    -- 浏览时长分组
    CASE
        WHEN Time_Spent_on_Site_Minutes < 10 THEN '快速浏览(<10分)'
        WHEN Time_Spent_on_Site_Minutes < 30 THEN '常规浏览(10-29分)'
        ELSE '深度浏览(30+分)'
    END AS browsing_duration,

    -- 统计指标
    COUNT(*) AS user_count,
    ROUND(AVG(Purchase_Frequency), 2) AS avg_purchase_freq,
    ROUND(AVG(Total_Spending), 2) AS avg_spending,

    -- 转化率指标
    ROUND(SUM(CASE WHEN Purchase_Frequency > 0 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS purchase_conversion_rate,
    ROUND(SUM(CASE WHEN Purchase_Frequency >= 3 THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS frequent_purchase_rate

FROM user_personalized_features
GROUP BY browsing_depth, browsing_duration
ORDER BY avg_spending DESC;
```

结果如下：
![浏览行为与购买转化](images/7.png)

#### 4.3 兴趣-偏好-购买决策路径分析
```sql
CREATE TABLE analysis_interest_preference_path AS
WITH user_clusters AS (
    SELECT 
        User_ID,
        Interests,
        Product_Category_Preference,
        CASE 
            WHEN Total_Spending = 0 THEN '未购买'
            WHEN Total_Spending < 1000 THEN '低消费'
            WHEN Total_Spending < 3000 THEN '中消费'
            ELSE '高消费'
        END AS spending_group
    FROM user_personalized_features
)
SELECT 
    Interests AS 兴趣领域,
    Product_Category_Preference AS 偏好品类,
    spending_group AS 消费水平,
    COUNT(*) AS 用户数量,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY Interests, Product_Category_Preference), 2) AS 消费分布占比
FROM user_clusters
WHERE Interests IS NOT NULL AND Interests != ''
  AND Product_Category_Preference IS NOT NULL AND Product_Category_Preference != ''
GROUP BY Interests, Product_Category_Preference, spending_group
ORDER BY 用户数量 DESC
LIMIT 20;
```
结果如下：
![兴趣-偏好-购买决策路径](images/8.png)


**分析：**<br>
- 用户参与度与转化呈明显正相关：高参与度（停留时长与浏览页数）用户具有更高的购买频次与客单价，浅层浏览用户转化率显著偏低。
- 浏览深度是重要的转化预测信号：Pages_Viewed 与 Time_Spent_on_Site_Minutes 均与 Purchase_Frequency 和 Total_Spending 正相关，深度浏览组的复购率与高消费比重较高。
- 兴趣→偏好→消费路径明确：Apparel、Electronics、Books 在不同消费层级中表现突出，且用户兴趣与品类偏好对消费水平有区分度（高消费集中在 Apparel 与 Electronics）。
- 区域差异显著：郊区为高价值核心区（ARPU、总收入、活跃度最高），城市均衡且以服装/美妆为主，农村为高频低值区，存在以电子产品为主的实用性需求。
- 召回与留存机会存在：流失客户仍具有较高订阅率，部分流失用户在 Books/Technology 类别曾有高客单消费，具备低成本召回价值。

**建议：**<br>
| 优先级 | 建议项 | 具体可执行行动 |
|--------|-------|--------------|
| **高** | **提升高参与度用户转化** | 1. 对高停留/高页数用户推送个性化限时优惠与相关推荐<br>2. 在深度浏览页增加“立即购买/加购提醒+社交证明”<br>3. 设置浏览深度触发优惠券机制 |
| **高** | **流失用户低成本召回** | 1. 对流失但有订阅的用户推送回归专属券+“曾购相似推荐”<br>2. 对 Books/Technology 高客单流失者给出定向优惠包<br>3. 建立30天未复购自动触发召回机制 |
| **中** | **区域分层运营（郊区/城市/农村）** | 1. **郊区**：强化VIP权益与高端新品投放<br>2. **城市**：复制郊区成功的产品组合与服务<br>3. **农村**：下沉价格/提升性价比、完善售后与支付分期 |
| **中** | **商品策略聚焦** | 1. 以 Apparel 为增长主轴（高价值人群优先）<br>2. Electronics 推增值服务与分期方案<br>3. Books 用于精准召回与内容营销 |
| **中** | **浏览→购买漏斗优化** | 1. 对中度浏览用户设定递进激励（首单优惠→复购阶梯）<br>2. 在浅层浏览页增加场景化推荐<br>3. 简化购买流程，减少操作步骤 |
| **低** | **数据与监控** | 1. 建立月度参与度与转化仪表盘<br>2. 按区域/人群跟踪 ROI<br>3. 设置流失预警并纳入自动化召回工作流 |

### 5. 商品分析
依据排序好的客户价值，把前面分好的RFM八类客户聚合为三类客户：重要客户、一般客户、流失客户。计算各类客户的前三偏好产品、各类客户每类偏好产品的客单、各类偏好产品在每类客户中的渗透率等等，用以分析商品和客户。
```sql
-- 创建三类客户商品偏好分析表
CREATE TABLE analysis_tier_product_insights AS
WITH tiered_customers AS (
    SELECT
        rcs.User_ID,
        CASE
            WHEN rcs.customer_segment IN ('重要价值客户', '重要深耕客户', '重要唤回客户') THEN '重要客户'
            WHEN rcs.customer_segment IN ('重要挽留客户', '潜力客户', '新客户', '一般维持客户') THEN '一般客户'
            ELSE '流失客户'
        END AS customer_tier,
        upf.Product_Category_Preference,
        upf.Average_Order_Value,
        upf.Total_Spending,
        upf.Purchase_Frequency
    FROM rfm_customer_segment rcs
    LEFT JOIN user_personalized_features upf ON rcs.User_ID = upf.User_ID
    WHERE upf.Product_Category_Preference IS NOT NULL
      AND upf.Product_Category_Preference != ''
),
tier_product_stats AS (
    SELECT
        customer_tier,
        Product_Category_Preference,
        COUNT(*) AS user_count,
        ROUND(AVG(Average_Order_Value), 2) AS avg_order_value,
        ROUND(AVG(Total_Spending), 2) AS avg_total_spending,
        ROUND(AVG(Purchase_Frequency), 2) AS avg_purchase_frequency,
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY customer_tier) AS penetration_rate
    FROM tiered_customers
    GROUP BY customer_tier, Product_Category_Preference
),
ranked_products AS (
    SELECT
        *,
        ROW_NUMBER() OVER (PARTITION BY customer_tier ORDER BY user_count DESC) AS rank_in_tier
    FROM tier_product_stats
)
SELECT
    customer_tier,
    Product_Category_Preference AS product_category,
    user_count,
    avg_order_value,
    avg_total_spending,
    avg_purchase_frequency,
    ROUND(penetration_rate, 2) AS penetration_rate_percent,
    rank_in_tier
FROM ranked_products
WHERE rank_in_tier <= 3
ORDER BY
    CASE customer_tier
        WHEN '重要客户' THEN 1
        WHEN '一般客户' THEN 2
        WHEN '流失客户' THEN 3
    END,
    rank_in_tier;
```
结果如下：
![三类客户商品偏好分析](images/9.png)

```sql
-- 创建品类渗透率对比分析表
CREATE TABLE analysis_product_penetration_comparison AS
WITH tiered_customers AS (
    SELECT
        rcs.User_ID,
        CASE
            WHEN rcs.customer_segment IN ('重要价值客户', '重要深耕客户', '重要唤回客户') THEN '重要客户'
            WHEN rcs.customer_segment IN ('重要挽留客户', '潜力客户', '新客户', '一般维持客户') THEN '一般客户'
            ELSE '流失客户'
        END AS customer_tier,
        upf.Product_Category_Preference,
        upf.Average_Order_Value
    FROM rfm_customer_segment rcs
    LEFT JOIN user_personalized_features upf ON rcs.User_ID = upf.User_ID
    WHERE upf.Product_Category_Preference IS NOT NULL
      AND upf.Product_Category_Preference != ''
),
tier_counts AS (
    SELECT
        customer_tier,
        COUNT(*) AS total_users
    FROM tiered_customers
    GROUP BY customer_tier
)
SELECT
    Product_Category_Preference AS product_category,

    -- 各层级用户数量
    SUM(CASE WHEN customer_tier = '重要客户' THEN 1 ELSE 0 END) AS important_customers,
    SUM(CASE WHEN customer_tier = '一般客户' THEN 1 ELSE 0 END) AS general_customers,
    SUM(CASE WHEN customer_tier = '流失客户' THEN 1 ELSE 0 END) AS lost_customers,

    -- 各层级渗透率
    ROUND(SUM(CASE WHEN customer_tier = '重要客户' THEN 1 ELSE 0 END) * 100.0 /
          (SELECT total_users FROM tier_counts WHERE customer_tier = '重要客户'), 2) AS important_penetration_rate,

    ROUND(SUM(CASE WHEN customer_tier = '一般客户' THEN 1 ELSE 0 END) * 100.0 /
          (SELECT total_users FROM tier_counts WHERE customer_tier = '一般客户'), 2) AS general_penetration_rate,

    ROUND(SUM(CASE WHEN customer_tier = '流失客户' THEN 1 ELSE 0 END) * 100.0 /
          (SELECT total_users FROM tier_counts WHERE customer_tier = '流失客户'), 2) AS lost_penetration_rate,

    -- 各层级平均客单价
    ROUND(AVG(CASE WHEN customer_tier = '重要客户' THEN Average_Order_Value END), 2) AS avg_order_value_important,
    ROUND(AVG(CASE WHEN customer_tier = '一般客户' THEN Average_Order_Value END), 2) AS avg_order_value_general,
    ROUND(AVG(CASE WHEN customer_tier = '流失客户' THEN Average_Order_Value END), 2) AS avg_order_value_lost

FROM tiered_customers
GROUP BY Product_Category_Preference
HAVING (important_customers + general_customers + lost_customers) > 5
ORDER BY important_customers DESC;
```

结果如下：
![品类渗透率](images/10.png)
![品类渗透率](images/11.png)

```sql
-- 创建综合商品策略分析表
CREATE TABLE analysis_product_strategy_insights AS
WITH tiered_customers AS (
    SELECT
        rcs.User_ID,
        CASE
            WHEN rcs.customer_segment IN ('重要价值客户', '重要深耕客户', '重要唤回客户') THEN '重要客户'
            WHEN rcs.customer_segment IN ('重要挽留客户', '潜力客户', '新客户', '一般维持客户') THEN '一般客户'
            ELSE '流失客户'
        END AS customer_tier,
        upf.Product_Category_Preference,
        upf.Average_Order_Value,
        upf.Total_Spending,
        upf.Purchase_Frequency
    FROM rfm_customer_segment rcs
    LEFT JOIN user_personalized_features upf ON rcs.User_ID = upf.User_ID
    WHERE upf.Product_Category_Preference IS NOT NULL
      AND upf.Product_Category_Preference != ''
),
product_metrics AS (
    SELECT
        Product_Category_Preference AS product_category,
        customer_tier,
        COUNT(*) AS user_count,
        ROUND(AVG(Average_Order_Value), 2) AS avg_order_value,
        ROUND(AVG(Total_Spending), 2) AS avg_total_spending,
        ROUND(AVG(Purchase_Frequency), 2) AS avg_purchase_frequency,
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY customer_tier) AS penetration_in_tier,
        COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (PARTITION BY Product_Category_Preference) AS tier_share_in_category
    FROM tiered_customers
    GROUP BY Product_Category_Preference, customer_tier
)
SELECT
    product_category,

    -- 重要客户数据
    MAX(CASE WHEN customer_tier = '重要客户' THEN user_count END) AS important_users,
    MAX(CASE WHEN customer_tier = '重要客户' THEN avg_order_value END) AS important_avg_order_value,
    MAX(CASE WHEN customer_tier = '重要客户' THEN penetration_in_tier END) AS important_penetration_rate,
    MAX(CASE WHEN customer_tier = '重要客户' THEN tier_share_in_category END) AS important_tier_share,

    -- 一般客户数据
    MAX(CASE WHEN customer_tier = '一般客户' THEN user_count END) AS general_users,
    MAX(CASE WHEN customer_tier = '一般客户' THEN avg_order_value END) AS general_avg_order_value,
    MAX(CASE WHEN customer_tier = '一般客户' THEN penetration_in_tier END) AS general_penetration_rate,
    MAX(CASE WHEN customer_tier = '一般客户' THEN tier_share_in_category END) AS general_tier_share,

    -- 流失客户数据
    MAX(CASE WHEN customer_tier = '流失客户' THEN user_count END) AS lost_users,
    MAX(CASE WHEN customer_tier = '流失客户' THEN avg_order_value END) AS lost_avg_order_value,
    MAX(CASE WHEN customer_tier = '流失客户' THEN penetration_in_tier END) AS lost_penetration_rate,
    MAX(CASE WHEN customer_tier = '流失客户' THEN tier_share_in_category END) AS lost_tier_share,

    -- 综合指标
    (MAX(CASE WHEN customer_tier = '重要客户' THEN user_count END) +
     MAX(CASE WHEN customer_tier = '一般客户' THEN user_count END) +
     MAX(CASE WHEN customer_tier = '流失客户' THEN user_count END)) AS total_users,

    ROUND(AVG(avg_order_value), 2) AS overall_avg_order_value

FROM product_metrics
GROUP BY product_category
ORDER BY total_users DESC;
```
结果如下：
![综合商品策略分析](images/12.png)
![综合商品策略分析](images/13.png)
![综合商品策略分析](images/14.png)

<br>

#### 分析：
- 在重要客户人群中，top3品类分别是apparel、electronic、books，其中apparel的客单价和渗透率最高，说明重要客户对apparel有较高的购买力和兴趣。
- 在一般客户人群中，top3品类分别是apparel、electronic、home&kitchen，其中apparel的客单价和渗透率最高，说明一般客户对apparel有较高的购买力和兴趣。
- 在流失客户人群中，top3品类分别是books、home&kitchen、apparel，其中books的客单价和渗透率都较高，说明流失前可能高价购买过图书；整体用户量少，但technology和books品类的客单价不低，说明还有潜在的高价值用户。
#### 建议：
- 重要客户：强化Apparel高端系列，Electronics增加增值服务，Books防流失。
- 一般客户：Apparel推性价比款，Electronics分期付款，Home&Kitchen场景营销。
- 流失客户：Books精准召回，Technology挖掘高价值，Home&Kitchen低成本挽回。
- 核心策略：以Apparel为支柱，Electronics提利润，Books防风险，Technology挖潜力。

### 6. 区域分析
#### 6.1 区域价值分析
```sql
-- 创建区域价值分析表
CREATE TABLE analysis_regional_insights AS
SELECT    
    Location,    
    COUNT(User_ID) AS User_Count, -- 人数    
    ROUND(COUNT(User_ID) * 100.0 / (SELECT COUNT(*) FROM user_personalized_features), 2) AS User_Percentage, -- 用户占比（保留2位小数）
    ROUND(AVG(Total_Spending), 2) AS Avg_ARPU, -- 区域平均用户价值    
    ROUND(AVG(Purchase_Frequency), 2) AS Avg_Purchase_Freq, -- 区域购买频率    
    ROUND(AVG(Time_Spent_on_Site_Minutes), 2) AS Avg_Time_Spent, -- 区域活跃度    
    ROUND(SUM(Total_Spending), 2) AS Total_Revenue -- 区域总收益    
FROM user_personalized_features    
GROUP BY Location    
ORDER BY Total_Revenue DESC;
```

结果如下：
![区域价值分析表](images/15.png)

<br>

#### 各地区分析：<br>
- suburban（郊区）——高价值核心区<br>
  * 特征：<br>
用户价值最高：ARPU达2,993元，比农村地区高141%<br>
总收入最大：贡献1,044,778元，占总收入42.8%<br>
活跃度最高：用户平均停留304分钟<br>
用户规模最大：349人，占比34.9%<br>
  * 用户画像：<br>
高收入家庭，注重生活品质<br>
有较强的消费能力和意愿<br>
追求便利性和优质服务<br>

- urban(城市)——均衡价值区
  * 特征：<br>
数据均衡：各项指标接近郊区，但略低<br>
用户密度高：与郊区用户数接近(344vs349)<br>
购买频率较低：7.0次，略低于郊区<br>
价值稳定：ARPU 2,938元，与郊区差距仅1.8%<br>
  * 用户画像：<br>
年轻白领，时间紧张但追求效率<br>
品牌敏感，注重便捷性<br>
价格敏感度中等<br>

- rural(农村)——高频低价值区
  * 特征：<br>
高频低值：购买频率最高(7.76次)，但ARPU最低(1,242元)<br>
价值洼地：ARPU仅为郊区的41.5%<br>
用户活跃度最低：平均停留288分钟<br>
收入贡献有限：总收入381,377元，仅为郊区的36.5%<br>
  * 用户画像：<br>
价格敏感型消费者<br>
注重实用性和性价比<br>
可能受收入水平限制<br>

#### 6.2 客户分群与区域交叉分析
统计每个地区的客户类别人数。
```sql
-- 创建地区客户人数统计表
CREATE TABLE analysis_region_customer_count AS
WITH tiered_customers AS (
    SELECT 
        upf.Location,
        CASE 
            WHEN rcs.customer_segment IN ('重要价值客户', '重要深耕客户', '重要唤回客户') THEN '重要客户'
            WHEN rcs.customer_segment IN ('重要挽留客户', '潜力客户', '新客户', '一般维持客户') THEN '一般客户'
            ELSE '流失客户'
        END AS customer_tier
    FROM rfm_customer_segment rcs
    JOIN user_personalized_features upf ON rcs.User_ID = upf.User_ID
    WHERE upf.Location IN ('Suburban', 'Urban', 'Rural')
)
SELECT 
    Location AS 地区,
    customer_tier AS 客户类别,
    COUNT(*) AS 客户人数
FROM tiered_customers
GROUP BY Location, customer_tier
ORDER BY 
    CASE Location
        WHEN 'Suburban' THEN 1
        WHEN 'Urban' THEN 2
        WHEN 'Rural' THEN 3
    END,
    CASE customer_tier
        WHEN '重要客户' THEN 1
        WHEN '一般客户' THEN 2
        WHEN '流失客户' THEN 3
    END;
```

结果如下：<br>
![地区客户类别人数](images/16.png)<br>
可以发现，
<br>
1. 地区客户结构差异显著。
![地区分析](images/17.png)
<br>

2. 重要客户分布不均衡。<br>郊区是重要客户大本营：135人，占全部重要客户的49.1%<br>
城市：101人(36.7%)，乡村：40人(14.5%)<br>
郊区重要客户数 > 城市+乡村总和
<br>

3. 客户质量梯度明显。<br>
重要客户密度：郊区(38.7%) > 城市(29.4%) > 乡村(13.1%)<br>
流失客户比例：乡村(8.1%) > 城市(2.3%) > 郊区(0.3%)<br>

**建议：**
| 执行层级 | 目标地区 | 核心策略 | 资源投入比例 | 关键行动 | 预期效果 |
|---------|---------|---------|------------|---------|---------|
| **立即执行** | **城市** | 复制郊区成功经验 | 40% | 1. 移植郊区VIP服务体系<br>2. 推广郊区验证过的产品组合<br>3. 城市客户分层运营 | 转化率提升5-8% |
| **立即执行** | **乡村** | 重点整治流失 | 30% | 1. 建立流失预警机制<br>2. 针对性优惠召回<br>3. 优化产品价格策略 | 流失率降低至5%以下 |
| **立即执行** | **郊区** | 巩固优势地位 | 30% | 1. 强化VIP专属权益<br>2. 高端新品优先投放<br>3. 预防性客户关怀 | 重要客户留存率≥95% |
| **短期跟进** | 全地区 | 跨区经验共享 | - | 1. 建立最佳实践库<br>2. 区域经理交流机制<br>3. 数据对标分析 | 运营效率提升10% |
| **监控指标** | 全地区 | 效果追踪 | - | 1. 月度客户结构分析<br>2. 区域KPI对比<br>3. 策略ROI评估 | 持续优化改进 |


#### 6.3 偏好产品类别与区域交叉分析
在每个品类中，计算各个地区客户的占比。
```sql
-- 创建品类地区分布分析表（按品类）
CREATE TABLE analysis_category_location_distribution AS
SELECT    
    Product_Category_Preference,    
    Location,    
    COUNT(User_ID) AS User_Count,    
    ROUND(COUNT(User_ID) * 100.0 / SUM(COUNT(User_ID)) OVER (PARTITION BY Product_Category_Preference), 2) AS Pct_Of_Category -- 该地区用户在该偏好类别中的占比（保留2位小数）
FROM    
    user_personalized_features    
WHERE    
    Product_Category_Preference IS NOT NULL
    AND Product_Category_Preference != ''  -- 排除空值
    AND Location IN ('Suburban', 'Urban', 'Rural')  -- 只包含三个主要地区
GROUP BY    
    Product_Category_Preference, Location    
ORDER BY    
    Product_Category_Preference, Pct_Of_Category DESC;
```
结果如下：
![在每个品类中，计算各个地区客户的占比。](images/18.png)
<br>

在每个地区中，计算各个品类购买的占比。
```sql
-- 创建品类地区分布分析表（按地区）
CREATE TABLE analysis_location_category_preference AS
SELECT
    Location,
    Product_Category_Preference,
    COUNT(User_ID) AS User_Count,
    COUNT(User_ID) * 100.0 / SUM(COUNT(User_ID)) OVER (PARTITION BY Location) AS Pct_In_Location -- 该偏好类别在该地区的用户占比
FROM
    user_personalized_features
WHERE
    Product_Category_Preference IS NOT NULL
GROUP BY
    Location, Product_Category_Preference
ORDER BY
    Location, Pct_In_Location DESC;
```
结果如下：
![在每个地区中，计算各个品类客户的占比。](images/19.png)

**核心分析发现：**
1. 地区主导品类特征<br>
农村：电子产品(22.80%)主导，服装(21.82%)次之<br>
郊区：书籍(22.35%)主导，电子产品(21.78%)次之<br>
城市：服装(23.26%)主导，健康美妆(20.35%)次之<br
2. 品类地区集中度<br>
服装：城市集中度最高(36.70%)，城乡分布相对均衡<br>
书籍：郊区绝对优势(39.39%)，城市(31.82%)、农村(28.79%)<br>
电子产品：郊区主导(36.36%)，农村(33.49%)表现突出<br>
健康美妆：城市主导(37.63%)，城乡梯度明显<br>
家居厨房：城市主导(35.98%)，农村(33.33%)较强<br>

3. 关键洞察<br>
郊区知识消费特征：书籍和电子产品双高，显示高教育水平和科技敏感度<br>
城市时尚健康导向：服装和美妆领先，符合都市生活方式<br>
农村实用科技偏好：电子产品需求旺盛，可能与生活改善需求相关<br>
品类地区匹配度高：各品类在最具优势地区形成明显聚集<br>

**建议：**
| 地区 | 优势品类（当前表现） | 劣势品类（需提升） | 核心优化策略 | 跨地区扩张建议 | 目标KPI |
|------|-------------------|------------------|------------|--------------|---------|
| **农村** | Electronics电子产品(22.80%) | Health & Beauty健康美妆(16.29%) | 1. 巩固电子产品售后服务网络<br>2. 开发农村实用工作装系列<br>3. 美妆基础线价格下沉至农村区间 | 1. 承接郊区电子产品高端线溢出需求<br>2. 从城市美妆用户中挖掘下沉市场机会<br>3. 与郊区共享家居产品供应链 | 1. 电子产品份额保持23%+<br>2. 美妆占比提升至18%<br>3. 家居提升至22% |
| **郊区** | Books书籍(22.35%)<br>Electronics电子产品(21.78%) | Home & Kitchen家居(16.62%) | 1. 书籍+电子产品知识套装捆绑销售<br>2. 开发郊区家庭休闲专供服装线<br>3. 提升家居产品设计感和品质 | 1. 向城市输出电子阅读和有声书模式<br>2. 向农村输出电子产品售后服务标准<br>3. 承接城市高端家居需求外溢 | 1. 书籍+电子双品类占比保持44%+<br>2. 服装占比提升至22%<br>3. 家居占比提升至20% |
| **城市** | Apparel服装(23.26%)<br>Health & Beauty健康美妆(20.35%) | Books书籍(18.31%)<br>Electronics电子产品(18.31%) | 1. 服装+美妆时尚生活方式组合营销<br>2. 推广智能家居和便携电子设备<br>3. 电子书/有声书阅读推广计划 | 1. 向郊区输出时尚潮流和品牌影响力<br>2. 向农村输出基础美妆产品和理念<br>3. 与郊区共享高端电子产品资源 | 1. 服装+美妆双品类占比保持44%+<br>2. 书籍占比提升至20%<br>3. 电子产品占比提升至20% |


## 五、Tableau仪表盘展示
用tableau分别做了RFM客户类型分布环形图、RFM客户类型的平均总消费与平均总收入条形折线组合图、客户浏览深度与购买率转化的漏斗图、商品品类在重要客户中的客单价与渗透率的四象限图、地区中的客户分布热力图、地区中的品类分布热力图、各地区消费方形图。<br>

![Tableau仪表盘展示](images/仪表盘.png)