### Портфолио проекта по аналитике продаж на базе Sample-Superstore 
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

Проект демонстрирует полный цикл аналитической работы:

- Моделирование данных в PostgreSQL
- Написание аналитических SQL-запросов
- Создание интерактивной панели управления Power BI
- Бизнес-аналитика на основе данных о продажах

### Бизнес-вопросы:

- Какие продукты приносят наибольшую прибыль?
- Какие продукты приносят наибольшие убытки?
- Как меняется выручка от продажи продуктов с течением времени?
- Какие категории продуктов сочетают в себе высокую выручку и прибыльность?
- Какие продукты компании следует продвигать, а какие требуют оптимизации?

### Ключевые выводы:

- Наибольшую прибыль приносит ограниченное число продуктов, что указывает на то, что на финансовые результаты компании в значительной степени влияют несколько наиболее успешных позиций. 
- Группа продуктов стабильно приносит убытки, что указывает на необходимость пересмотра ценообразования, политики скидок или ассортимента. 
- Выручка от продажи продуктов меняется с течением времени, отражая колебания потребительского спроса в разные периоды. 
- Категория «Технологии» демонстрирует наилучшие финансовые показатели, сочетая высокую выручку с высокой прибыльностью. 
- Прибыльность продуктов значительно различается в зависимости от категории, что указывает на возможности оптимизации продуктового портфеля и сосредоточения внимания на более прибыльных позициях.

 ### DataBase Schema:
  <img width="736" height="733" alt="Снимок экрана 2026-07-31 191014" src="https://github.com/user-attachments/assets/c21c5c4a-408c-4b38-a683-971b70d274f2" />

### SQL Scripts

### Sales Performance by Category

```sql
SELECT
    p.category,
    ROUND(SUM(o.sales), 2) AS total_sales,
    ROUND(SUM(o.profit), 2) AS total_profit,
    ROUND(AVG(o.discount), 2) AS avg_discount,
    SUM(o.quantity) AS total_quantity
FROM public_orders o
JOIN public_products p
ON o.product_id = p.product_id
GROUP BY p.category
ORDER BY total_sales DESC;
```
### Top 10 Customers by Profit

```sql
SELECT
    c.customer_name,
    ROUND(SUM(o.sales),2) AS revenue,
    ROUND(SUM(o.profit),2) AS profit,
    COUNT(DISTINCT o.order_id) AS total_orders
FROM public_orders o
JOIN public_customers c
ON o.customer_id = c.customer_id
GROUP BY c.customer_name
ORDER BY profit DESC
LIMIT 10;
```
### Monthly Sales Trend

```sql
SELECT
    DATE_TRUNC('month', order_date) AS month,
    ROUND(SUM(sales),2) AS revenue,
    ROUND(SUM(profit),2) AS profit
FROM public_orders
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY month;
```
### POWERBI Schema 
<img width="1105" height="408" alt="Снимок экрана 2026-07-27 165433" src="https://github.com/user-attachments/assets/10fdf037-0114-4845-b45b-2cfc07f910ee" />

## Dashboard Pages
<img width="1039" height="603" alt="Снимок экрана 2026-08-03 204128" src="https://github.com/user-attachments/assets/b0cef81e-4789-4d2c-9432-7a6612caefa9" />
<img width="1024" height="610" alt="Снимок экрана 2026-08-03 204120" src="https://github.com/user-attachments/assets/7dff2de9-379a-437b-885e-70f4bee7b6d9" />
<img width="897" height="566" alt="Снимок экрана 2026-08-03 204112" src="https://github.com/user-attachments/assets/9c5c5a4b-08b0-415f-9548-c8d8e330d800" />
