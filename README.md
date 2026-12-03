# Worldwide Video Game Sales Analysis | Tableau

## Project Overview

This project analyzes historical worldwide video game sales to identify market trends, regional sales distribution, popular gaming genres, top-performing platforms, best-selling video games, and leading publishers.

Interactive Tableau dashboards were developed to transform raw sales data into meaningful business insights and support data-driven decision-making within the gaming industry.

## 1. Problem Statement

The video game industry is highly competitive, with consumer preferences varying across geographical regions, gaming platforms, genres, and publishers.

Gaming companies need to understand historical sales performance and consumer preferences to optimize game development strategies, platform selection, marketing campaigns, and regional distribution.

The primary objectives of this project are to:

- Analyze historical global video game sales trends.
- Identify the highest and lowest-performing gaming genres.
- Evaluate sales distribution across geographical regions.
- Identify the top 10 best-selling video games.
- Compare gaming platforms based on sales performance.
- Identify leading publishers in the gaming industry.
- Provide actionable business recommendations based on historical sales patterns.

## 2. Dataset Description

The dataset consists of **16,598 records and 11 columns**, containing historical video game sales information.

| Column | Description |
|---|---|
| Rank | Game ranking based on global sales |
| Name | Name of the video game |
| Platform | Gaming platform |
| Year | Year of release |
| Genre | Video game category |
| Publisher | Publishing company |
| NA_Sales | North American sales |
| EU_Sales | European sales |
| JP_Sales | Japanese sales |
| Other_Sales | Sales in other regions |
| Global_Sales | Total worldwide sales |

All sales figures are expressed in millions of units.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Tableau | Data visualization and interactive dashboard development |
| CSV | Dataset storage and data source |
| GitHub | Project documentation and portfolio presentation |

**Skills Demonstrated:**

- Data quality assessment
- Data aggregation
- Data visualization
- Interactive dashboard development
- Filtering and ranking
- Business intelligence
- Sales and market analysis

## 4. Methodology

### 4.1 Data Understanding and Quality Assessment

- Examined the dataset structure and relevant attributes.
- Reviewed numerical and categorical fields.
- Identified missing values in release year and publisher columns.
- Evaluated regional and global sales metrics.

### 4.2 Exploratory Data Analysis

- Analyzed annual global sales trends.
- Compared sales across geographical regions.
- Evaluated genre-wise sales performance.
- Identified best-selling video game titles.
- Compared gaming platforms and publishers.
- Ranked categories based on aggregated global sales.

### 4.3 Data Visualization

Developed multiple visualizations in Tableau, including:

- Line charts for historical sales trends.
- Pie charts for geographical sales distribution.
- Vertical bar charts for genre comparisons.
- Horizontal bar charts for game, platform, and publisher rankings.
- Interactive genre filters for category-specific analysis.
- Color gradients and data labels for improved readability.

### 4.4 Dashboard Development

Developed two interactive dashboards to present key findings.

**Dashboard 1 – Worldwide Video Game Sales Overview**

- Global sales timeline
- Regional sales distribution
- Genre-wise sales performance
- Top 10 video games
- Interactive genre filter

<img width="1576" height="867" alt="Screenshot 2026-12-03 001452" src="https://github.com/user-attachments/assets/d67aaa50-0e8b-416f-a594-ba4569a9ff69" />


**Dashboard 2 – Market Performance Analysis**

- Best-performing genres
- Lower-performing genres within the displayed selection
- Platform-wise global sales performance
- Top 10 publishers
- Interactive genre filter

<img width="1666" height="873" alt="Screenshot 2026-12-03 001500" src="https://github.com/user-attachments/assets/7adb1ff9-4d4a-4676-a561-2821c2747eb0" />


## 5. Key Insights

### 5.1 Global Sales Trends

- The dataset records approximately **8.92 billion units** in cumulative global sales.
- Global video game sales increased significantly between the mid-1990s and 2008.
- The highest recorded annual sales occurred in **2008, with 678.90 million units**.
- Sales remained strong in 2009, reaching 667.30 million units.
- Recorded sales declined significantly after 2010.

The decline in later years may reflect incomplete historical coverage or changes in sales channels rather than an actual decline in the entire gaming industry.

### 5.2 Regional Sales Distribution

| Region | Sales (Million Units) | Market Share |
|---|---:|---:|
| North America | 4,392.95 | 49.30% |
| Europe | 2,434.13 | 27.30% |
| Japan | 1,291.02 | 14.48% |
| Other Regions | 797.75 | 8.94% |

- North America represents the largest gaming market in the dataset, accounting for approximately 49% of regional sales.
- Europe is the second-largest market, contributing approximately 27%.
- North America and Europe collectively contribute approximately 77% of recorded regional sales.
- Japan represents a significant market, while other regions have a comparatively smaller contribution.

### 5.3 Genre Performance Analysis

