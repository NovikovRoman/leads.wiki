```
[GET] http://api.leads.su/webmaster/conversions
```
## Параметры запроса

| Параметр   |      Тип      |  По умолчанию | Описание |
|------------|:-------------:|:------:|------|
| offset | int | 0 | Смещение по записям. |
| limit | int   | 50 | Максимальное количество записей на одной странице. В диапазоне от `1` до `500`. |
| id | string | '' | ID конверсии. |
| start_date | string | '' | Начальная дата. В формате `Y-m-d`. Например `2014-12-31` |
| end_date | string | '' | Конечная дата. В формате `Y-m-d`. Например `2014-01-01` |
| offer_id | int | 0 | ID оффера. |
| goal_id | int | 0 | ID цели. |
| platform_id | int | 0 | ID площадки. |
| status | string | '' | Статус конверсии. `approved` - одобрена, `rejected` - отклонена, `pending` - в ожидании. |
| ip | string | '' | IP конверсии. |
| source | string | '' | Источник. Максимальная длина: `255` символов. |
| aff_sub1 | string | '' | SubID 1. Максимальная длина: `255` символов. |
| aff_sub2 | string | '' | SubID 2. Максимальная длина: `255` символов. |
| aff_sub3 | string | '' | SubID 3. Максимальная длина: `255` символов. |
| aff_sub4 | string | '' | SubID 4. Максимальная длина: `255` символов. |
| aff_sub5 | string | '' | SubID 5. Максимальная длина: `255` символов. |


## Параметры ответа

| Параметр   |      Тип      |  По умолчанию | Описание |
|------------|:-------------:|:------:|------|
| id | string | '' | ID конверсии. |
| offer_id | int | 0 | ID оффера. |
| goal_id | int | 0 | ID цели. |
| platform_id | int | 0 | ID площадки. |
| status | string | '' | Статус конверсии. `approved` - одобрена, `rejected` - отклонена, `pending` - в ожидании. |
| created | string | '' | Дата создания конверсии. В формате `Y-m-d H:i:s`. Например `2014-10-31 01:00:00` |
| ip | string | '' | IP конверсии. |
| source | string | '' | Источник. Максимальная длина: `255` символов. |
| aff_sub1 | string | '' | SubID 1. Максимальная длина: `255` символов. |
| aff_sub2 | string | '' | SubID 2. Максимальная длина: `255` символов. |
| aff_sub3 | string | '' | SubID 3. Максимальная длина: `255` символов. |
| aff_sub4 | string | '' | SubID 4. Максимальная длина: `255` символов. |
| aff_sub5 | string | '' | SubID 5. Максимальная длина: `255` символов. |
| adv_sub | string | '' | SubID Рекламодателя. Максимальная длина: `255` символов. |

**Пример запроса**

```
http://api.leads.su/webmaster/conversions?start_date=2014-02-01&end_date=2014-02-20&offset=847&token=YOUR_TOKEN
```

**Пример ответа**

```json
{
     "status":"success",
     "code":200,
     "count":849,
     "limit":2,
     "offset":847,
     "data":[
         {
             "id":19999999999,
             "offer_id":216,
             "goal_id":0,
             "platform_id":100000,
             "ip":"8.8.8.8",
             "status":"approved",
             "created":"2014-10-31 01:00:00",
             "payout":"10.00",
             "source":"tracker-Source",
             "aff_sub1":"tracker-AffSubID1",
             "aff_sub2":"tracker-AffSubID2",
             "aff_sub3":"tracker-AffSubID3",
             "aff_sub4":"tracker-AffSubID4",
             "aff_sub5":"tracker-AffSubID5",
             "adv_sub":"adv_xxx"
         },
         {
             "id":1888888888,
             "offer_id":216,
             "goal_id":0,
             "platform_id":100000,
             "ip":"8.8.8.8",
             "status":"rejected",
             "created":"2014-10-31 01:00:00",
             "source":"tracker-Source",
             "aff_sub1":"tracker-AffSubID1",
             "aff_sub2":"tracker-AffSubID2",
             "aff_sub3":"tracker-AffSubID3",
             "aff_sub4":"tracker-AffSubID4",
             "aff_sub5":"tracker-AffSubID5",
             "adv_sub":"adv_xxx"
         }
     ]
 }
```