Orders(<u>number</u>, client, workpiece [NN], quantity [NN], due_date [NN], late_pen, early_pen)

Production_plan(<u>#order_id → Orders</u> [NN], start_date [NN])

Purchasing_plan(<u>raw_order_id</u>, arrival_date [NN], quantity [NN], workpiece [NN], supplier [NN], price_pp [NN], delivery_days [NN], min_quantity [NN])

Raw_order_plan(<u>plan_id</u>, #order_id → Orders [NN], raw_order_id → Purchasing_plan [NN], used_quantity [NN])

Dispatches(<u>#order_id → Orders</u> [NN], dispatch_date [NN])

Order_costs(<u>order_id</u>, total_cost [NN], unit_cost [NN])

Todays_date(<u>date</u> [NN])