| Genre | Global Sales (Million Units) |
|---|---:|
| Action | 1,751.18 |
| Sports | 1,330.93 |
| Shooter | 1,037.37 |
| Role-Playing | 927.37 |
| Platform | 831.37 |
| Miscellaneous | 809.96 |
| Racing | 732.04 |
| Fighting | 448.91 |
| Simulation | 392.20 |
| Puzzle | 244.95 |
| Adventure | 239.04 |
| Strategy | 175.12 |

- Action is the highest-performing genre, generating over 1.75 billion unit sales.
- Sports and Shooter games occupy the second and third positions.
- Action, Sports, and Shooter collectively account for approximately 46.2% of global sales.
- Role-Playing and Platform games also demonstrate strong historical demand.
- Strategy, Adventure, and Puzzle games record the lowest cumulative sales.
- Genre performance highlights substantial differences in historical consumer demand across gaming categories.

### 5.4 Top 10 Best-Selling Video Games

| Rank | Video Game | Global Sales (Million Units) |
|---:|---|---:|
| 1 | Wii Sports | 82.74 |
| 2 | Grand Theft Auto V | 55.92 |
| 3 | Super Mario Bros. | 45.31 |
| 4 | Tetris | 35.84 |
| 5 | Mario Kart Wii | 35.82 |
| 6 | Wii Sports Resort | 33.00 |
| 7 | Pokémon Red/Pokémon Blue | 31.37 |
| 8 | Call of Duty: Black Ops | 31.03 |
| 9 | Call of Duty: Modern Warfare 3 | 30.83 |
| 10 | New Super Mario Bros. | 30.01 |

- Wii Sports is the best-selling video game in the dataset, with 82.74 million units sold.
- Grand Theft Auto V ranks second with 55.92 million units.
- Nintendo-associated titles occupy multiple positions in the top 10.
- Established gaming franchises such as Mario, Pokémon, Grand Theft Auto, and Call of Duty demonstrate strong historical commercial performance.

### 5.5 Platform-Wise Sales Performance

- PlayStation 2 (PS2) is the highest-performing gaming platform in the dashboard, recording 1,219.33 million unit sales.
- Xbox 360 ranks second with 954.60 million units.
- PlayStation 3 and Nintendo Wii also demonstrate strong historical sales performance.
- Nintendo DS records 759.81 million unit sales.
- Console-based gaming platforms dominate the historical sales rankings displayed in the dashboard.

### 5.6 Publisher Performance Analysis

| Publisher | Global Sales (Million Units) |
|---|---:|
| Nintendo | 1,724 |
| Electronic Arts | 1,091 |
| Activision | 704 |
| Sony Computer Entertainment | 592 |
| Ubisoft | 444 |
| Take-Two Interactive | 385 |
| THQ | 313 |
| Konami Digital Entertainment | 263 |
| Sega | 259 |
| Namco Bandai Games | 237 |

- Nintendo leads the publisher rankings with approximately 1.72 billion unit sales in the dashboard.
- Electronic Arts ranks second, followed by Activision.
- Nintendo's strong performance is supported by multiple successful gaming franchises.
- Major publishers account for a substantial portion of historical video game sales, highlighting the importance of established intellectual property and brand recognition.

## 6. Business Recommendations

### 1. Prioritise High-Demand Gaming Genres

Gaming companies should prioritise investment in Action, Sports, and Shooter games, considering their strong historical sales performance. Development decisions should also incorporate current market demand, competition, and development costs.

### 2. Optimize Regional Marketing Strategies

Publishers should allocate marketing resources according to regional demand. North America and Europe represent the largest historical markets, while localised content, language support, and region-specific promotions could help strengthen sales in Japan and emerging markets.

### 3. Adopt Multi-Platform Release Strategies

Developers should consider releasing games across multiple relevant gaming platforms to expand their potential customer base, reduce platform dependency, and maximise sales opportunities.

### 4. Strengthen Successful Gaming Franchises

Publishers should invest in proven intellectual properties through sequels, remastered editions, downloadable content, and franchise expansion. Established franchises can support customer retention and long-term commercial performance.

### 5. Improve Strategies for Lower-Performing Genres

Instead of discontinuing lower-performing genres, publishers should explore targeted marketing, niche audience segmentation, innovative gameplay mechanics, and cost-effective development strategies to improve their commercial viability.

### 6. Incorporate Modern Gaming Market Data

Gaming companies should integrate recent digital downloads, subscription services, mobile gaming, in-game purchases, and player engagement metrics into their analysis to better understand evolving consumer preferences and improve sales forecasting.


## 7. Conclusion

The Worldwide Video Game Sales Analysis project demonstrates how historical sales data can be transformed into actionable business insights using Tableau.

The analysis identifies North America and Europe as the dominant historical markets, Action as the leading genre, PlayStation 2 as the highest-performing platform, and Nintendo as the leading publisher.

The interactive dashboards provide a comprehensive view of gaming market performance and support informed decisions related to game development, product positioning, platform selection, regional marketing, and business growth.

