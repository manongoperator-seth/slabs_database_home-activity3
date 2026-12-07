# Author: Tshegofatso Manong

**Vertical vs. horizontal software:** vertical software is designed for a particular industry; horizontal software supports needs common to many industries.
**Real-time vs. batch processing:** real-time processing handles data as it arrives; batch processing handles a group of data together later.
**Redundancy and keys:** repeated data can become inconsistent. A primary key identifies a row; a foreign key points to a row in another table.
**Course platform ER example:** Student and Course can be entities. Their relationship is enrollment. A conceptual model shows the idea; a physical model shows the database details.



#my psql update

## Results

I created the `store_modeling_db` database and connected to it in psql. PostgreSQL confirmed that the `customers` and `orders` tables were created. The table list showed both tables. The `customers` table uses `customer_id` as its primary key. The `orders` table uses `order_id` as its primary key, and its `customer_id` foreign key references `customers.customer_id`.
