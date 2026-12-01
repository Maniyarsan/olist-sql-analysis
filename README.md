# olist-sql-analysis
SQL analysis of Brazilian e-commerce data using MySQL (joins, CTEs, window functions)  

create database olist;

CREATE TABLE customers (
  customer_id VARCHAR(50) PRIMARY KEY,
  customer_unique_id VARCHAR(50),
  customer_zip_code_prefix VARCHAR(10),
  customer_city VARCHAR(100),
  customer_state VARCHAR(5)
);

CREATE TABLE orders (
  order_id VARCHAR(50) PRIMARY KEY,
  customer_id VARCHAR(50),
  order_status VARCHAR(20),
  order_purchase_timestamp DATETIME,
  order_approved_at DATETIME,
  order_delivered_carrier_date DATETIME,
  order_delivered_customer_date DATETIME,
  order_estimated_delivery_date DATETIME
);

CREATE TABLE order_items (
  order_id VARCHAR(50),
  order_item_id INT,
  product_id VARCHAR(50),
  seller_id VARCHAR(50),
  shipping_limit_date DATETIME,
  price DECIMAL(10,2),
  freight_value DECIMAL(10,2)
);

CREATE TABLE order_payments (
  order_id VARCHAR(50),
  payment_sequential INT,
  payment_type VARCHAR(30),
  payment_installments INT,
  payment_value DECIMAL(10,2)
);

CREATE TABLE order_reviews (
  review_id VARCHAR(50),
  order_id VARCHAR(50),
  review_score INT,
  review_comment_title TEXT,
  review_comment_message TEXT,
  review_creation_date DATETIME,
  review_answer_timestamp DATETIME
);

CREATE TABLE products (
  product_id VARCHAR(50) PRIMARY KEY,
  product_category_name VARCHAR(100),
  product_name_lenght INT,
  product_description_lenght INT,
  product_photos_qty INT,
  product_weight_g INT,
  product_length_cm INT,
  product_height_cm INT,
  product_width_cm INT
);

CREATE TABLE sellers (
  seller_id VARCHAR(50) PRIMARY KEY,
  seller_zip_code_prefix VARCHAR(10),
  seller_city VARCHAR(100),
  seller_state VARCHAR(5)
);

CREATE TABLE product_category_name_translation (
  product_category_name VARCHAR(100),
  product_category_name_english VARCHAR(100)
);



LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_customers_dataset.csv'
INTO TABLE customers
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;

LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_sellers_dataset.csv'
INTO TABLE sellers
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;

LOAD DATA LOCAL INFILE 'D:/SQL/olist/product_category_name_translation.csv'
INTO TABLE product_category_name_translation
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;

-- Orders: empty dates must become NULL

LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_orders_dataset.csv'
INTO TABLE orders
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(order_id, customer_id, order_status, @purchase, @approved, @carrier, @delivered, @estimated)
SET order_purchase_timestamp = NULLIF(@purchase,''),
    order_approved_at = NULLIF(@approved,''),
    order_delivered_carrier_date = NULLIF(@carrier,''),
    order_delivered_customer_date = NULLIF(@delivered,''),
    order_estimated_delivery_date = NULLIF(@estimated,'');

LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_order_items_dataset.csv'
INTO TABLE order_items
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;

LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_order_payments_dataset.csv'
INTO TABLE order_payments
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES;

LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_order_reviews_dataset.csv'
INTO TABLE order_reviews
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(review_id, order_id, review_score, review_comment_title, review_comment_message, @created, @answered)
SET review_creation_date = NULLIF(@created,''),
    review_answer_timestamp = NULLIF(@answered,'');



LOAD DATA LOCAL INFILE 'D:/SQL/olist/olist_products_dataset.csv'
INTO TABLE products
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(product_id, product_category_name, @a, @b, @c, @d, @e, @f, @g)
SET product_name_lenght = NULLIF(@a,''),
    product_description_lenght = NULLIF(@b,''),
    product_photos_qty = NULLIF(@c,''),
    product_weight_g = NULLIF(@d,''),
    product_length_cm = NULLIF(@e,''),
    product_height_cm = NULLIF(@f,''),
    product_width_cm = NULLIF(@g,'');
    
select * from orders;
select * from order_payments;
select * from product_category_name_translation;
select * from order_items;

-- 1. monthly income 

select date_format(order_purchase_timestamp,'%Y-%M')as month, round(sum(op.payment_value)) as total   from orders as o 
join order_payments as op on op.order_id=o.order_id
where o.order_status='delivered'
group by month;

-- 2. top 10 categories by sales

select pc.product_category_name_english as category, sum(price) as total from order_items as o 
join products as p on p.product_id=o.product_id
join product_category_name_translation as pc on p.product_category_name=pc.product_category_name
group by category
order by total
limit 10;

-- 3.Customers and orders by state

select count(distinct c.customer_unique_id)as coustomers,
count(o.order_id) as orders,
 c.customer_state as state  from customers as c
join orders as o on o.customer_id=c.customer_id
group by state
order by orders desc;

-- 4. Late deliveries vs review score

with delivery as (
select order_id, case
when order_delivered_customer_date> order_estimated_delivery_date then 'late' 
else 'on time'
end as status
 from orders where order_delivered_customer_date is not null)

 select d.status, count(*) as reviwes, avg(o.review_score) as avg_score from delivery as d 
 join order_reviews as o on d.order_id= o.order_id
 group by d.status;
 
-- 5. Top 10 seller

select seller_id,sum(price) as price, rank() over(order by sum(price) desc) as ranks  from order_items
group by seller_id
order by price desc
limit 10;

-- 6. Payment methods

select payment_type, count(*),   as total from order_payments
group by payment_type 
order by total desc;
