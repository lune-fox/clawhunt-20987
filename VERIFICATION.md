# 验证记录（真实运行输出）

环境: v24.22.1, Linux x86_64, 日期 2026-12-28 18:14 CST

## 参考解: `node verifier/verify.js solution`
```
PASS regression health
PASS regression detail
PASS regression detail 404
PASS list all
PASS list newest first
PASS list pagination
PASS list per_page capped
PASS filter status pending
PASS search keyword customer
PASS search keyword code case-insensitive
PASS filter combined
PASS filter invalid status 422
PASS create 201 pending
PASS create total computed server-side
PASS created order visible in list (cross-end same source)
PASS create validation: empty customer
PASS create validation: bad channel
PASS create validation: empty items
PASS create validation: qty zero
PASS create validation: negative price
PASS create validation: float qty
PASS transition pending->shipped rejected
PASS transition pending->paid
PASS transition paid->shipped
PASS transition shipped->delivered
PASS transition delivered->cancelled rejected
PASS transition missing order 404
PASS transition unknown status 422
PASS transition pending->cancelled
PASS desktop page
PASS mobile page
PASS performance 50 list requests < 2000ms (took 46ms)

32 passed, 0 failed (target: solution)
exit=0
```

## 初始 workspace（区分度）: `node verifier/verify.js workspace`
```
PASS regression health
PASS regression detail
PASS regression detail 404
FAIL list all :: {"errors":{"message":["listOrders not implemented"]}}
FAIL list newest first
FAIL list pagination
FAIL list per_page capped
FAIL filter status pending
FAIL search keyword customer
FAIL search keyword code case-insensitive
FAIL filter combined
FAIL filter invalid status 422
FAIL create 201 pending :: {"errors":{"message":["createOrder not implemented"]}}
FAIL create total computed server-side
FAIL created order visible in list (cross-end same source)
FAIL create validation: empty customer
FAIL create validation: bad channel
FAIL create validation: empty items
FAIL create validation: qty zero
FAIL create validation: negative price
FAIL create validation: float qty
FAIL transition pending->shipped rejected
FAIL transition pending->paid
FAIL transition paid->shipped
FAIL transition shipped->delivered
FAIL transition delivered->cancelled rejected
FAIL transition missing order 404
FAIL transition unknown status 422
FAIL transition pending->cancelled
PASS desktop page
PASS mobile page
PASS performance 50 list requests < 2000ms (took 85ms)

6 passed, 26 failed (target: workspace)
exit=1
```

## 冷启动冒烟: `PORT=3199 node solution/server/server.js` + curl
```
listening on http://127.0.0.1:3199
{"ok":true,"service":"qinghe-orders"}
{"data":[{"id":8,"code":"QH-1008","customer":"河畔中学","status":"pending","channel":"mobile","items":[{"name":"实验记录本","qty":80,"price_cents":560}],"total_cents":44800,"created_at":"2026-12-26T13:50:00Z"},{"id":5,"code":"QH-1005","customer":"蓝天幼儿园","status":"pending","channel
```
